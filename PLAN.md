# End-to-End Habit Tracker — Learning & Build Plan

> [!IMPORTANT]
> **How We Work Together:**
> - **You write 100% of the code yourself.**
> - Before each stage, I teach you **how the tool works, its uses, when to use it, and when NOT to use it (Pros & Cons)**.
> - After each stage, you share your code/output for **review, debugging, and a quick concept check** before advancing.

---

## Target Architecture (What You Will Build by Stage 8)

```mermaid
flowchart LR
    User["Browser (User)"] --> UI["Frontend (HTML/CSS/JS -> React)"]
    UI -->|"HTTP / JSON + JWT"| API["Backend API (FastAPI)"]
    API -->|"PyMongo / Motor"| DB[("MongoDB Database")]
    GH["GitHub + Actions (CI/CD)"] -->|"Build & Push Image"| REG["Container Registry"]
    REG -->|"Deploy"| K8S["Docker -> Kubernetes -> Cloud"]
    K8S --- API
    K8S --- UI
    K8S --- DB
```

---

## Stage-by-Stage Plan

### Stage 0: Version Control & Project Structure
- **Tools:** Git, GitHub, `.gitignore`, project folder layout
- **Concepts to Learn:**
  - How Git snapshots and branches work
  - Why `venv/`, `node_modules/`, `__pycache__/`, and `.env` must never be committed
  - When Git branches/PRs matter vs solo quick commits
- **Build Goal:** Create `habit-tracker/` with `frontend/` and `backend/` folders, initialize Git, add `.gitignore`, and push initial repo to GitHub.
- **Done Criteria:** `git status` is clean, `.gitignore` blocks temp/secret files, and repo is live on GitHub.

---

### Stage 1: Plain Frontend Foundations (Pre-React)
- **Tools:** HTML5, CSS3 (Flexbox/Grid), Vanilla JavaScript, Browser DevTools (`F12`)
- **Concepts to Learn:**
  - **HTML:** Semantic tags, forms, and how the browser builds the **DOM**
  - **CSS:** Selectors, box model, Flexbox/Grid, conditional classes (`.completed`)
  - **JavaScript:** Events (`submit`, `click`), DOM manipulation, state arrays
  - **Pros & Cons:** Why plain HTML/CSS/JS is fast and dependency-free, and *where it breaks down* as UI grows
- **Build Goal:** Working Habit Tracker UI using an in-memory JS array (add habit, toggle done/undo, streak counter, delete habit, empty-input check).
- **Done Criteria:** All actions update the UI smoothly with zero errors in Browser DevTools Console.

---

### Stage 2: Backend REST API & Database
- **Tools:** Python, FastAPI, Pydantic, Uvicorn, MongoDB (local or Atlas), `.env` (`python-dotenv`)
- **Concepts to Learn:**
  - HTTP methods (`GET`, `POST`, `PUT`/`PATCH`, `DELETE`) & status codes (`200`, `201`, `400`, `404`, `422`)
  - Pydantic request/response schemas & validation
  - NoSQL document modeling (MongoDB) vs SQL tables — pros, cons, and when to choose each
  - Environment variables (`.env`) for DB connection strings
- **Build Goal:** Full CRUD FastAPI backend for habits (`/health`, `/habits`, `/habits/{id}`) backed by MongoDB.
- **Done Criteria:** All endpoints tested in `/docs` and data persists across server restarts.

---

### Stage 3: Connecting Frontend to Backend
- **Tools:** JavaScript `fetch()` (`async`/`await`), FastAPI `CORSMiddleware`, JSON
- **Concepts to Learn:**
  - Asynchronous requests (`Promise`, `async`/`await`), loading & error states
  - Same-Origin Policy & why **CORS** errors happen (and how to configure CORS safely—never blindly leave `*` in production)
- **Build Goal:** Replace the JS in-memory array from Stage 1 with real `fetch()` calls to your FastAPI + MongoDB backend.
- **Done Criteria:** Adding, toggling, or deleting a habit in the browser updates MongoDB and survives a page refresh.

---

### Stage 4: React & Understanding the MERN Stack
- **Tools:** Node.js, npm, Vite, React (`useState`, `useEffect`, components, props), plus **MERN Stack comparison** (MongoDB, Express.js, React, Node.js vs FastAPI)
- **Concepts to Learn:**
  - Virtual DOM & declarative UI: *why* React beats manual DOM manipulation for larger apps (and when React is overkill!)
  - Component hierarchy, props, state, controlled forms, `useEffect` data fetching
  - **MERN vs FARM (FastAPI + React + MongoDB):** Compare Express/Node.js with FastAPI (speed, typing, ecosystem, async model, when companies pick Node vs Python)
  - Optional mini-lab: build 1 small route in Express.js to compare side-by-side with FastAPI
- **Build Goal:** Rebuild the Habit Tracker frontend in React (Vite) talking to your FastAPI backend.
- **Done Criteria:** Clean component split (`HabitForm`, `HabitList`, `HabitItem`), full CRUD via FastAPI, no console warnings.

---

### Stage 5: Authentication, Security & Automated Testing
- **Tools:** JWT (JSON Web Tokens), password hashing (`bcrypt`/`passlib`), `pytest` + `TestClient`, input/error handling
- **Concepts to Learn:**
  - How stateless JWT auth works (register → hash password → login → Bearer token)
  - Security pitfalls (plain-text passwords, missing ownership checks, leaked secrets)
  - Automated API testing with `pytest` — why manual `/docs` testing isn't enough
- **Build Goal:** User signup/login, each user sees only their own habits, plus a `pytest` suite covering auth and habit CRUD.
- **Done Criteria:** `pytest` passes all tests; unauthenticated requests to `/habits` return `401`.

---

### Stage 6: Containerization with Docker & Docker Compose
- **Tools:** Docker, `Dockerfile`, `.dockerignore`, `docker-compose.yml`
- **Concepts to Learn:**
  - Containers vs Virtual Machines (pros, cons, when containers aren't needed)
  - Layers, caching, multi-stage builds (for React/Nginx), `.dockerignore`
  - Container networking & persistent volumes for MongoDB
- **Build Goal:** `Dockerfile` for FastAPI backend, `Dockerfile` (Nginx-served) for React frontend, and `docker-compose.yml` running Frontend + FastAPI + MongoDB together.
- **Done Criteria:** `docker compose up --build` starts the entire app cleanly from scratch on one command.

---

### Stage 7: Container Orchestration with Kubernetes (Local)
- **Tools:** Kubernetes (`kubectl`), Docker Desktop K8s or `minikube`, YAML manifests
- **Concepts to Learn:**
  - Why Docker Compose isn't enough in production vs when Kubernetes is overkill for tiny apps (pros & cons!)
  - Core objects: **Pod**, **Deployment**, **Service** (`ClusterIP`, `NodePort`/`LoadBalancer`), **ConfigMap**, **Secret**
  - Liveness & Readiness probes (`/health` endpoint) and horizontal scaling (`replicas`)
- **Build Goal:** Write K8s manifests for Backend, Frontend, and MongoDB (or Atlas connection), deploy locally, and scale backend replicas.
- **Done Criteria:** `kubectl get pods` shows all pods `Running` & `Ready`, app works via Service, and scaling to 2+ backend pods works.

---

### Stage 8: CI/CD & Cloud Deployment
- **Tools:** GitHub Actions, Container Registry (Docker Hub / GHCR / Artifact Registry), Cloud Platform (Cloud Run / Render / GKE / AWS)
- **Concepts to Learn:**
  - CI vs CD: automated testing + image builds on `git push`
  - Managed Serverless Containers (Cloud Run) vs Managed Kubernetes (GKE/EKS) — cost, complexity, pros & cons
  - Production logging, HTTPS, and basic monitoring
- **Build Goal:** GitHub Actions workflow that runs `pytest` and builds/pushes Docker images, plus live deployment to the cloud.
- **Done Criteria:** Public cloud URL loads your React Habit Tracker, talks to your FastAPI + MongoDB backend, and CI passes on GitHub.
