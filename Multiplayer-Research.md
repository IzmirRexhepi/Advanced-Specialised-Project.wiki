# Multiplayer Architecture Research

## What is multiplayer architeture?

Multiplayer architecture refers to the design and implementation of various structures that a game can incorporate to enable multiple players to interact and play simultaneously with a shared game enviroment. It specifies the exchange of data, handling of game states and appearance of synchronisation between devices or users that are connected. 

## Background of Multiplayer Architecture and origins

The background of multiplayer architecture evolves by the need to support gaming experiences across multiple players and devices. Early multiplayer was handled in a primitive way using the peer-to-peer methods [AddLinkToPeerToPeer]. As games became complex and the player bases expanded, more robust architectures were needed. The first multiplayer experiments were games like Spacewar back in 1962 that allowed players to interact on the same machine, which built the groundwork for multiplayer concepts. In the 1970s and 1980s was the rise of network games such as Netrek and Maze War. These games were one of the early games that allowed players on different machines to interact with each other. As the internet connectivity improves, it led in 1990 to the widespread standard of the client-server model [AddLinkClientServer] in games. That helps to have a reliable and secure multilayer experience by offering better control over the game state and minimising issues like cheating and desynchronisation. [Add Scalable and MMOs here.] 

Related words for multiplayer architecture:

Network architecture is a wide phrase that refers to the framework of communication and data exchange surrounding network applications, such as gaming.  [AddNetworkArchitectureLink]

The phrase "game networking model" refers to the network implementation used in games, which might be client-server or peer-to-peer.  More information or examples of game networking models [AddNetworkModelRef].

## Why is a multiplayer architecture important?

Multiplayer architecture is essential for scaling a game to handle more players and gaming servers while maintaining fairness and avoiding latency and crashes.   As a consequence, players may join games immediately and enjoy a seamless, exciting gaming experience.

## How does it differ from single-player or offline systems?

Multiplayer design differs from single-player or offline systems in a few key ways, including network synchronisation of the game state, network latency management, user inputs, and cheating prevention among several players across a network.

Network synchronisation helps in that the game state across all players' devices is constantly in sync. Information like player position and actions are shared and updated.

The "ping" or network latency is what manages the lag between the player's actions and the game's response. An unappealing gaming experience may result from a high latency. Lag or desynchronisation are the most frequent problems. methods to lessen the consequences, such as server reconciliation and client-side prediction.

A variety of cheating techniques, including aimbots and wallhacks, are covered by cheating prevention.  Developers frequently employ the client-server approach to stop it since it minimises client-side manipulating because the server will retain authorisation authority over the game state.

Single-player games operate exclusively on local devices, eliminating worries about network synchronisation, latency, and external cheating.

## Responsibilities of a multiplayer architecture

A multiplayer architecture contains numerous key features that provide a smooth and fair gameplay experience.

One of the tasks is state synchronisation, which ensures that the game remains constant across all connected participants.  In the client-server architecture, the server is the legitimate source that communicates the right status to all clients.  Peer-to-peer requires each participant to share, validate, and update with other clients, increasing complexity and synchronisation concerns.

Latency Management is responsible for reducing the time between player actions and visible consequences.  Client-side prediction, which estimates the client consequence of the player inputs in order to disguise delay, and server reconciliation, which compares projected actions to reality and corrects mistakes.

Authority and trust decide whether the client or the server owns the truth about the game state.  Authoritative servers assist to avoid typical kinds of cheating by requiring the client to issue a request rather than changing the game state directly.

Cheating prevention is responsible for protecting the game logic against cheating.  Client-side logic can be susceptible, therefore server-authoritative configurations reduce it.  Another option to avoid cheating is to include anti-cheat techniques such as communication encryption, validation layers, and a minimum client trust code.

Scalability effectively handles rising player numbers and sessions by utilising a dedicated server and many game instances.  Load balancing, which distributes players equally throughout the server to avoid overload, and data sharding, which splits game data into smaller sections to minimise server burden, both increase performance.

Session Management and Player Matching manage player sessions, lobbies, and matchmaking, which includes player discovery to assist players in finding available games or friends, lobby creation to create a waiting area for players to gather before the match, and session persistence to keep progress and connection stable.  Even the player disconnects and rejoins.  Cloud services or backend orchestration systems are commonly utilised to automate streamlined deployment.

Common models were client-server architecture [AddLinkClientServer], peer-to-peer (P2P) archtecture[AddLinkP2P] and] and hybrid architecture [AddLinkHybrid]. More about diffrent network models can be found here[AddNetworkModelsListRef].

## Models Considered

| Model       | Description                                        | Suitability          |
|-------------|----------------------------------------------------|----------------------|

---

## Nakama vs. OpenMatch

| Feature       | Nakama         | OpenMatch         |
|---------------|----------------|--------------------|

---
