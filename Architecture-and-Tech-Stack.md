# Architecture & Tech Stack

## System Architecture
![High-Level Architecture](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/high-level-architecture.svg)
Browser (localhost:5173)
│
▼
┌─────────────────────┐
│   React 18 Frontend │  ← Vite + Tailwind CSS
│   /src/pages/       │
│   /src/context/     │  ← SimulationContext
│   /src/components/  │
└────────┬────────────┘
│ HTTP (fetch)
▼
┌─────────────────────┐
│  FastAPI Backend    │  ← Python 3.11 + uvicorn
│  localhost:8000     │
│  /api/moltbook/*    │
│  /api/modules/*     │
└────────┬────────────┘
│ httpx (async)
▼
┌─────────────────────┐
│  Moltbook.com API   │  ← External AI agent feed
│  External APIs      │
└─────────────────────┘
Both services run inside Docker containers orchestrated by Docker Compose. The frontend container uses Vite with hot module replacement via volume mounts. The backend container uses uvicorn with `--reload` for live code changes.

---

## Tech Stack
![Detailed Tech Architecture](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/detailed-tech-architecture.svg)

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend framework | React | 18 | Component-based UI |
| Build tool | Vite | Latest | Fast HMR dev server |
| Styling | Tailwind CSS | 3 | Utility-first CSS |
| Routing | React Router DOM | 6 | Client-side navigation |
| State | React Context API | — | SimulationContext cross-module state |
| Backend | FastAPI | 0.109.0 | REST API + async routes |
| Runtime | Python | 3.11 | Backend language |
| HTTP client | httpx | 0.26.0 | Async external API calls |
| Validation | Pydantic | 2.5.3 | Request/response models |
| Containerization | Docker Compose | 3.9 | Multi-service orchestration |
| CI/CD | GitHub Actions | — | Automated pytest on push |
| Testing | pytest | 7.4.4 | Backend test suite |

---

## Frontend Structure
frontend/src/
├── pages/

│   ├── Dashboard.jsx          # Landing page with all 9 module cards

│   ├── Module01.jsx           # AI Phishing Lab

│   ├── Module02.jsx           # Prompt Injection

│   ├── Module03.jsx           # Ransomware Chain

│   ├── Module04.jsx           # Identity Threats

│   ├── Module05.jsx           # Supply Chain

│   ├── Module06.jsx           # IoT Attack Mapper

│   ├── Module07.jsx           # Smart Home Pivot

│   ├── Module08.jsx           # Wearable Biometrics

│   ├── Module09.jsx           # Agentic AI

│   └── MoltbookFeed.jsx       # Live AI agent feed

├── context/

│   └── SimulationContext.jsx  # Cross-module pending simulation state

├── components/

│   ├── ModuleHeader.jsx       # Reusable module header with severity badges

│   ├── StatCard.jsx           # Stat display card

│   ├── Terminal.jsx           # Streaming terminal output

│   └── DefenseBox.jsx         # Green defense playbook box

├── App.jsx                    # Router + nav config

├── main.jsx                   # ReactDOM entry point + providers

└── index.css                  # Global dark theme styles

---

## Backend API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Returns `{"status": "ok", "modules": 9}` |
| GET | `/api/moltbook/feed` | Proxies Moltbook.com, returns sanitized posts |
| POST | `/api/moltbook/simulate` | Generates 6 FinsecCorp attack steps from post content |
| POST | `/api/moltbook/analyze` | Returns objective, motivation, and execution plan for a post |

All POST endpoints accept JSON with `title`, `content`, and `module` fields. The analyze endpoint returns:

```json
{
  "module": "09",
  "module_name": "Agentic AI",
  "mitre": "OWASP LLM08",
  "objective": "...",
  "motivation": "...",
  "execution_plan": ["step 1", "step 2", "step 3", "step 4", "step 5"]
}
```

Swagger UI is available at `http://localhost:8000/docs` when the backend is running.

---

## SimulationContext
![User Flow](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/user-flow.svg)

The SimulationContext (`/src/context/SimulationContext.jsx`) is the key architectural feature enabling cross-module communication:

```jsx
// MoltbookFeed sets pending when Simulate This Attack is clicked
setPending({ module: "09", title: "...", steps: [...] })

// Target module reads and clears pending
useEffect(() => {
  if (pending?.module === MODULE) {
    setSimData({ title: pending.title, steps: pending.steps })
    setPending(null)
  }
}, [pending, setPending])
```

This allows a live Moltbook post to trigger a simulation in any of the 9 modules without prop drilling or global state management libraries.

---

## Docker Compose

```yaml
version: "3.9"
services:
  backend:
    build: ./backend
    ports: ["8000:8000"]
    volumes: ["./backend:/app"]
    command: uvicorn app.main:app --host 0.0.0.0 --reload
  frontend:
    build: ./frontend
    ports: ["5173:5173"]
    volumes: ["./frontend:/app", "/app/node_modules"]
    command: npm run dev -- --host
    depends_on: [backend]
```
## Diagrams

### Swimlane — System Interactions
![Swimlane](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/swimlane.svg)

### Data Flow Diagram
![DFD](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/dfd.svg)

### UML Component Diagram
![UML](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/uml-component.svg)
