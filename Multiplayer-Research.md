# Multiplayer Architecture Research

## 🛠 Models Considered

| Model       | Description                                        | Suitability          |
|-------------|----------------------------------------------------|----------------------|
| Client-Server | Central server authority, secure and predictable | ✅ Chosen Model       |
| Peer-to-Peer | Direct client communication, low latency          | ❌ Security risk      |
| Lockstep     | Synced turn/state model, deterministic            | ⚠️ Good for RTS/Turn-based |

---

## Nakama vs. OpenMatch

| Feature       | Nakama         | OpenMatch         |
|---------------|----------------|--------------------|
| Setup         | Easy (self-hosted) | Complex (Kubernetes) |
| Matchmaking   | Built-in       | Requires integration |
| Docs & Community | Extensive   | Less beginner-friendly |
| Use Case      | Real-time, casual games | Large-scale MMOs, esports |
| Final Choice  | ✅ Nakama      | ❌ OpenMatch       |

---

Nakama was selected due to its lower setup complexity, active documentation, and built-in features like chat, storage, and match logic.
