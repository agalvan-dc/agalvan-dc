<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="agalvan- — systems programming, C and Linux internals" src="assets/banner-light.svg" width="100%">
</picture>

**Software engineering student at 42 Madrid**

I build the layers most people take for granted: **memory allocators, UNIX shells, concurrency primitives and graphics engines**. My favourite place is the boundary between C, the operating system and the hardware.

<a href="mailto:a.galvandecastro@gmail.com">
  <img src="https://img.shields.io/badge/Email-a.galvandecastro%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://github.com/agalvan-dc">
  <img src="https://img.shields.io/badge/GitHub-agalvan--dc-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
</a>
<img src="https://img.shields.io/badge/42%20Madrid-Student-000000?style=flat-square&logo=42&logoColor=white" alt="42 Madrid" />
<img src="https://komarev.com/ghpvc/?username=agalvan-dc&color=a371f7&style=flat-square" alt="Profile views" />

</div>

---

## Focus

| Area | What I enjoy working on |
| --- | --- |
| **Systems programming** | Processes, file descriptors, signals, POSIX threads, `mmap`/`brk` and dynamic memory. |
| **Algorithms & data structures** | Schedulers, graph search, pathfinding and sorting under strict operation budgets. |
| **Tooling & infrastructure** | Linux, Make, Docker, CI and reproducible development environments. |

I care about understanding the layer below: measuring instead of guessing, testing against reference behaviour, and leaving systems that are reproducible. Currently going deeper into operating-system internals, debuggers and performance tooling.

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

## Currently building

Private repositories, documented and tested but not public yet:

- **Our Places** — full-stack shared-journal app: Flutter/Riverpod client, FastAPI + PostgreSQL/PostGIS backend, Redis, WebSockets, Docker and CI. 500+ backend tests and 200 Flutter test declarations.
- **RAG against the machine** — code-aware retrieval over the vLLM source tree: AST/Markdown chunking, hand-written BM25, constrained generation and recall evaluation.

## Tech stack

**Languages**

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

**Systems**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![POSIX](https://img.shields.io/badge/POSIX-syscalls-4E9A06?style=flat-square)
![pthreads](https://img.shields.io/badge/pthreads-concurrency-8A2BE2?style=flat-square)
![Valgrind](https://img.shields.io/badge/Valgrind-memory%20checks-6E4C13?style=flat-square)
![GDB](https://img.shields.io/badge/GDB-debugging-A42E2B?style=flat-square)
![GNU Make](https://img.shields.io/badge/GNU%20Make-build-427819?style=flat-square&logo=gnu-make&logoColor=white)

**Infrastructure & tooling**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F1502F?style=flat-square&logo=git&logoColor=white)
![Neovim](https://img.shields.io/badge/Neovim-57A143?style=flat-square&logo=neovim&logoColor=white)

**Python ecosystem**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white)

## GitHub activity

<p align="center">
  <img src="github-metrics.svg" alt="GitHub metrics: languages, contribution calendar, activity and repositories" width="480" />
</p>

### Contribution snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="github-snake.svg" />
  <img alt="Contribution snake" src="github-snake.svg" />
</picture>

## Contact

Always open to talk about systems, low-level code, tooling or a good debugging story.

- Email: [a.galvandecastro@gmail.com](mailto:a.galvandecastro@gmail.com)
- GitHub: [@agalvan-dc](https://github.com/agalvan-dc)

---

<div align="center">
  <sub>Profile assets generated with <a href="https://github.com/lowlighter/metrics">lowlighter/metrics</a> and <a href="https://github.com/Platane/snk">Platane/snk</a>.</sub>
</div>
