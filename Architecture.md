# Project Architecture

## Overview

The architecture follows a **[]** model using Nakama or Open sourcre solution for backend logic, user sessions and matchmaking.

## Diagram

![Architecture Diagram](../blob/main/docs/architecture.png)

---

## Components

- **Client**: Godot game client, handles UI and input
- **Server ([])**:
  - Auth & session management
  - Matchmaking
  - Real-time sync (via RPC / sockets)

---

## Reference Docs

- [`docs/api-design.md`](../blob/main/docs/api-design.md)
- [`docs/research-notes.md`](../blob/main/docs/research-notes.md)
