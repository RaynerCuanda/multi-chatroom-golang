# MariChatting — Go TCP Chat Application

A concurrent multi-room chat application built with Go, using TCP sockets and goroutines.

The server handles many clients at once and lets users create, join, and leave named chat rooms, broadcasting messages to everyone in the same room in real time. The client is a simple terminal (CLI) program with a menu-driven interface.


## Tech Stack

- **Go 1.24**
- **`net`** package — raw TCP sockets (server listens on port `9090`)
- **Goroutines** — one per client connection for concurrent handling
- **`sync.Mutex`** — protects shared state (client list & rooms) from race conditions

## Features

- Username login
- Multiple named chat rooms (default room: `general`)
- **Create**, **join**, and **leave** chat rooms
- Per-room message broadcasting in real time
- View message history of joined rooms
- Join/leave notifications broadcast to the room
- Menu-driven CLI navigation (`/kembali` to return to the main menu)