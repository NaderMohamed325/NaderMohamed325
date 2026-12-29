<div align="center">

```text
███╗   ██╗ █████╗ ██████╗ ███████╗██████╗
████╗  ██║██╔══██╗██╔══██╗██╔════╝██╔══██╗
██╔██╗ ██║███████║██║  ██║█████╗  ██████╔╝
██║╚██╗██║██╔══██║██║  ██║██╔══╝  ██╔══██╗
██║ ╚████║██║  ██║██████╔╝███████╗██║  ██║
╚═╝  ╚═══╝╚═╝  ╚═╝╚═════╝ ╚══════╝╚═╝  ╚═╝
```

# Nader Mohamed

### Backend Engineer · Distributed Systems · Systems Programming

I build backends in Java and Spring Boot, and rebuild the layers underneath them to learn how they work.

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=github&logoColor=white)](https://nadermohamed325.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/nadermohamed325)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nadoormohamed30@gmail.com)

</div>

---

## `$ whoami`

```yaml
name: Nader Mohamed
role: Backend Engineer
location: Kuwait

education:
  degree: B.Sc. Electronics & Communications Engineering
  university: Mansoura University
  grade: 90%

works_on:
  - Backend architecture, REST & GraphQL APIs
  - Real-time and event-driven systems
  - Networking and low-level programming

exploring:
  - Database internals and distributed databases
  - Platform engineering
```

---

## Featured projects

### 🚗 Yaquod: autonomous ride-sharing backend

The backend that connects riders to a fleet of self-driving vehicles. Graduation project, built by a team of 8 under **STMicroelectronics** mentorship.


```mermaid
flowchart LR
    C[Client apps] <-->|REST| S[Spring Boot API]
    V[Vehicles] <-->|MQTT| M[Mosquitto broker]
    M <--> S
    S <-->|geospatial queries| P[(PostGIS)]
    S <-->|Pub/Sub, keyspace notifications| R[(Redis)]
```


- **Vehicle communication** runs over MQTT, separate from the REST API that clients use
- **Location queries** run inside the database with PostGIS
- **Live state** spreads through Redis Pub/Sub, and keyspace notifications react when keys change or expire
- **20+ REST endpoints** and **377 unit tests** with Mockito, deployed with Docker

`Spring Boot` `PostGIS` `Redis` `MQTT` `Mosquitto` `Docker`

### 🦀 [trust](https://github.com/NaderMohamed325/trust): userspace TCP/IP stack

TCP written from scratch in Rust. It reads raw IPv4 packets from a Linux TUN interface and answers them itself, without the kernel's TCP implementation.

- Parses IPv4 and TCP headers, then builds replies with recalculated checksums
- Completes the passive-open handshake and handles FIN and RST
- Tracks each connection separately by source and destination address and port
- Answered **20 of 20** `hping3` SYN probes, with a **1.4 ms** average round trip

Next: retransmission timers, congestion control and idle connection cleanup.

`Rust` `Linux TUN` `TCP/IP`


---

## Tech stack

| Area | Tools |
|:--|:--|
| **Languages** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white) |
| **Messaging & infra** | ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NaderMohamed325/NaderMohamed325/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NaderMohamed325/NaderMohamed325/output/github-contribution-grid-snake.svg" />
  <img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/NaderMohamed325/NaderMohamed325/output/github-contribution-grid-snake.svg" />
</picture>

</div>
