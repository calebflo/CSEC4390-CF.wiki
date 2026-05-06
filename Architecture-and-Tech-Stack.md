# Architecture & Tech Stack

## System Architecture
![High-Level Architecture](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/high-level-architecture.svg)
Browser (localhost:5173)
â”‚
â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   React 18 Frontend â”‚  â† Vite + Tailwind CSS
â”‚   /src/pages/       â”‚
â”‚   /src/context/     â”‚  â† SimulationContext
â”‚   /src/components/  â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
â”‚ HTTP (fetch)
â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  FastAPI Backend    â”‚  â† Python 3.11 + uvicorn
â”‚  localhost:8000     â”‚
â”‚  /api/moltbook/*    â”‚
â”‚  /api/modules/*     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
â”‚ httpx (async)
â–¼
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Moltbook.com API   â”‚  â† External AI agent feed
â”‚  External APIs      â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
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
| State | React Context API | â€” | SimulationContext cross-module state |
| Backend | FastAPI | 0.109.0 | REST API + async routes |
| Runtime | Python | 3.11 | Backend language |
| HTTP client | httpx | 0.26.0 | Async external API calls |
| Validation | Pydantic | 2.5.3 | Request/response models |
| Containerization | Docker Compose | 3.9 | Multi-service orchestration |
| CI/CD | GitHub Actions | â€” | Automated pytest on push |
| Testing | pytest | 7.4.4 | Backend test suite |

---

## Frontend Structure
frontend/src/
â”œâ”€â”€ pages/

â”‚   â”œâ”€â”€ Dashboard.jsx          # Landing page with all 9 module cards

â”‚   â”œâ”€â”€ Module01.jsx           # AI Phishing Lab

â”‚   â”œâ”€â”€ Module02.jsx           # Prompt Injection

â”‚   â”œâ”€â”€ Module03.jsx           # Ransomware Chain

â”‚   â”œâ”€â”€ Module04.jsx           # Identity Threats

â”‚   â”œâ”€â”€ Module05.jsx           # Supply Chain

â”‚   â”œâ”€â”€ Module06.jsx           # IoT Attack Mapper

â”‚   â”œâ”€â”€ Module07.jsx           # Smart Home Pivot

â”‚   â”œâ”€â”€ Module08.jsx           # Wearable Biometrics

â”‚   â”œâ”€â”€ Module09.jsx           # Agentic AI

â”‚   â””â”€â”€ MoltbookFeed.jsx       # Live AI agent feed

â”œâ”€â”€ context/

â”‚   â””â”€â”€ SimulationContext.jsx  # Cross-module pending simulation state

â”œâ”€â”€ components/

â”‚   â”œâ”€â”€ ModuleHeader.jsx       # Reusable module header with severity badges

â”‚   â”œâ”€â”€ StatCard.jsx           # Stat display card

â”‚   â”œâ”€â”€ Terminal.jsx           # Streaming terminal output

â”‚   â””â”€â”€ DefenseBox.jsx         # Green defense playbook box

â”œâ”€â”€ App.jsx                    # Router + nav config

â”œâ”€â”€ main.jsx                   # ReactDOM entry point + providers

â””â”€â”€ index.css                  # Global dark theme styles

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

### Swimlane â€” System Interactions
![Swimlane](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/swimlane.svg)

### Data Flow Diagram
![DFD](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/dfd.svg)

### UML Component Diagram
![UML](https://raw.githubusercontent.com/calebflo/CSEC4390-CF/main/docs/diagrams/uml-component.svg)

