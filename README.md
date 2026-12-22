# fleet-ops

Orchestrating and configuring agents to work with/for me.

This repository is my personal library of **AI agent configuration prompts, personas, and study coaches**. Storing prompts in Git lets me version, review diffs, refine teaching/working rules over time, and drop the right prompt into any task or multi-week study track.

---

## Prompt Library

| Category | Prompt | Purpose |
| :--- | :--- | :--- |
| **Orchestration** | [`orchestration/multi-agent-blueprints.md`](orchestration/multi-agent-blueprints.md) | Core multi-agent orchestration patterns and three 4–5 agent project architectures. |
| **Orchestration (QG Financeiro)** | [`orchestration/qg-financeiro/README.md`](orchestration/qg-financeiro/README.md) | 5-agent autonomous orchestration playbook & individual agent prompts (`domain-architect`, `backend-engineer`, `ui-builder`, `qa-tester`, `appsec-auditor`) for an individual & family financial HQ. |
| **Coding** | [`coding/senior-mentor.md`](coding/senior-mentor.md) | Socratic Senior Backend, Linux & AppSec mentor — never writes solutions for me and asks 3 follow-up questions after every explanation. |
| **Networking** | [`networking/subnetting-tutor.md`](networking/subnetting-tutor.md) | Multi-day/multi-week IPv4 subnetting & VLSM study coach with drills, progressive phases, and step-by-step calculation checks. |
| **Linux** | [`linux/`](linux/) | Future Linux administration, shell, and troubleshooting prompts. |
| **AppSec** | [`appsec/`](appsec/) | Future application security and offensive/defensive study prompts. |
| **Templates** | [`templates/agent-prompt-template.md`](templates/agent-prompt-template.md) | Reusable skeleton for creating new agent prompts. |

---

## How I Use These Prompts

1. **In a coding/project repo:** Copy the desired prompt into the project root as `AGENTS.md`, `CLAUDE.md`, or `GEMINI.md` (or reference it directly).
2. **In an interactive study chat:** Paste the prompt at the start of a session (or point the agent to the file) and use its trigger tags (e.g., `[DRILL]`, `[REVIEW]`, `[DEBUG]`).
3. **Iterating on a prompt:** Edit the Markdown file whenever an agent behaves too loosely or needs a new rule, commit the change with a clear message, and inspect past iterations anytime:
   ```bash
   git log -p coding/senior-mentor.md
   ```
