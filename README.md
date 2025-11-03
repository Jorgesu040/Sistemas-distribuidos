# TCP Chat in C++

A terminal chat for multiple users. A central TCP server relays messages to everyone else in the room or to one named recipient. The project was built for the Distributed Systems course at U-tad.

![TCP chat with two connected clients](docs/media/tcp-chat.png)

## Try it locally

Build on Linux or WSL with CMake and a C++17 compiler. From the repository root:

```bash
cmake -S . -B build
cmake --build build --parallel
./build/server
```

Open two more terminals in the same directory. Run this command in both and enter a different username in each, such as `Alice` and `Bob`:

```bash
./build/client 127.0.0.1 1250
```

1. Type a line and press Enter to send it to the other connected users.
2. Enter `/privado`, then the recipient's username and the message on separate lines, to send a direct message.
3. Enter `salir` in each client to disconnect. Press Ctrl+C in the server terminal to stop it.

## How it works

- [`server.cpp`](server.cpp) starts the listener on port `1250`. The server assigns a worker thread to each client session.
- [`client.cpp`](client.cpp) keeps terminal input separate from background receiving and display, so incoming messages can appear while the user types.
- [`clientManager.cpp`](clientManager.cpp) handles login, broadcast, direct messages and acknowledgements. [`utils.h`](utils.h) implements the socket helpers and length-prefixed messages.

The repository also contains the networking utilities guide in [English](networking-utils-docs/README.md) and [Spanish](networking-utils-docs/README.es.md), plus the [original slides](networking-utils-docs/slides/intro-presentation.pptx).
