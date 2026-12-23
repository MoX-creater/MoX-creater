<h1 align="center">Mohit</h1>
<p align="center">
Backend & Systems-Focused Developer — Undergraduate, Class of 2027
</p>

<p align="center">
<a href="https://www.linkedin.com/in/mohit-mahanta-027778290/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white"></a>
<a href="https://portfolio1-7zp.pages.dev/"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=cloudflarepages&logoColor=white"></a>
<a href="mailto:mohitk3001@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

## About

Fourth-year undergraduate with a focus on backend development and systems-level engineering. Experienced across the full stack, with particular interest in distributed systems, caching, message-driven architectures, and data engineering.

---

## Technical Stack

**Languages & Frameworks**
<p>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white">
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB">
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white">
<img src="https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
</p>

**Data & Analytics**
<p>
<img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white">
<img src="https://img.shields.io/badge/Recharts-22B5BF?style=flat-square&logo=chartdotjs&logoColor=white">
</p>

**Infrastructure & Tools**
<p>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white">
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=white">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
</p>

---

## GitHub Statistics

<p align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=MoX-creater&show_icons=true&theme=default" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=MoX-creater&layout=compact" />
</p>

---

## Featured Projects

**[High-Concurrency Flash Sale Engine](https://github.com/MoX-creater/Flash-Sale-Concurrency-App)**
`Spring Boot` `Redis` `PostgreSQL` `RabbitMQ` `Docker`

- Backend for flash sale traffic, designed so stock is never oversold
- Atomic inventory reservation with Redis Lua scripts, plus per-user rate limiting with Redisson
- RabbitMQ decouples requests from database writes, with manual acks, bounded retries and a dead-letter queue
- Idempotent compensation restores stock exactly once when an order fails
- Concurrency and pipeline tests run against real Postgres, Redis and RabbitMQ through Testcontainers

**[Black-box Timing Leak Detector](https://github.com/MoX-creater/Black-box-timing-leak-detector)** · [Live demo](https://black-box-timing-leak-detector.onrender.com)
`Node.js` `Express` `Statistics` `SSE` `Docker`

- Checks whether a login or password-reset endpoint reveals that an account exists through response-time differences, without access to its source code
- Interleaves seeded requests and applies a Mann-Whitney U test, reporting leak, no leak detected (with measured sensitivity) or inconclusive
- CLI for authorized targets and a web dashboard restricted to built-in vulnerable and fixed demos
- Benchmarked on those demos: leak flagged in 90/90 vulnerable trials, no false positives in 90 fixed trials (4 inconclusive)
- Built solo in a four-day hackathon with an AI coding agent (GPT 6 Astra): I set the scope, reviewed each step and verified the results ([workflow log](https://github.com/MoX-creater/Black-box-timing-leak-detector/blob/HEAD/AI_WORKFLOW.md))

**[RAG-Powered Portfolio Chatbot](https://github.com/MoX-creater/Portfolio)**
`Node.js` `Express` `React` `Google Gemini API` `Firebase/Firestore` `SSE`

- Retrieval-augmented generation chatbot embedded in this portfolio site, grounding every answer in a curated knowledge base rather than free-form generation
- Chunks source docs, embeds them via the Gemini API, and retrieves by similarity search against Firestore at query time
- Streams responses to the client over Server-Sent Events
- Custom evaluation harness scoring answers on faithfulness, relevance, and correct refusal on out-of-scope questions
- Hardened for production with rate limiting and a CORS allowlist

**[Olist E-Commerce Analytics Pipeline](https://github.com/MoX-creater/Olist-E-commerce-Analytics-dbt)**
`Node.js` `PostgreSQL` `dbt` `Express` `React` `Recharts` `GitHub Actions`

- End-to-end data engineering pipeline built on the Olist Brazilian e-commerce dataset
- Ingestion layer in Node.js loads raw CSVs into a Postgres raw schema
- dbt models transform data through staging → intermediate → marts layers, with docs published as a static site
- CI-driven transformation: dbt runs via GitHub Actions against hosted Postgres on every change
- Custom analytics dashboard (Express API + React/Recharts) built after pivoting off Metabase due to free-tier hosting RAM limits

**[P2P File Sharing App](https://github.com/MoX-creater/DropLink-P2P-file-sharing)**
`React` `WebRTC` `Node.js` `Express` `WebSockets`

- Peer-to-peer file transfer tool using WebRTC for direct browser-to-browser transfers
- WebSocket signaling server to establish connections
- STUN/ICE for NAT traversal
- Achieved transfer speeds up to 2-8 MB/s under favorable local conditions

**[Typing Speed Web App](https://github.com/MoX-creater/Typing-Speed-Website)**
`React` `Node.js` `Express` `Socket.io` `Firebase/Firestore` `Gemini API`

- Full-stack typing test platform with solo tests, live multiplayer race rooms, and AI-driven personalization
- Real-time race sync built with Socket.io
- Per-user typing telemetry (WPM trends, accuracy by character class, error patterns) stored in Firestore
- Gemini-powered pipeline generating adaptive practice passages and post-session performance summaries
- Includes auth, leaderboards, and friends system

---

## Achievements

- 700+ DSA problems solved on LeetCode in Java (rating 1700)
- Semifinalist, Flipkart GRiD 8.0
- Cleared multiple rounds of Amazon HackOn; reached Round 2 of Adobe UniHackathon

---

<p align="center">Open to backend and full-stack internship opportunities.</p>
