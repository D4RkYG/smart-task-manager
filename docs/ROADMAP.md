# Roadmap

Each phase ends with something that works, committed and pushed to GitHub.
Tick a box (`[x]`) when a step is done.

## Phase 0: Setup
- [x] Install Python 3.14 and Node.js (LTS)
- [x] Create the project folder and the GitHub repo
- [x] README, .gitignore, LICENSE and this roadmap
- [ ] **My task:** write the "Why I built this" section of the README, then commit and push it myself

## Phase 1: Backend + database (FastAPI + SQLite)
- [ ] Virtual environment and a "hello" endpoint
- [ ] Database models: `Task` and `Category`
- [ ] Create / read / update / delete endpoints: `/api/tasks`, `/api/categories`
- [ ] Filters (status, category, due date) and search by title
- [ ] Subtasks (a task can have a parent task)
- [ ] Tests with pytest
- [ ] **My feature:** to be chosen at the start of the phase

## Phase 2: GUI (React + Vite)
- [ ] React app that loads tasks from the API
- [ ] Task list and add/edit form
- [ ] Categories with colors, filters and search
- [ ] Kanban board (To do / Doing / Done) with drag and drop
- [ ] **My feature:** to be chosen at the start of the phase

## Phase 3: Smart assistant (built from scratch, free, offline)
- [ ] Quick capture: turn `Finish OS report by Thursday 5pm #study !high ~2h` into a task
- [ ] Priority score: rank tasks by urgency and importance
- [ ] Plan my day: fit the best tasks into the hours I have (scheduling algorithm)
- [ ] Auto-categorize: keyword rules first, then a Naive Bayes classifier trained on my own tasks
- [ ] Break down: split big tasks into steps using templates
- [ ] Assistant panel in the GUI, with **Confirm** before anything is saved
- [ ] Unit tests for the parser, scorer and scheduler
- [ ] **My feature:** to be chosen at the start of the phase

## Phase 4: Polish and deploy
- [ ] User accounts (login, hashed passwords, tokens)
- [ ] Switch to PostgreSQL
- [ ] Docker
- [ ] GitHub Actions: run the tests on every push
- [ ] Deploy on a free hosting tier
- [ ] Screenshots or a GIF in the README

## Phase 5 (optional): Local AI model
- [ ] Run a small open model on my own PC with Ollama (free, no API key)
- [ ] Connect it to the assistant for free-text chat and smarter task breakdowns
