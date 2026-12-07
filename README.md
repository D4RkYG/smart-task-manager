# Smart Task Manager

A web app for planning your day. You write your tasks, organize them by category and priority, and a built-in **smart assistant** helps you sort, schedule and break them down.

> 🚧 **Work in progress.** I'm building it step by step as a learning project. Progress is tracked in the [roadmap](docs/ROADMAP.md).

## Features (planned)

**Task management**

- Create, edit and delete tasks
- Categories with colors (Study, Work, Personal, ...)
- Priority, due date, time estimate and status (To do / Doing / Done)
- Subtasks, search and filters
- Kanban board view

**Smart assistant** (written from scratch: it runs offline and uses no paid AI services)

- **Quick capture:** type `Finish OS report by Thursday 5pm #study !high ~2h` and the task is created with its category, priority, due date and time estimate.
- **Priority score:** ranks tasks by how urgent and how important they are.
- **Plan my day:** tell it how many hours you have and it builds a schedule from your most important tasks.
- **Auto-categorize:** suggests a category, learning from the tasks you have already sorted.
- **Break down:** splits a big task into smaller steps.

The assistant only suggests changes. Nothing is saved until you click **Confirm**.

## Tech stack

| Layer           | Technology                                                                  |
| --------------- | --------------------------------------------------------------------------- |
| Frontend        | React + Vite                                                                |
| Backend         | Python, FastAPI                                                             |
| Database        | SQLite (development), PostgreSQL (production)                               |
| Smart assistant | Python: rule-based parsing, scoring and scheduling algorithms, scikit-learn |

## Architecture

```
React GUI  ──HTTP/JSON──►  FastAPI backend  ──►  SQLite / PostgreSQL
(browser)                       │
                                └──►  Smart assistant (Python module)
                                      parser · scorer · scheduler · classifier
```

## Project structure

```
├── backend/    FastAPI app, database models, smart assistant, tests   (Phase 1)
├── frontend/   React app                                              (Phase 2)
├── docs/       Roadmap and notes
└── README.md
```

## Getting started

Setup steps will be added in Phase 1, once the backend runs.

Requirements: Python 3.14+, Node.js (LTS), Git.

## Why I built this

I'm building this app as a hands-on learning project. I want real experience with React and Python, and to see how a frontend, a backend and an SQL database work together in one complete app. I'm also interested in AI, so instead of paying for an AI service, I'm writing the smart assistant myself to understand how features like this actually work.

## License

MIT. See [LICENSE](LICENSE).
