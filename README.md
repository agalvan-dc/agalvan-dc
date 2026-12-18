<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="agalvan- — systems programming, C and Linux internals" src="assets/banner-light.svg" width="100%">
</picture>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=2400&pause=800&color=58A6FF&center=true&vCenter=true&width=820&lines=I+build+the+layer+below;malloc%2C+shells+%26+schedulers+from+scratch;C+%C2%B7+Linux+%C2%B7+POSIX+internals;FastAPI+%C2%B7+PostgreSQL+%C2%B7+Redis;Measure.+Test.+Ship." alt="I build the layer below" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:58a6ff&height=90&section=header&animation=fadeIn" width="100%" alt="" />

2nd-year Telecommunications Engineering student at UC3M · 42 Madrid, level 6.26 · **Open to fully remote part-time work (~20 h/week, flexible)**

I build the layers most people take for granted: **memory allocators, UNIX shells, concurrency primitives and graphics engines**. My favourite place is the boundary between C, the operating system and the hardware.

<a href="mailto:a.galvandecastro@gmail.com">
  <img src="https://img.shields.io/badge/Email-a.galvandecastro%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://www.linkedin.com/in/armando-galv%C3%A1n-31b88a434">
  <img src="https://img.shields.io/badge/LinkedIn-Armando%20Galv%C3%A1n-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<img src="https://img.shields.io/badge/42%20Madrid-Level%206.26-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 Madrid" />
<img src="https://img.shields.io/badge/UC3M-Telecommunications%20Engineering-A6192E?style=for-the-badge" alt="UC3M" />

</div>

```console
$ whoami
armando — 2nd-year Telecommunications Engineering (UC3M) + 42 Madrid, level 6.26
$ cat /proc/armando/status
State:    open to fully remote part-time work (~20 h/week, flexible, more in holidays)
Stack:    C · Python · Linux/POSIX · FastAPI · PostgreSQL/PostGIS · Redis · Docker
English:  C1 certified, full professional fluency
$ ./armando --mode=systems
[ok] allocator online · shell online · scheduler online · product shipped
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=4&section=header" width="100%" alt="" />

## Background

Two trainings, one way of working:

- **Telecommunications Engineering (GITT), Universidad Carlos III de Madrid** — 2nd year. Settled ground so far: programming and network programming, digital electronics, signals and circuits, linear systems, statistics, linear algebra and calculus, systems architecture and access networks.
- **42 Madrid** — project-based, peer-learning school with no lectures: every project is peer-reviewed and defended orally, and you unblock yourself. Level 6.26 in the Common Core, with advanced systems projects validated: a memory allocator from scratch (ft_malloc), a UNIX shell (Minishell), POSIX concurrency with FIFO/EDF schedulers (Codexion) and Docker infrastructure (Inception).
- **English:** C1 certified, full professional fluency.
- Outside code: federated swimming referee with the Federación Madrileña de Natación for three seasons — regulations, judgement and decisions under pressure, every weekend.

## Focus

| Area | What I enjoy working on |
| --- | --- |
| **Systems programming** | Processes, file descriptors, signals, POSIX threads, `mmap`/`brk` and dynamic memory. |
| **Algorithms & data structures** | Schedulers, graph search, pathfinding and sorting under strict operation budgets. |
| **Backend & infrastructure** | Async APIs, PostgreSQL, Redis, Docker, CI and reproducible, self-hosted deployments. |

I care about understanding the layer below: measuring instead of guessing, testing against reference behaviour, and leaving systems that are reproducible. Currently going deeper into operating-system internals, debuggers and performance tooling.

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=4&section=header" width="100%" alt="" />

## Selected projects

### [ft_malloc](https://github.com/agalvan-dc/ft_malloc) — a memory allocator from scratch

`C99` · `mmap arenas` · `76 size-class bins` · `boundary tags` · `thread-safe` · `LD_PRELOAD`

Implements `malloc`, `free`, `realloc`, `calloc` and allocation reports without libc. It uses mmap-backed arenas, packed chunk headers, automatic coalescing and per-thread caches, and ships as a shared library that can replace the system allocator at runtime. The 9-suite regression battery covers stress, threads, bounds, leaks and invalid frees.

**Why it stands out:** it is the project where every byte, alignment rule and syscall has to be justified.

### [Minishell](https://github.com/agalvan-dc/Minishell) — a UNIX shell in C

`C` · `GNU readline` · `fork/execve` · `pipes` · `signals` · `87 tests, 156 with Valgrind`

A complete REPL that tokenizes and parses input, expands variables, builds pipes and redirections, handles here-documents and signals, and executes built-ins or external binaries through `fork`/`execve`. No shell framework: the syscalls are the architecture.

**Why it stands out:** it is a full tour of process control, file-descriptor ownership and terminal behaviour, validated against Bash.

### [Codexion](https://github.com/agalvan-dc/Codexion) — a concurrent scheduler

`C` · `POSIX threads` · `mutexes` · `condition variables` · `FIFO / EDF` · `binary heap`

A Dining Philosophers-style simulation where coders share dongles and must keep compiling before they burn out. Dongle requests are arbitrated through a binary-heap priority queue with FIFO and EDF policies; a monitor thread detects burnout and every log line is serialized.

**Why it stands out:** deadlocks, starvation, fair scheduling and resource cleanup all live in one small, testable system.

### [Raycaster](https://github.com/agalvan-dc/Raycaster) — a pseudo-3D engine

`C` · `SDL2` · `DDA raycasting` · `textured walls` · `collision sliding` · `minimap`

A Wolfenstein-style engine built from first principles: camera plane, perpendicular wall distance to remove the fisheye effect, textured walls, a live minimap, sliding collisions and mouse-look. Pure C math and SDL2, with no game engine underneath.

**Why it stands out:** it turns vectors, grid traversal and frame-by-frame projection into something you can walk around in.

## More public work

| Project | Stack | What it does |
| --- | --- | --- |
| [**A-Maze-Ing**](https://github.com/agalvan-dc/A-Maze-Ing) | `Python` `MLX` `NumPy` | Recursive-backtracking maze generator, BFS/A* solver, terminal and pseudo-3D renderers, plus a reusable `mazegen` package. |
| [**Fly-in**](https://github.com/agalvan-dc/Fly-in) | `Python` `Pydantic` `Pygame` `Docker` | Drone-swarm routing engine with graph search, node/link capacity constraints, restricted zones, dynamic detours and a visualizer. |
| [**Inception**](https://github.com/agalvan-dc/Inception) | `Docker` `NGINX` `MariaDB` `Redis` | Containerized web stack built from scratch with Docker Compose, TLS, secrets and a reverse proxy. |
| [**Push_Swap**](https://github.com/agalvan-dc/Push_Swap) | `C` `Algorithms` `Make` | Adaptive sorting under a strict operation budget: simple, chunk and radix-style strategies with a disorder metric and benchmark mode. |
| [**Call-Me-Maybe**](https://github.com/agalvan-dc/Call-Me-Maybe) | `Python` `Transformers` `Pydantic` | Function calling for a small local LLM using constrained decoding, schema validation and a CPU-only Qwen model. |
| [**dotfiles**](https://github.com/agalvan-dc/dotfiles) | `Lua` `Shell` `Neovim` | Portable Neovim, tmux and Bash environment tuned for C, Rust and Python workflows. |

**42 foundations:** [libft](https://github.com/agalvan-dc/libft) · [ft_printf](https://github.com/agalvan-dc/ft_printf) · [get_next_line](https://github.com/agalvan-dc/ft_get_next_line) · [BSQ](https://github.com/agalvan-dc/BSQ) · [Python Modules](https://github.com/agalvan-dc/Python_modules)

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=4&section=header" width="100%" alt="" />

## A complete product, shipped end to end

Systems work is not only kernels and allocators: it is also taking a real product from design to a tested, self-hosted deployment and closing it properly.

```mermaid
flowchart LR
    subgraph Client["Flutter client"]
        UI["Riverpod UI<br/>offline outbox"]
    end
    subgraph Host["Debian host · Docker Compose"]
        API["FastAPI async<br/>REST + WebSocket"]
        DB[("PostgreSQL 16<br/>PostGIS")]
        R[("Redis<br/>pub/sub · rate limit")]
    end
    UI -- "HTTPS/WSS via Tailscale" --> API
    API --> DB
    API --> R
    API -- "FCM push" --> UI
```

- **Our Places** — a finished, fully tested private product: a shared journal app for two, self-hosted on Debian. Flutter/Riverpod client; async FastAPI backend with PostgreSQL/PostGIS and Redis; WebSockets and presence-aware push; Argon2id auth with rotating refresh tokens and reuse detection; hardened Docker Compose behind Tailscale; backups with checksums and a tested restore. 503 backend tests defined (345 unit + 158 integration against real PostGIS/Redis), ~200 Flutter tests, 74.7% coverage with a 70% CI gate, 18 Alembic migrations and an incident runbook.
- **RAG against the machine** — code-aware retrieval over the vLLM source tree: AST/Markdown chunking, hand-written BM25, constrained generation and recall evaluation.

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=6,11,20&height=4&section=header" width="100%" alt="" />

## Tech stack

<div align="center">

**Systems & languages**

<img src="https://skillicons.dev/icons?i=c,py,bash,linux,git,neovim&theme=dark&perline=6" alt="C, Python, Bash, Linux, Git, Neovim" height="52" />

**Backend & data**

<img src="https://skillicons.dev/icons?i=fastapi,postgres,redis,sqlite&theme=dark&perline=6" alt="FastAPI, PostgreSQL, Redis, SQLite" height="52" />

**Infrastructure & tooling**

<img src="https://skillicons.dev/icons?i=docker,nginx,githubactions,github,vscode&theme=dark&perline=6" alt="Docker, NGINX, GitHub Actions, GitHub, VS Code" height="52" />

<sub>POSIX syscalls · pthreads · Valgrind · GDB · GNU Make · Pydantic · pytest · uv · SQL</sub>

</div>

## GitHub activity

<div align="center">
  <img src="github-metrics.svg" alt="GitHub metrics: languages, contribution calendar, activity and repositories" width="380" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=agalvan-dc&layout=compact&theme=transparent&hide_border=true" alt="Most used languages" height="130" />
  <img src="https://streak-stats.demolab.com/?user=agalvan-dc&theme=transparent&hide_border=true" alt="Contribution streak" height="130" />
</div>

## Contact

Open to fully remote part-time roles in systems, backend or telecommunications software (20 h/week during term time, more during holidays). Always glad to talk about systems, low-level code, tooling or a good debugging story.

- Email: [a.galvandecastro@gmail.com](mailto:a.galvandecastro@gmail.com)
- LinkedIn: [Armando Galván](https://www.linkedin.com/in/armando-galv%C3%A1n-31b88a434)
- GitHub: [@agalvan-dc](https://github.com/agalvan-dc)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:58a6ff,50:1f6feb,100:0d1117&height=90&section=footer&animation=fadeIn" width="100%" alt="" />
  <sub>Profile assets generated with <a href="https://github.com/lowlighter/metrics">lowlighter/metrics</a>.</sub>
</div>
