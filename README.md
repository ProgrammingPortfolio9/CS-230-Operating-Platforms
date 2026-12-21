# CS 230 Portfolio: The Gaming Room Software Design Document
**Author:** Justin Shahan  
**Course:** CS 230 – Operating Platforms  
**Artifact:** Software Design Document (v3.0) – *Draw It or Lose It*  

---

## Project Overview
**The Gaming Room** is an entertainment company seeking to transition their existing Android-based game, *Draw It or Lose It*, into a cross-platform, multiplayer web experience accessible across mobile, Mac, and PC devices. The client required a modernized architecture that maintains the original core game mechanics—a four-round, one-minute drawing contest—while eliminating platform fragmentation. 

Key technical requirements included:
- Supporting multiple teams per game and multiple players per team.
- Enforcing unique IDs and unique names across all entities (Games, Teams, and Players).
- Maintaining a single centralized `GameService` instance in memory.
- Synchronizing drawings, guesses, and round timers in real time across heterogeneous devices without client-side timing drift or lag.

---

## Reflection

### 1. What I Did Particularly Well in Developing This Documentation
In this document, I effectively bridged high-level client requirements with concrete, low-level technical architecture. I clearly articulated:
- **Design Patterns:** How the **Singleton pattern** restricts `GameService` to a single memory footprint, and how the **Iterator pattern** traverses existing entity lists to prevent duplicate names.
- **Operating Platform Trade-offs:** The OS evaluation matrix clearly justifies choosing a 64-bit Ubuntu Linux server over Windows or macOS due to licensing costs, containerization efficiency, and low JVM overhead.
- **Data & Network Architecture:** The recommendations map out clear physical implementations, from dual-tier storage (in-memory Redis/RAM for active games and PostgreSQL on an `ext4` journaling filesystem for persistent records) to encrypted WebSockets (WSS/TLS) for low-latency client-server messaging.

### 2. Value of the Design Document in Developing Code
Working through the SDD before writing or refactoring code was instrumental in establishing clean boundaries and data structures. It forced me to establish the abstract `Entity` parent class early, ensuring that `Game`, `Team`, and `Player` shared common ID and naming mechanics without duplicating code. Furthermore, defining server-authoritative logic in the design phase prevented the common pitfall of relying on client-side timers, which would have opened the game to cheating and desynchronization across devices with spotty network connections.

### 3. Areas for Future Revision and Improvement
If I could revise one section of this document, I would expand the **System Architecture View** and **Scalability Strategy**. While the document details the Docker deployment on Linux, it lacks a formal UML component/deployment diagram illustrating:
- How incoming WebSocket connections would be managed by a reverse proxy and load balancer (such as Nginx).
- How multiple containerized instances of the game service would share state across a distributed Redis cluster as player count scales from hundreds to thousands. Adding this would provide a true production-ready blueprint for cloud deployment.

### 4. Interpreting and Implementing User Needs
User needs were defined by accessibility, fairness, and performance:
- **Cross-Platform Accessibility:** Users do not want to download separate apps on Mac, PC, iOS, and Android. By recommending responsive web frontends (HTML5/JavaScript) communicating via JSON, any browser becomes a client from a single codebase.
- **Real-Time Fairness:** Because drawing games rely on split-second guessing, all clocks run strictly on the server. If a player drops connection or lags, the game continues seamlessly for others, and the disconnected user can rejoin via their unique session token.
- **Importance of User-Centric Design:** Considering user experience upfront ensures that technical constraints—such as battery life on mobile devices and cellular latency—are addressed in the system architecture (e.g., using lightweight WebSockets and offloading heavy compute to the backend) before any code is deployed.

### 5. Approach to Software Design and Future Strategies
My approach was driven by modularity, separation of concerns, and defense-in-depth:
- **Object-Oriented & Design Patterns:** Used Gang of Four (GoF) patterns (Singleton, Iterator) and inheritance (`Entity`) to write clean, reusable, and secure object models.
- **OS-Level Best Practices:** Followed the principle of least privilege by running the Java service under a non-root Linux user, locking down ports via UFW, and leveraging JVM Garbage Collection for automatic memory reclamation after each match.
- **Future Strategies:** On future projects, I will adopt an API-first and cloud-native approach from day one, utilizing automated infrastructure-as-code (IaC) templates and early threat modeling to guarantee that security, persistence, and scalability are built into the initial architectural prototype.
