# Arshad

**Backend developer — Java, Spring Boot, real-time systems.**
Delhi, India · Final year, Bachelor of Software Development (TISS Mumbai, 2027)

[Portfolio](https://arshad-developer-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/arshaddev01/) · [Email](mailto:arshad9922ali@gmail.com)

---

## About

I build backend systems and learn by shipping them, not by collecting tutorials. Most of my time right now goes into one project: a real-time chat backend in Spring Boot. Working on it has taught me more about WebSockets, session handling, and message routing than any course did — including why I moved from STOMP to native WebSocket when I needed control over how messages reach a specific user instead of broadcasting to everyone.

I'm currently going deeper on system design and AI integration, and applying both to the projects below rather than studying them in isolation.

## Selected work

### [Chat Application](https://github.com/kentakaa/Chat-application)
Privacy-first real-time messaging — direct messages are opt-in, so nobody can message you without an accepted connection request.

- Native WebSocket with session-bound authentication at handshake, so sender identity can't be spoofed
- Thread-safe connection registry routes messages only to the intended recipient — no broadcast-to-all
- One MongoDB schema serving both direct and group conversations
- Monitoring with Spring Boot Actuator, Micrometer, Prometheus, and Grafana

`Java 21` · `Spring Boot` · `Spring Security` · `Native WebSocket` · `MongoDB` · `Docker`

### [Retrieval-Augmented Generation](https://github.com/kentakaa/Retrieval-Augmented-Generation)
A RAG pipeline for asking questions over documents and getting answers grounded in the source text instead of model memory.

- Chunking and embedding pipeline for indexing documents
- Semantic retrieval over the indexed content
- Answers generated from retrieved context

`Python` · `LLM APIs` · `Embeddings` · `Vector search`

### [Hospital Management System](https://github.com/kentakaa/hospital-management-system)
Appointments, doctor schedules, and patient records with separate dashboards for admin, doctor, and patient.

- Role-based access with session authentication
- Appointment booking against live doctor schedules

`PHP` · `MySQL` · `HTML/CSS/JavaScript`

### [Bug Tracking API](https://github.com/kentakaa/bug-tracking-system)
A small FastAPI service for creating test cases, reporting bugs, and tracking their status — built for a software testing course, kept because the test suite is honest.

- Validated request/response models with Pydantic
- 20 automated tests with pytest
- Interactive docs via Swagger UI

`Python` · `FastAPI` · `Pydantic` · `pytest`

## Stack

| Area | Tools |
|---|---|
| Languages | Java · Python · SQL · JavaScript |
| Backend | Spring Boot · Spring Security · JWT · WebSocket · REST APIs · FastAPI |
| Databases | PostgreSQL · MongoDB · MySQL |
| AI | RAG · LLM APIs · Embeddings · Prompt engineering |
| Tools | Docker · Git · Postman · IntelliJ IDEA · Linux |

## Currently

- Hardening the chat backend: group moderation, rate limiting, more tests
- Practising DSA daily — submissions in [neetcode-submissions](https://github.com/kentakaa/neetcode-submissions)
- Open to backend SDE internships and roles

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kentakaa&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" width="48%" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kentakaa&layout=compact&theme=tokyonight&hide_border=true" width="48%" alt="Top languages" />
</p>
