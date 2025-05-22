# 📘 Glossary & Decisions Log

This document combines a glossary of terms and a log of key decisions made during the project.  
It helps track important concepts, tools, and architecture choices, and gives visibility into why certain paths were taken.  

Maintaining this log promotes clarity, consistency, and thoughtful development — especially helpful in collaborative or long-term projects.

---

## 📚 Glossary

| Term / Tool       | Definition |
|-------------------|------------|
| **Godot**         | A free, open-source game engine used for creating 2D and 3D games. This project uses Godot as the core game engine. |
| **Client-Server** | A multiplayer architecture where clients send input to a central server which processes and syncs the game state. Ideal for authoritative gameplay control. |
| **Peer-to-Peer (P2P)** | An architecture where players connect directly to each other. Suitable for low-latency games with trusted peers. |
| **Lockstep**      | A multiplayer model where all players run the exact same logic at the same time. Common in RTS games. |
| **Nakama**        | An open-source multiplayer game server that offers real-time, social, and matchmaking features. Chosen for this project’s backend. |
| **OpenMatch**     | A flexible matchmaking framework from Google Cloud. Not chosen due to higher setup complexity and less real-time focus. |
| **Codecks**       | A project management tool used to track tasks and progress visually, using a card-based system. |
| **Miro**          | An online whiteboard tool used for brainstorming and diagramming architecture or flowcharts. |
| **GitHub Wiki**   | A place to host project documentation directly within the GitHub repository. Used here to track progress, design, and research. |

---

## 🧠 Decisions Log

| Date     | Decision | Reason |
|----------|----------|--------|

---

_This page will be updated continuously as new terms and decisions arise._

