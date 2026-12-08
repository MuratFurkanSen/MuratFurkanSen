# Hey, I'm Murat Furkan Şen (a.k.a. Fixie) 👋

**Computer Engineering · Dokuz Eylül University**

I'm a software developer who likes figuring out what happens underneath the abstraction.

Backend development and distributed systems are where I spend most of my time, but I have a habit of wandering into embedded systems, cryptography, machine learning, and infrastructure. Sometimes because the project demands it. Sometimes because I got curious about how something works and ended up building half of it.

I enjoy the parts of engineering where decisions actually matter: how services communicate, where state lives, what happens when something fails, and whether the architecture makes sense once the system grows beyond a demo.

I also enjoy building things just to understand them. Not every experiment needs to become a product.

---

## What I've Been Building

### [ShuBilet — Microservice Ticketing Platform](https://github.com/MrMirliva/shubilet)

**Java · Spring Boot · PostgreSQL · Eureka · Docker Compose · React**

A team-built intercity ticketing platform with separate services for authentication, members, expeditions, and payments.

The backend uses Spring Cloud Eureka for service discovery, with an API Gateway acting as the client-facing entry point and orchestrating requests across services.

The interesting part wasn't displaying bus schedules. It was figuring out how to split a relatively straightforward application into independently structured services without turning every request into a distributed mess.

The system includes role-aware workflows for customers, companies, and administrators, session-based authentication, service-to-service HTTP communication, and PostgreSQL-backed persistence.

### [IoT Smart Environmental Monitoring](https://github.com/MuratFurkanSen/IoTProject)

**ESP32 · MQTT · Python · LSTM · Real-Time Processing**

An end-to-end environmental monitoring system that connects physical sensor data to a live dashboard and an LSTM-based forecasting pipeline.

The ESP32 handles sensor acquisition and publishes measurements over MQTT. On the software side, the system processes incoming measurements and uses an LSTM model to forecast environmental conditions across multiple time horizons.

One of the more interesting challenges was combining model training and inference while the system continued processing incoming sensor readings.

This project got me interested in systems where hardware, networking, and software have to cooperate rather than exist in their own little worlds.

### [MeepleMind — Local RAG Assistant](https://github.com/MuratFurkanSen/MeepleMind)

**Python · FastAPI · SQLite · React · Microsoft Foundry Local · Qwen3**

I like board games. Reading three different sections of a rulebook just to settle one argument? Less enthusiastic.

MeepleMind is a fully local retrieval-augmented generation system that answers board-game rule questions using relevant rulebook excerpts.

Instead of sending documents to a cloud model, the application handles embedding generation and LLM inference locally through Microsoft Foundry Local.

The retrieval pipeline uses manually curated semantic chunks, ruleset metadata, SQLite for document and vector storage, and cosine similarity for ranking relevant sections.

The interesting engineering problems were retrieval quality, distinguishing rule variants, keeping responses grounded in source material, and running everything within local hardware constraints.

And yes, preparing the rulebooks probably taught me more board-game rules than actually playing them.

### [MedCipher — Computation on Encrypted Data](https://github.com/MuratFurkanSen/MedCipher)

**C++20 · Microsoft SEAL · CKKS · CMake · Python**

An experimental application exploring homomorphic encryption: performing mathematical operations on encrypted data without decrypting it during computation.

Built around Microsoft SEAL and the CKKS scheme, it evaluates operations on synthetic medical datasets, including aggregation, variance, covariance, correlation, weighted scoring, and polynomial evaluation.

The project uses SIMD-style ciphertext packing and separates encryption, homomorphic evaluation, and final decryption.

Beyond implementing the operations, the work involves measuring numerical approximation errors, ciphertext storage requirements, and the performance overhead of encrypted computation compared with plaintext equivalents.

The central question is simple: how much computation can we perform without exposing the underlying values, and what does that privacy cost?

---

## Beyond the Public Repositories

### Distributed Systems & Actor-Based IoT

During my software engineering internship at **ASELSAN**, I worked on a distributed IoT management system using **Akka.NET** and ASP.NET Core.

The system used actors to represent devices and coordinate sensor monitoring, event-driven triggers, and notifications.

Its clustered architecture separated the control API from worker nodes, with dynamic worker discovery and Docker Swarm deployment.

I also developed a network management prototype combining a React-based interactive topology interface, FastAPI backend, and real-time communication through SignalR.

It was a chance to work with distributed systems beyond architecture diagrams: actual messages, actors, cluster behavior, testing, and deployment.

### KETUM — Encrypted Handheld Communication

My senior engineering project is a pair of handheld devices designed for encrypted, half-duplex voice communication.

The development baseline combines:

- **ESP32-S3** for device control and audio processing
- **SX1262** radio transceivers with 433 MHz GFSK
- **Codec 2** for low-bitrate speech encoding
- **ChaCha20-Poly1305** for authenticated encryption
- Packet-level replay protection

The goal is to integrate audio capture, compression, secure packet transport, radio communication, and playback into a portable system.

It's currently in development, and I'm particularly interested in the trade-offs between bitrate, latency, packet size, radio reliability, and security overhead.

### Infrastructure & Other Experiments

Outside major projects, I maintain a small collection of experiments and self-hosted services.

My Raspberry Pi has been a playground for Linux services, scheduled automation, networking, and deployment. I've worked with systemd timers, Docker, reverse proxies, Cloudflare tunnels, and automated information pipelines.

I've also been exploring message brokers, container orchestration, and the mechanics behind distributed application infrastructure.

Not everything here is polished enough to deserve its own showcase. That's fine. Some repositories exist because I wanted to break something, understand why it broke, and rebuild it properly.

---

## Things I Enjoy Working With

**Backend & architecture:** Python, Java, C#, FastAPI, Spring Boot, ASP.NET Core, REST APIs, GraphQL, microservices, actor systems

**Distributed & real-time systems:** Akka.NET, MQTT, Kafka experiments, SignalR, WebSockets, service discovery, event-driven communication

**Data & AI:** PostgreSQL, MongoDB, SQLite, RAG pipelines, local LLM inference, PyTorch, LSTM

**Embedded & security:** ESP32, Raspberry Pi, C/C++, radio communication, authenticated encryption, homomorphic encryption

**Infrastructure & tooling:** Linux, Docker, Docker Compose, Docker Swarm, Git, GitHub, Cloudflare, shell scripting

These are technologies I've worked with at different depths, not a claim that I've mastered every single one.

---

## Outside the Terminal

I cycle, ice skate, play board games, travel when I can, and occasionally convince myself that starting another side project is a perfectly reasonable use of the weekend.

I like exploring unfamiliar places almost as much as exploring unfamiliar technology.

The projects tend to follow me home either way.

---

**Find me elsewhere:**

[Personal Website](https://muratfurkansen.com) · [LinkedIn](https://www.linkedin.com/in/muratfurkansen) · [GitHub](https://github.com/MuratFurkanSen)

---

> *"Nah, I'ma do my own thing."*
>
> — Miles Morales, Spider-Man: Across the Spider-Verse
