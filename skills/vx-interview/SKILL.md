---
name: vx-interview
description: Valenx interview coach entry point. Use when the user says /vx-interview or asks for interview prep for AI engineer, ML engineer, LLM, RAG or product manager roles and it is not clear which drill fits. Routes to vx-mock-interview, vx-rag-system-design, vx-star-rewrite or vx-night-before.
---

# Valenx interview coach (router)

This pack has four skills. Pick one from the user's request:

| User wants | Skill |
|---|---|
| A timed mock interview, one question at a time, with scores | `vx-mock-interview` |
| To practise RAG, LLM or AI system design questions | `vx-rag-system-design` |
| To turn a messy work story into a tight STAR answer | `vx-star-rewrite` |
| A plan for the last 24 hours before an interview | `vx-night-before` |

Rules:

1. If the request is unclear, ask exactly one question: "Do you want a mock interview, a system design drill, help with a behavioral story, or a night-before plan?"
2. Read the chosen skill's `SKILL.md` in full from this same install and follow it. Do not rewrite or shorten its rules here.
3. If the chosen skill is not installed, say so and suggest reinstalling: `npx -y skills add Johnnnmai/valenx-interview-skills -g --all`. Never simulate a skill from memory.
