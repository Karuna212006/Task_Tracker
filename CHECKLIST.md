# Habit Tracker — Progress & Monitoring Checklist

> [!NOTE]
> **Rules:** Mark an item `[x]` only after **you** build and test it yourself and we review it together.

---

## Overall Progress Tracker

| Stage | Topic | Status | Mentor Verified |
| :--- | :--- | :--- | :--- |
| **Stage 0** | Git, GitHub & Project Setup | `In Progress` | [ ] |
| **Stage 1** | HTML, CSS & Vanilla JavaScript | `Not Started` | [ ] |
| **Stage 2** | FastAPI + MongoDB + `.env` | `Not Started` | [ ] |
| **Stage 3** | Connect Frontend to Backend (`fetch` + CORS) | `Not Started` | [ ] |
| **Stage 4** | React + MERN Comparison | `Not Started` | [ ] |
| **Stage 5** | Authentication (JWT) & `pytest` Testing | `Not Started` | [ ] |
| **Stage 6** | Docker & Docker Compose | `Not Started` | [ ] |
| **Stage 7** | Kubernetes (Local Cluster) | `Not Started` | [ ] |
| **Stage 8** | CI/CD (GitHub Actions) & Cloud Deploy | `Not Started` | [ ] |

---

## Stage 0: Git, GitHub & Project Structure
- **Concept Check**
  - [ ] Understand what Git does vs GitHub
  - [ ] Know what files belong in `.gitignore` (`venv/`, `node_modules/`, `__pycache__/`, `.env`) and why
- **Build Tasks**
  - [ ] Create `habit-tracker/` with `frontend/` and `backend/` folders
  - [ ] Run `git init` and create `.gitignore`
  - [ ] Create a GitHub repository and push initial commit
- **Mentor Check:** [ ] Folder layout & `.gitignore` reviewed

---

## Stage 1: HTML, CSS & Vanilla JavaScript
- **Concept Check**
  - [ ] Understand how HTML creates the DOM tree (pros/cons)
  - [ ] Understand CSS Flexbox/Grid & class toggling (pros/cons)
  - [ ] Understand JS event listeners & why manual DOM updates get messy at scale
- **Build Tasks**
  - [ ] Create `frontend/index.html` with title, form input, submit button, and habit list container
  - [ ] Create `frontend/style.css` with clean card layout and `.completed` visual style
  - [ ] Create `frontend/app.js` using an in-memory array:
    - [ ] Add new habit (block empty input)
    - [ ] Toggle Done / Undo + update streak count
    - [ ] Delete habit
- **Mentor Check:** [ ] Code reviewed + 0 errors in Browser DevTools (`F12`)

---

## Stage 2: FastAPI + MongoDB + `.env`
- **Concept Check**
  - [ ] Understand HTTP methods (`GET`, `POST`, `PUT`/`PATCH`, `DELETE`) & status codes (`200`, `201`, `404`, `422`)
  - [ ] Understand Pydantic validation & why it protects your API
  - [ ] Understand MongoDB (NoSQL) vs SQL databases (when to use vs avoid)
- **Build Tasks**
  - [ ] Set up `backend/venv`, `requirements.txt`, and `.env`
  - [ ] Connect FastAPI to MongoDB (local or Atlas)
  - [ ] Build `/health` endpoint (`GET`)
  - [ ] Build Habit CRUD endpoints (`GET /habits`, `POST /habits`, `PUT /habits/{id}`, `DELETE /habits/{id}`)
- **Mentor Check:** [ ] All endpoints tested in `/docs` + data persists after restart

---

## Stage 3: Connect Frontend to Backend (`fetch` + CORS)
- **Concept Check**
  - [ ] Understand `async` / `await` and `fetch()` JSON handling
  - [ ] Understand what CORS is, why browsers enforce it, and safe origin settings
- **Build Tasks**
  - [ ] Enable `CORSMiddleware` in FastAPI for your frontend origin
  - [ ] Update `app.js` to load habits from `GET /habits` on page load
  - [ ] Wire Add, Toggle, and Delete buttons to `POST`, `PUT`, and `DELETE` API calls
  - [ ] Handle loading/error states cleanly in UI
- **Mentor Check:** [ ] Changes persist across full browser refresh

---

## Stage 4: React + MERN Stack Comparison
- **Concept Check**
  - [ ] Understand React components, props, `useState`, and `useEffect`
  - [ ] Explain why React solves Stage 1/3 DOM pain—and when React is *not* needed
  - [ ] Compare **Express/Node.js (MERN)** vs **FastAPI (Python)** (pros, cons, use cases)
- **Build Tasks**
  - [ ] Initialize React app with Vite inside `frontend-react/` (or replace `frontend/`)
  - [ ] Split UI into clean components (`HabitForm`, `HabitList`, `HabitItem`)
  - [ ] Connect React components to FastAPI endpoints
  - [ ] *(Optional mini-lab)* Build 1 sample `/health` or `/habits` route in Node + Express to compare with FastAPI
- **Mentor Check:** [ ] React component structure reviewed + zero console warnings

---

## Stage 5: Authentication (JWT) & Automated Testing
- **Concept Check**
  - [ ] Understand password hashing vs encryption
  - [ ] Understand how JWT works (Bearer token, expiry, stateless auth) and its cons
  - [ ] Understand why automated `pytest` tests beat manual testing
- **Build Tasks**
  - [ ] Add `/auth/register` and `/auth/login` endpoints
  - [ ] Protect habit routes so users only read/edit their own habits
  - [ ] Add login/register screen in React & send `Authorization: Bearer <token>`
  - [ ] Write `pytest` tests for auth and habit CRUD
- **Mentor Check:** [ ] `pytest` passes + unauthorized requests return `401`

---

## Stage 6: Docker & Docker Compose
- **Concept Check**
  - [ ] Understand Containers vs VMs (pros/cons)
  - [ ] Understand `Dockerfile` layers, `.dockerignore`, and multi-stage builds
  - [ ] Understand Docker Compose networking & persistent volumes
- **Build Tasks**
  - [ ] Write `backend/Dockerfile` + `.dockerignore`
  - [ ] Write `frontend/Dockerfile` (multi-stage Vite build + Nginx)
  - [ ] Write `docker-compose.yml` connecting Frontend + FastAPI + MongoDB
- **Mentor Check:** [ ] `docker compose up --build` works from clean state

---

## Stage 7: Kubernetes (Local Cluster)
- **Concept Check**
  - [ ] Understand Pods, Deployments, Services, ConfigMaps, and Secrets
  - [ ] Understand liveness/readiness probes & when Kubernetes is overkill vs essential
- **Build Tasks**
  - [ ] Enable local Kubernetes (`minikube`, `kind`, or Docker Desktop K8s)
  - [ ] Create `k8s/` YAML manifests (Deployment, Service, ConfigMap, Secret)
  - [ ] Add `/health` readiness & liveness probes
  - [ ] Scale FastAPI deployment to 2+ replicas and verify routing
- **Mentor Check:** [ ] `kubectl get pods,svc` healthy + scaling verified

---

## Stage 8: CI/CD & Cloud Deployment
- **Concept Check**
  - [ ] Understand CI vs CD pipelines
  - [ ] Compare serverless containers (Cloud Run / Render) vs managed Kubernetes (GKE / EKS)
- **Build Tasks**
  - [ ] Create `.github/workflows/ci.yml` to run `pytest` and build Docker images on push
  - [ ] Push images to a container registry
  - [ ] Deploy full stack to Cloud and verify HTTPS live URL
- **Mentor Check:** [ ] Green CI badge + working public URL

---

## Tool Mastery Log (Pros, Cons & When to Use)

| Tool | Understood How It Works? | Knows Pros & Cons? | Knows When NOT to Use? |
| :--- | :---: | :---: | :---: |
| Git / GitHub | [ ] | [ ] | [ ] |
| HTML / CSS / Vanilla JS | [ ] | [ ] | [ ] |
| FastAPI | [ ] | [ ] | [ ] |
| MongoDB (vs SQL) | [ ] | [ ] | [ ] |
| React | [ ] | [ ] | [ ] |
| Node / Express (MERN) | [ ] | [ ] | [ ] |
| Docker & Compose | [ ] | [ ] | [ ] |
| Kubernetes | [ ] | [ ] | [ ] |
| GitHub Actions & Cloud | [ ] | [ ] | [ ] |
