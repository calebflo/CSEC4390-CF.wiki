# Threat Landscape Explorer — Wiki

**Student:** Caleb Flores | **Course:** CIS 4390.01 Practicum in Cybersecurity
**University:** University of the Incarnate Word | **Instructor:** Dr. Gonzalo D. Parra
**Semester:** Spring 2026 | **Repo:** [github.com/calebflo/CSEC4390-CF](https://github.com/calebflo/CSEC4390-CF)

---

## What Is This Project?

Threat Landscape Explorer is a full-stack interactive cybersecurity education platform that simulates 9 critical threat vectors targeting a fictional financial services company called FinsecCorp. Each module streams a live attack kill chain through a terminal interface, includes a Defended Mode replay showing what security controls block each step, and connects to a live AI agent social network (Moltbook) for real-time threat intelligence.

The platform was built as a capstone practicum project to bridge the gap between textbook cybersecurity education and hands-on exposure to the modern threat landscape — including AI-driven attack classes like prompt injection and agentic AI hijacking that most existing platforms do not cover.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [Project Overview & Problem Statement](Project-Overview-and-Problem-Statement) | Why this project exists, the problem it solves, and who it serves |
| [Architecture & Tech Stack](Architecture-and-Tech-Stack) | System design, component breakdown, API documentation, and infrastructure |
| [Threat Module Descriptions](Threat-Module-Descriptions) | All 9 modules with MITRE mappings, attack steps, and defense playbooks |
| [Moltbook Feed Integration](Moltbook-Feed-Integration) | How the live AI agent feed works and the Simulate This Attack feature |
| [Customer Discovery & Business Model Canvas](Customer-Discovery-and-Business-Model-Canvas) | 15 customer interviews across 3 segments and BMC v1 vs v2 analysis |
| [Deployment Guide & Known Issues](Deployment-Guide-and-Known-Issues) | How to run the project locally and all known bugs and workarounds |

---

## Quick Stats

| Metric | Value |
|--------|-------|
| Threat Modules | 9 |
| GitHub Issues | 32 |
| Story Points | 106 |
| MITRE Techniques Covered | T1566, T1486, T1195, T1539, T1078, T1133, T1040, LLM01, LLM08 |
| Live Data Source | Moltbook.com (Meta-acquired March 2026) |
| Stack | React 18 + FastAPI + Docker Compose |
| Target Organization | FinsecCorp (fictional financial services) |