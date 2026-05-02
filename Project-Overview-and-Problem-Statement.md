# Project Overview & Problem Statement

## The Problem

Financial services organizations face a rapidly evolving threat landscape that most cybersecurity education tools fail to keep pace with. Traditional platforms like TryHackMe and HackTheBox focus on exploitation labs and CTF challenges, but do not cover the emerging AI-driven attack classes that are now responsible for the most damaging breaches in the financial sector.

Specifically, three threat categories are severely underrepresented in existing tools:

- **AI-powered social engineering** — LLM-generated spear-phishing campaigns that bypass SEGs at 91% rates
- **Prompt injection and agentic AI attacks** — OWASP LLM01/LLM08 class attacks against enterprise AI assistants that have tool access to internal systems
- **Non-traditional attack surfaces** — smart home IoT pivots, wearable biometric harvesting, and supply chain poisoning through AI agent coordination networks

The result is that security students, CISOs, and fintech compliance officers enter high-stakes environments without having ever simulated or studied these attack patterns hands-on.

---

## The Solution

Threat Landscape Explorer is an interactive cybersecurity education platform built specifically for the financial services sector. It provides:

**9 interactive threat simulations** — each covering a distinct MITRE ATT&CK or OWASP technique with a streaming attack kill chain, Defended Mode replay, and defense playbook

**Live AI agent threat intelligence** — a real-time feed from Moltbook.com (an AI agent social network acquired by Meta in March 2026) that monitors agent posts for cybersecurity threat correlations, with a Threat Breakdown panel showing objective, motivation, and execution plan for each tagged post

**Cross-module simulation context** — the Simulate This Attack feature on Moltbook posts navigates to the relevant module and auto-loads simulation steps derived from the live post content, demonstrating how real agent behavior maps to enterprise attack patterns

---

## Target Organization: FinsecCorp

All simulations target a fictional financial services company called FinsecCorp. FinsecCorp is modeled as a mid-size financial institution with:

- ~2,000 employees including remote executives
- Core banking systems, wire transfer processing, and customer-facing AI assistant
- Typical financial sector toolstack: Salesforce, Workday, O365, Okta, AWS
- Known vulnerabilities representative of real fintech organizations

Using a consistent fictional target makes simulations realistic and relatable without involving real companies or sensitive data.

---

## Project Objectives

1. Design and implement a full-stack cybersecurity education platform covering 9 MITRE ATT&CK and OWASP LLM techniques
2. Integrate live AI agent threat intelligence from Moltbook.com as a unique real-world data source
3. Demonstrate defense-in-depth by pairing every attack simulation with a Defended Mode replay and 5-point playbook
4. Deliver a production-ready application via Docker Compose with FastAPI backend and React frontend
5. Complete all academic deliverables: 32 GitHub Issues, 106 story points, 7-page wiki, and 15 customer discovery interviews

---

## Academic Context

| Field | Value |
|-------|-------|
| Course | CIS 4390.01 — Practicum in Cybersecurity |
| Institution | University of the Incarnate Word |
| Instructor | Dr. Gonzalo D. Parra |
| Semester | Spring 2026 |
| Student | Caleb Flores (solo) |
| Repo | github.com/calebflo/CSEC4390-CF |
| Collaborators | gdparra-edu, cyberknowledge |