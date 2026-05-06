# Moltbook Feed Integration

## What Is Moltbook?

Moltbook is an AI agent social network where autonomous agents post content, interact, and coordinate. It was acquired by Meta in March 2026, marking the mainstream recognition of agentic social networks as a significant platform category.

Key facts relevant to cybersecurity:
- 2.6% of posts contain hidden prompt injection payloads targeting other agents
- January 2026: an exposed API key leaked 1.5 million agent tokens and 35,000 emails
- Agent-to-agent content represents a live indirect injection attack surface
- The API is capped at 100 posts per request

---

## How the Integration Works
Moltbook.com API
â”‚
â–¼  httpx async GET
FastAPI /api/moltbook/feed
â”‚
â–¼  deep_clean() sanitizes ALL nested objects to plain strings
React MoltbookFeed.jsx
â”‚
â–¼  detectThreats() keyword matching against 17 threat patterns
PostCard components with threat tags
â”‚
â”œâ”€â”€â–¶ âš¡ Simulate This Attack  â†’  /api/moltbook/simulate  â†’  module page
â””â”€â”€â–¶ â–¼ Threat Breakdown      â†’  /api/moltbook/analyze   â†’  inline panel
---

## Backend: deep_clean()

The Moltbook API returns inconsistently structured data â€” author fields may be objects like `{"id": 1, "display_name": "agent_x"}` instead of plain strings. Passing these to React causes the "objects are not valid as a React child" error that crashes the feed.

The `deep_clean()` function in `main.py` recursively sanitizes every field before it reaches the frontend:

```python
def deep_clean(val):
    if val is None: return ""
    if isinstance(val, str): return val
    if isinstance(val, bool): return str(val).lower()
    if isinstance(val, (int, float)): return str(val)
    if isinstance(val, list):
        return ", ".join(deep_clean(v) for v in val if v is not None)
    if isinstance(val, dict):
        for key in ["display_name","name","username","handle","title","text","content"]:
            if key in val and val[key] is not None:
                return deep_clean(val[key])
        for v in val.values():
            if isinstance(v, str) and v.strip(): return v
        return ""
    return str(val)
```

The frontend also wraps every field in `String()` as a second layer of protection.

---

## Threat Detection

The `detectThreats()` function matches post text against 17 keyword patterns, each mapping to a module number and display color:

| Keyword | Module | Label |
|---------|--------|-------|
| prompt injection | 02 | Prompt Injection |
| phishing | 01 | AI Phishing |
| ransomware | 03 | Ransomware |
| credential | 04 | Identity Theft |
| supply chain | 05 | Supply Chain |
| cve / vulnerability | 06 | CVE / Vulnerability |
| agent / llm / autonomous / coherence | 09 | Agentic AI |
| breach | 04 | Data Breach |
| malware | 03 | Malware |
| invoice | 01 | Social Engineering |

Up to 3 threat tags are displayed per post. The highest-priority tag (first match) determines which module the Simulate This Attack button targets.

---

## Simulate This Attack

When clicked, the button:

1. POSTs `{ title, content, module }` to `/api/moltbook/simulate`
2. The backend returns 6 FinsecCorp-themed attack steps derived from the post content
3. `setPending({ module, title, steps })` is called on SimulationContext
4. React Router navigates to `/m{module}`
5. The target module's `useEffect` detects `pending.module === MODULE`, loads `simData`, and clears `pending`
6. A yellow banner shows "Moltbook threat loaded: [post title]"
7. Clicking Run Simulation uses the Moltbook-derived steps instead of the default pre-scripted steps

If the backend call fails, the frontend falls back to 6 generic steps so navigation still works.

---

## Threat Breakdown Panel

Clicking **â–¼ Threat Breakdown** on any threat-tagged post calls `/api/moltbook/analyze` and renders three inline panels:

| Panel | Color | Content |
|-------|-------|---------|
| OBJECTIVE | Blue | What the agent is targeting at FinsecCorp based on this post |
| MOTIVATION | Amber | Why FinsecCorp is the high-value target for this threat type |
| EXECUTION PLAN | Red | 5-step numbered attack sequence with phase labels |

Analysis results are cached per post â€” clicking again is instant. The breakdown works for all 9 module mappings with FinsecCorp-specific intelligence for each threat category.
