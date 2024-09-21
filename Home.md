
<br>

> [!WARNING]
This documentation is being written.

> [!WARNING]
This wiki documents version 2, which is currently in a **testing/alpha** phase. Everything here is subject to change and potentially unstable.

# 🎮 Dissonity v2 Indev Home 🎮

(to do: logo will be here)

Dissonity is a C# Unity implementation of the [Discord Embedded App SDK](https://github.com/discord/embedded-app-sdk). This project allows you to easily develop and test Discord activities within Unity. Dissonity handles all the communication between the Discord RPC protocol and your application. 

<br>

## 🟦 Version 1 🟦

<img align="right" alt="version 1 schema" width="500" src="https://i.imgur.com/p4Dn5vX.png"/>

Dissonity v1 was a **wrapper** around the Embedded App SDK.

Basically, the Unity package sent messages to its window parent, and there, the "bridge" received the data and interacted with the official SDK and so forth.

This implementation required the use of a [Node.js] server, since the bridge needed to be installed server-side (because the official SDK is a Node.js package).

<br><br><br><br><br><br><br><br><br><br><br><br><br>

## 🟪 Version 2 🟪

<img align="right" alt="version 2 schema" width="500" src="https://i.imgur.com/1mWaICr.png"/>

Dissonity v2 is a standalone, client-side SDK. Instead of sending messages to interact with the official SDK, it acts as the official SDK itself. Version 2 also adds functionality to mock Discord inside Unity for easier testing.

This implementation allows the use of any kind of server.

~~Version 2 also uses a bridge internally, but these simplified schemes help to make sense of the differences.~~