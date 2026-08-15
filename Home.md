Welcome to the archipelagopy wiki!

archipelagopy is a Python API wrapper for the [Archipelago](https://archipelago.gg/) Randomizer network protocol, built with Pydantic and asyncio.

## Getting started

1. Install: `pip install git+https://github.com/blackoutroulette/archipelagopy.git`
2. Requires Python 3.10+
3. If you're new to async Python, see the [asyncio documentation](https://docs.python.org/3/library/asyncio.html) first
4. To test against a server, see the [Archipelago setup guide](https://archipelago.gg/tutorial/Archipelago/setup/en)

## Pages

- [Client Configuration](Client-Configuration) - Constructor parameters, SSL, and reconnection settings
- [Callbacks](Callbacks) - Full callback reference, lifecycle, and override patterns
- [Packets](Packets) - Client and server packet types

## Examples

Start with the Simple Client and work your way up:

- [Simple Client](Example:-Simple-Client) - Connect, log in, and print messages (start here)
- [Advanced Client](Example:-Advanced-Client) - Subclassed client with error handling and context manager
- [Chat Client](Example:-Chat-Client) - Interactive chat with async terminal input
- [Multiple Clients](Example:-Multiple-Clients) - Connecting to multiple servers with shared data package caching

## Quick links

- [Archipelago Network Protocol](https://github.com/ArchipelagoMW/Archipelago/blob/main/docs/network%20protocol.md) - Official protocol specification
