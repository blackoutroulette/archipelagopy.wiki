# Example: Text File Writer for OBS

This example is an OBS script that shows the latest messages of an Archipelago room on stream. It connects to the room as a tracker, resolves item, location and player IDs to names, and writes the newest messages to a text file that OBS displays with a Text source. It demonstrates data package caching, ID-to-name resolution, and running a client in a background thread next to another application.

[View source on GitHub](https://github.com/blackoutroulette/archipelagopy/blob/main/examples/obs_text_file_writer.py)

## Prerequisites

This example runs inside [OBS Studio](https://obsproject.com/), which comes with its own Python scripting support. OBS doesn't ship Python itself, so it needs a Python installation to use:

1. Install a 64-bit Python version that your OBS version supports (archipelagopy needs Python 3.11 or newer).
2. In OBS, open **Tools → Scripts → Python Settings** and select the folder of that Python installation.
3. Install the dependencies into that **same** Python installation, for example on Windows:

```bash
"C:\path\to\python\python.exe" -m pip install archipelagopy aiofiles
```

Why `aiofiles`? Writing a file with Python's built-in `open()` blocks the event loop while the disk is busy. `aiofiles` runs file operations without blocking, so the client keeps receiving packets while the file is being written.

## What this example does

1. Adds a settings panel to OBS with the server, password, slot name, text file path and the number of lines to keep
2. Pressing **Start/Stop** connects to the room in a background thread, so OBS never freezes while waiting for the network
3. Requests game data (item/location names) from the server, but only for games it hasn't cached yet
4. Logs in as a tracker, so it doesn't take over the slot from the player
5. Turns incoming messages (item sends and cheats, hints, joins and leaves, chat and server chat, goals, releases and collects) into readable text and writes the newest ones to the text file
6. Writes `[Connected]` and `[Disconnected: <reason>]` lines, so the connection state is visible on the Text source

## Setting it up in OBS

1. In **Tools → Scripts**, click **+** and select `obs_text_file_writer.py`.
2. Fill in the settings:
   - **Server**: the room address, for example `archipelago.gg:38281`. Use `ws://localhost:38281` for a local server without TLS.
   - **Server Password** and **Slot Name**: any slot of the room. The script connects as a tracker and doesn't take over the slot.
   - **Text File Path**: where the messages are written to.
   - **Max Lines**: how many messages are kept in the file.
3. Press **Start/Stop**. The text file shows `[Connected]` once the login succeeded, or `[Disconnected: <reason>]` if it failed. Press **Start/Stop** again to disconnect. Changed settings apply the next time you start.
4. Add a **Text** source to your scene, enable **Read from file** and select the same text file.

## Code

```python
import asyncio
import concurrent.futures
import threading
from asyncio import AbstractEventLoop
from collections import deque
from dataclasses import dataclass
from pathlib import Path

import aiofiles
import obspython as obs
import websockets
from archipelagopy import enums, packets, structs
from archipelagopy.callback_interface import OnConnectExceptionUnion
from archipelagopy.client import Client
from archipelagopy.enums import JSONMessagePartType
from archipelagopy.structs.game_data import GameData
from archipelagopy.structs.network_slot import NetworkSlot


@dataclass
class Settings:
    server: str
    slot_name: str
    password: str
    file_path: Path
    max_lines: int


# globals
Thread: threading.Thread | None = None
Loop: AbstractEventLoop | None = None
Config: Settings | None = None
StopEvent: asyncio.Event | None = None
Session: concurrent.futures.Future | None = None
# set on the obs thread, StopEvent is only set once the event loop processed the request
StopRequested: bool = False


def parse_server(server: str) -> tuple[str, int, bool]:
    """
    Parses "[ws://|wss://]host:port" into host, port and whether to use a secure connection.
    Raises a ValueError if the port is not a number.
    """

    secure: bool = not server.startswith("ws://")
    server = server.removeprefix("ws://").removeprefix("wss://").strip("/ ")
    host, _, port = server.rpartition(":")
    return host or "archipelago.gg", int(port), secure


def parse_id(text: str) -> int | None:
    try:
        return int(text)
    except ValueError:
        return None


def single_line(text: str) -> str:
    # a message with line breaks would take up several lines and exceed Max Lines
    return " ".join(text.splitlines())


class MessageLogClient(Client):
    # cached across reconnects, a game is only requested again if its checksum changed
    data_packages: dict[str, GameData] = {}
    game_item_id_to_name: dict[str, dict[int, str]] = {}
    game_location_id_to_name: dict[str, dict[int, str]] = {}

    # message types which are written to the text file
    shown_message_types: frozenset[enums.PrintJSONType] = frozenset({
        enums.PrintJSONType.JOIN,
        enums.PrintJSONType.PART,
        enums.PrintJSONType.HINT,
        enums.PrintJSONType.ITEM_SEND,
        enums.PrintJSONType.ITEM_CHEAT,
        enums.PrintJSONType.CHAT,
        enums.PrintJSONType.SERVER_CHAT,
        enums.PrintJSONType.GOAL,
        enums.PrintJSONType.RELEASE,
        enums.PrintJSONType.COLLECT,
    })

    def __init__(self, server: str, slot_name: str, password: str = ""):
        host, port, secure = parse_server(server)
        # disable the message size limit, data packages can be larger than the default of 1 MiB
        super().__init__(port, host, secure=secure, websocket_kwargs={"max_size": None})
        self.port: int = port
        self.host: str = host
        self.slot_name: str = slot_name
        self.password: str = password
        self.message_buffer: asyncio.Queue = asyncio.Queue()
        self.slot_info: dict[int, NetworkSlot] = {}
        self.server_version: structs.Version | None = None
        # set when the server refused the login, the connection itself stays open in that case
        self.closed_event: asyncio.Event = asyncio.Event()
        # written to the text file when the session ends
        self.disconnect_reason: str = ""

    def data_package_is_outdated(self, game: str, checksum: str) -> bool:
        if game not in self.data_packages:
            return True
        return self.data_packages[game].checksum != checksum

    async def on_room_info(self, packet: packets.RoomInfo):
        self.server_version = packet.version

        # find all games that are outdated or not present in the data packages
        data_package_requests = [
            game
            for game, checksum
            in packet.datapackage_checksums.items()
            if self.data_package_is_outdated(game, checksum)
        ]

        # request data packages for games that are outdated
        if data_package_requests:
            await self.send(packets.GetDataPackage(games=data_package_requests))
        else:
            await self.login()

    def create_id_to_name_mappings(self, game: str, data: GameData):
        # create item id to name mappings
        self.game_item_id_to_name[game] = {
            v: k for k, v in data.item_name_to_id.items()
        }

        # create location id to name mappings
        self.game_location_id_to_name[game] = {
            v: k for k, v in data.location_name_to_id.items()
        }

    async def login(self):
        # a tracker only reads messages, so it needs neither items nor slot data
        await self.send(
            packets.Connect(
                version=self.server_version,
                tags=["Tracker"],
                name=self.slot_name,  # slot name
                password=self.password,
            )
        )

    async def on_data_package(self, packet: packets.DataPackage):
        # update the data packages with the received data, this also stores the checksums,
        # so a game is only marked as up to date once its data actually arrived
        self.data_packages.update(packet.data.games)

        # create reverse mappings for item and location IDs to names
        for game, data in packet.data.games.items():
            self.create_id_to_name_mappings(game, data)

        await self.login()

    def print(self, msg: str):
        print(f"[{self.host}:{self.port}]: {msg}")

    def on_connect_error(self, error: OnConnectExceptionUnion):
        self.print(f"Failed to connect: {error}")
        self.disconnect_reason = f"Failed to connect: {error}"

    def on_connection_closed(self, close_code: websockets.CloseCode):
        err = f"Connection closed with code: {close_code.name}({close_code})"
        self.print(err)
        self.disconnect_reason = err

    async def on_connection_refused(self, packet: packets.ConnectionRefused):
        errors: str = ", ".join(packet.errors)
        err = f"Connection refused: {errors}"
        self.print(err)
        self.disconnect_reason = err
        # don't call self.stop() from inside a callback, let main() leave the client context instead
        self.closed_event.set()

    async def on_connected(self, packet: packets.Connected):
        self.slot_info.update(packet.slot_info)
        self.print(f"Logged in as: {packet.slot_info[packet.slot].name}")
        # show the connection state in obs
        self.message_buffer.put_nowait("[Connected]")

    def get_game(self, player: int | None) -> str | None:
        slot: NetworkSlot | None = self.slot_info.get(player)
        return None if slot is None else slot.game

    def lookup_name(self, table: dict[str, dict[int, str]], player: int | None, text: str) -> str:
        id_: int | None = parse_id(text)
        # ids shared by all games, e.g. the location "Cheat Console", belong to the "Archipelago" game
        for game in (self.get_game(player), "Archipelago"):
            name: str | None = table.get(game, {}).get(id_)
            if name is not None:
                return name
        return text

    async def on_print_json(self, packet: packets.PrintJSON):
        if packet.type not in self.shown_message_types:
            return

        # unknown ids fall back to the raw text, an exception here would close the connection
        buffer = []
        for d in packet.data:
            text: str = d.text or ""
            if d.type == JSONMessagePartType.ITEM_ID:
                buffer.append(self.lookup_name(self.game_item_id_to_name, d.player, text))
            elif d.type == JSONMessagePartType.PLAYER_ID:
                slot: NetworkSlot | None = self.slot_info.get(parse_id(text))
                buffer.append(text if slot is None else slot.name)
            elif d.type == JSONMessagePartType.LOCATION_ID:
                buffer.append(self.lookup_name(self.game_location_id_to_name, d.player, text))
            else:
                buffer.append(text)

        text: str = "".join(buffer)
        self.message_buffer.put_nowait(text)


async def write_lines(file_path: Path, lines: deque[str]):
    async with aiofiles.open(file_path, "w", encoding="utf-8") as f:
        await f.write("\n".join(lines))


async def main(cfg: Settings, stop_event: asyncio.Event):
    lines: deque[str] = deque(maxlen=cfg.max_lines)
    client = MessageLogClient(cfg.server, cfg.slot_name, cfg.password)

    async def write_file():
        # once a newer session started, the text file belongs to it
        if stop_event is StopEvent:
            await write_lines(cfg.file_path, lines)

    try:
        await write_file()  # clear file

        async with client:
            stop_task = asyncio.create_task(stop_event.wait())
            client_task = asyncio.create_task(client.wait_closed())
            closed_task = asyncio.create_task(client.closed_event.wait())
            queue_task = asyncio.create_task(client.message_buffer.get())

            try:
                while True:
                    done, _ = await asyncio.wait(
                        [queue_task, stop_task, client_task, closed_task],
                        return_when=asyncio.FIRST_COMPLETED
                    )

                    # write the message first, so it isn't lost if the client closed at the same time
                    if queue_task in done:
                        lines.append(single_line(queue_task.result()))
                        await write_file()
                        queue_task = asyncio.create_task(client.message_buffer.get())

                    # end if stop was called or the client closed
                    if not done.isdisjoint((stop_task, client_task, closed_task)):
                        return
            finally:
                # cancel pending tasks
                for task in (stop_task, client_task, closed_task, queue_task):
                    if not task.done():
                        task.cancel()
                        try:
                            await task
                        except asyncio.CancelledError:
                            pass
    except Exception as error:
        # nobody awaits the session, so report the error here
        client.print(f"Error: {error}")
        client.disconnect_reason = str(error)
    finally:
        client.print("Disconnected")

        # show the connection state in obs
        status: str = "[Disconnected]"
        if client.disconnect_reason:
            status = f"[Disconnected: {client.disconnect_reason}]"
        lines.append(single_line(status))
        try:
            await write_file()
        except OSError as error:
            client.print(f"Failed to write the text file: {error}")


def session_is_running() -> bool:
    return Session is not None and not Session.done()


def stop_session(wait: bool):
    global StopRequested

    if Loop is None or Loop.is_closed() or not session_is_running():
        return

    StopRequested = True
    Loop.call_soon_threadsafe(StopEvent.set)

    if not wait:
        return

    # wait until the client is stopped
    try:
        Session.result(timeout=5)
    except Exception:
        pass


def start_stop(props, prop):
    global Thread, Loop, StopEvent, Session, StopRequested

    # stop without waiting, the session finishes in the background and writes [Disconnected]
    if session_is_running() and not StopRequested:
        stop_session(wait=False)
        return False

    if Config is None:
        return False

    if not Config.server:
        print("Server field is empty")
        return False

    try:
        parse_server(Config.server)
    except ValueError:
        print(f"Invalid server address: {Config.server}, expected host:port")
        return False

    if not Config.slot_name:
        print("Slot Name is empty")
        return False

    if Config.file_path == Path():
        print("Text File Path is empty")
        return False

    # ensure target is a text file
    if Config.file_path.suffix != ".txt":
        Config.file_path = Config.file_path.with_suffix(".txt")

    if Loop is None or Loop.is_closed():
        # create threaded event loop
        Loop = asyncio.new_event_loop()
        Thread = threading.Thread(target=Loop.run_forever, daemon=True)
        Thread.start()

    # a previous session might still be stopping if the button was clicked twice quickly
    stop_session(wait=True)

    # create the stop event before starting the session, so stop_session() can't miss it.
    # each session keeps its own event, so an old session that is still connecting after the
    # 5 second timeout above still sees its stop request instead of reading the new event.
    # the session runs in the background, the connection state is written to the text file
    StopEvent = asyncio.Event()
    StopRequested = False
    Session = asyncio.run_coroutine_threadsafe(main(Config, StopEvent), Loop)
    return False


def script_description() -> str:
    return ("Writes the latest messages of an Archipelago lobby to a text file "
            "which can be read in OBS from a text source.\n\n"
            "Server: the room address, e.g. archipelago.gg:38281. "
            "Use ws://localhost:38281 for a local server without TLS.")


def script_properties() -> dict:
    props = obs.obs_properties_create()

    obs.obs_properties_add_text(props, "server", "Server: ", obs.OBS_TEXT_DEFAULT)
    obs.obs_properties_add_text(props, "password", "Server Password: ", obs.OBS_TEXT_PASSWORD)
    obs.obs_properties_add_text(props, "slot_name", "Slot Name: ", obs.OBS_TEXT_DEFAULT)
    obs.obs_properties_add_path(props, "file_path", "Text File Path: ", obs.OBS_PATH_FILE_SAVE,
                                "Text files (*.txt)", str(Path.home()))
    obs.obs_properties_add_int(props, "max_lines", "Max Lines: ", 1, 100, 1)
    obs.obs_properties_add_button(props, "start_stop", "Start/Stop", start_stop)
    return props


def script_defaults(settings):
    obs.obs_data_set_default_int(settings, "max_lines", 5)


def script_update(settings):
    if settings is None:
        return

    global Config
    Config = Settings(
        obs.obs_data_get_string(settings, "server"),
        obs.obs_data_get_string(settings, "slot_name"),
        obs.obs_data_get_string(settings, "password"),
        Path(obs.obs_data_get_string(settings, "file_path")),
        obs.obs_data_get_int(settings, "max_lines"),
    )


def script_load(settings):
    script_update(settings)


def script_unload():
    stop_session(wait=True)

    if Loop is None or Loop.is_closed():
        return

    # stop the event loop thread, otherwise it keeps running after the script is reloaded
    Loop.call_soon_threadsafe(Loop.stop)
    if Thread is not None:
        Thread.join(timeout=5)

    if not Loop.is_running():
        Loop.close()

```

## What's happening step by step

### Data package flow

The Archipelago protocol uses numeric IDs for items and locations. To display human-readable names (like "Hookshot" instead of `66`), the client needs the data package of each game:

1. **`on_room_info`**: When connecting, the server tells you which games are in the multiworld and a checksum for each game's data. The client compares these against its cache and only requests data for games it hasn't seen (or whose data has changed) with `GetDataPackage`. If everything is cached, it logs in right away.
2. **`on_data_package`**: The server responds with name-to-ID mappings like `{"Hookshot": 66, "Bow": 67, ...}`. The client stores them and reverses them into ID-to-name mappings (`{66: "Hookshot", 67: "Bow", ...}`) for quick lookups.
3. **`login()`**: After the data is ready, the client authenticates.

The cache lives on the **class**, not on `self`, so it survives pressing Start/Stop: a new client reuses the data of the previous one. The checksum of a game is only stored once its data actually arrived. If the connection drops in the middle of the download, the game is requested again on the next start instead of staying empty.

### Logging in as a tracker

```python
packets.Connect(
    version=self.server_version,
    tags=["Tracker"],
    name=self.slot_name,
    password=self.password,
)
```

The `Tracker` tag tells the server that this client only watches the room and doesn't play. That's why it can use any slot name, even while the player is connected with their game. `self.server_version` is the version the server sent in `RoomInfo`. Items and slot data aren't requested because the script never uses them.

### Resolving names in messages

Messages arrive as `PrintJSON` packets. Their `data` is a list of parts, and each part has a `type`:

- **`player_id`**: the text is a slot number. The client looks it up in `slot_info` (received with the `Connected` packet) to get the player's name.
- **`item_id`** and **`location_id`**: the text is an ID, and `player` is the slot that owns it. The owner's game decides which data package the ID belongs to, because two games can use the same ID for different items.
- Everything else is plain text.

All parts are joined into one line. If an ID can't be resolved, the raw number is shown instead. An exception inside a callback would close the connection, so the lookups use `.get()` with a fallback rather than `[...]`.

### Filtering messages

```python
shown_message_types: frozenset[enums.PrintJSONType] = frozenset({...})
```

The server sends many kinds of messages, including tutorial text, command results and countdowns. `on_print_json` returns early for any type not in this set, so only the interesting ones reach the stream. Add or remove entries to change what's shown.

### Running the client next to OBS

OBS calls the script's functions on its own UI thread. If the script ran `asyncio.run()` there, OBS would freeze until the client disconnects. Instead, the script starts an event loop in a background thread once:

```python
Loop = asyncio.new_event_loop()
Thread = threading.Thread(target=Loop.run_forever, daemon=True)
Thread.start()
```

and hands work to it from the UI thread:

- **`asyncio.run_coroutine_threadsafe(main(Config), Loop)`** schedules `main()` on the background loop and returns immediately with a `concurrent.futures.Future` (`Session`), which can be checked from the UI thread with `Session.done()`.
- **`Loop.call_soon_threadsafe(StopEvent.set)`** asks the loop to set the stop event. asyncio objects aren't thread-safe, so they must only be touched from the loop's own thread.

Because the stop request only takes effect once the loop processes it, the script also keeps a plain `StopRequested` flag on the UI thread. Without it, pressing Start right after Stop would still see the old session as running and send a second stop.

### Stopping from inside a callback

When the server refuses the login, it keeps the connection open. Calling `self.stop()` from inside `on_connection_refused` would cancel the very task that runs the callback. Instead the callback sets `self.closed_event`, `main()` notices it, leaves the `async with client` block, and the client is stopped from outside.

### The main loop

`main()` waits for whichever of these happens first:

- a new message in `message_buffer`, which is appended to the file
- the stop event (Start/Stop pressed)
- the client closing (`client.wait_closed()`)
- a refused login (`client.closed_event`)

The lines are kept in a `deque(maxlen=cfg.max_lines)`, which automatically drops the oldest line when a new one is added, and the whole file is rewritten on every message. When the session ends for any reason, the `finally` block writes the `[Disconnected]` line with the reason.

### Large data packages

```python
super().__init__(port, host, secure=secure, websocket_kwargs={"max_size": None})
```

The `websockets` library rejects messages larger than 1 MiB by default. A multiworld with many games can send a bigger data package, so the limit is disabled with `websocket_kwargs`. See [Client Configuration](Client-Configuration).

### OBS script functions

OBS looks for functions with special names in the script:

- **`script_description()`**: the text shown above the settings
- **`script_properties()`**: builds the settings panel. `obs_properties_add_button` connects the Start/Stop button to `start_stop`.
- **`script_defaults(settings)`**: default values, here 5 lines
- **`script_update(settings)`**: called whenever a setting changes. The script stores the values in `Config`.
- **`script_load(settings)`** and **`script_unload()`**: called when the script is loaded and unloaded. `script_unload` stops the session and the background thread, so reloading the script doesn't leave an old client running.
