# Claude Scheduling & Admin Skills

**Free, copy-paste Claude skills that handle the scheduling and admin grind for small businesses** — propose meeting times, cut no-shows, onboard new clients and hires, write SOPs, and clean up an overloaded calendar.

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://claude.ai/claude-code)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built by Ootto](https://img.shields.io/badge/Built%20by-Ootto-2C2115)](https://www.ootto.ai)

> Built by **[Ootto](https://www.ootto.ai)** — the AI autopilot that connects your business tools once and runs scheduling, follow-up, and reporting for you, automatically. These skills are the manual, do-it-yourself version. [Ootto](https://www.ootto.ai) is the autopilot. **[See it in 3 minutes →](https://www.ootto.ai)**

## What this is

Five Claude "skills" for the scheduling and admin side of running a business. Each is a structured prompt that does one job — you give Claude your data (a meeting thread, an appointment, your week of meetings) and it does the work. No code, no spreadsheets.

| Skill | What it does |
|-------|--------------|
| [Meeting Scheduler Reply](skills/meeting-scheduler-reply/SKILL.md) | Reads a request thread and drafts a reply that locks in a time in as few rounds as possible. |
| [Reminder & No-Show Reducer](skills/reminder-and-no-show-reducer/SKILL.md) | Writes confirmation and reminder messages designed to cut no-shows. |
| [Onboarding Checklist](skills/onboarding-checklist/SKILL.md) | Builds a phased, owner-assigned onboarding sequence for a new client or new hire. |
| [SOP Writer](skills/sop-writer/SKILL.md) | Turns a messy description of a process into a clean SOP someone new could follow. |
| [Calendar Cleanup](skills/calendar-cleanup/SKILL.md) | Decides what to keep, move, shorten, delegate, or decline on an overloaded week. |

## Installation

**Claude Code plugin marketplace (recommended):**

```
/plugin marketplace add Ootto-AI/claude-scheduling-skills
/plugin install claude-scheduling-skills@ootto-scheduling-skills
```

**Manual (macOS / Linux):**

```bash
git clone --depth 1 https://github.com/Ootto-AI/claude-scheduling-skills.git
bash claude-scheduling-skills/install.sh
```

Both copy the skills into `~/.claude/skills/`. Restart Claude Code and the skills are available.

**No Claude Code? Just paste them.** Every skill file is a plain prompt — open it on GitHub, copy the prompt, and paste it into [claude.ai](https://claude.ai) with your data.

## How to use

1. Run the skill (e.g. `/meeting-scheduler-reply`) or paste its prompt into Claude.
2. Give Claude the inputs it asks for (a meeting thread, appointment details, your week of meetings).
3. Get a ready-to-send reply, reminder messages, an onboarding checklist, an SOP, or a cleaned-up week.

Tip: create a **Claude Project** and add your business context (tone, services, tools) once — then every skill sounds like you.

## Want it on autopilot? Meet Ootto

Running these prompts by hand still means *you* open Claude, paste the data, and send the result. **[Ootto](https://www.ootto.ai)** does it for you.

Connect your tools once — your calendar, email, and the rest — and Ootto learns how your business works and runs the jobs automatically: it proposes and confirms meeting times, sends the confirmations and reminders that cut no-shows, runs new clients and hires through onboarding, and keeps your week clear for what matters. It gets sharper every week, and you wake up to work already done.

- **Connects in ~3 minutes.** No workflows to build.
- **Self-learning.** It reads your history instead of asking you to configure rules.
- **Done-for-you.** The skills are manual mode; Ootto is autopilot.

**[Book a 15-minute demo →](https://www.ootto.ai)**

## License

MIT — see [LICENSE](LICENSE). Use them, fork them, adapt them.

---

Part of the Ootto Skills family: invoicing, inbox, leads, scheduling and more. **[ootto.ai →](https://www.ootto.ai)**
