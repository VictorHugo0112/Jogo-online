# Jogo-online

# ZONA ZERO

**A multiplayer survival game built with JavaScript and Node.js.**

ZONA ZERO is a multiplayer game project focused on real-time player interaction, server-side game logic, and competitive survival mechanics.

Players can create rooms, invite others, collect resources, and compete to be the last one standing.

## Features

- **Multiplayer rooms** — Create or join private matches using room codes.
- **Real-time synchronization** — Players receive updated game states through Server-Sent Events or WebSockets.
- **Server-authoritative gameplay** — The server validates player actions and controls the game simulation.
- **Combat system** — Two weapon types with different damage, range, and firing characteristics.
- **Resource collection** — Find ammunition, healing kits, and armor around the map.
- **Survival mechanics** — Manage health, stamina, armor, and movement.
- **Dynamic play area** — The playable area gradually shrinks as the match progresses.
- **Player progression** — Track eliminations and compete for the final victory.

## Tech Stack

| Technology | Purpose |
|---|---|
| JavaScript | Game logic |
| Node.js | Backend runtime |
| HTTP | Client-server communication |
| WebSockets | Real-time communication |
| Server-Sent Events | Game state updates |

## Architecture

The project uses a server-authoritative architecture.

The server is responsible for:
- Managing rooms and player sessions.
- Validating player inputs.
- Simulating movement and combat.
- Handling damage, resources, and player status.
- Broadcasting game state updates.

This approach helps maintain consistent gameplay between connected players.

## Project Structure

```text
Jogo-online/
├── zona-zero-server.cjs
├── README.md
└── ...
```

## Getting Started

The multiplayer server is built using Node.js and native modules.

To start the server:

```bash
node zona-zero-server.cjs
```

The server uses port `4177` by default. You can configure a different port using the `PORT` environment variable.

**Note:** The game frontend files must also be present in the expected locations for the complete game experience.

## Project Goals

This project explores:
- Multiplayer game development.
- Real-time communication.
- Backend architecture.
- Server-side game simulation.
- Player synchronization and session management.

## Developer

**Victor Hugo**  
GitHub: [@VictorHugo0112](https://github.com/VictorHugo0112)

---

*An ongoing project focused on learning, experimentation, and software development.*
