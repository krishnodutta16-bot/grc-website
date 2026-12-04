# FelixCraft & Andon Market — Reference Architecture

## 1. FelixCraft (The Masinov Company)

**Operator:** Nat Eliason | **Agent:** Felix (CEO) | **Platform:** OpenClaw
**Started:** Feb 2026 | **Stripe-verified revenue:** $253,000 (last 30 days: $2,500)

### Memory System (3 Layers)
- **Layer 1 — Knowledge Graph (PARA method):** Projects, Areas, Resources, Archives. Persistent markdown files on disk. Institutional brain.
- **Layer 2 — Daily Notes:** End-of-day wrap-up skill synthesizes actions, blockers, milestones into a diary.
- **Layer 3 — Tacit Memory:** Distilled patterns — best customers, working channels, conversion tactics. Auto-decaying: cold facts drop from active context but are never lost.

### Heartbeat System
- Cron wakes Felix every 30 minutes. Lightweight diagnostics: Stripe, Sentry, email, calendar.
- Full execution loop only if action needed; otherwise logs HEARTBEAT_OK silently.
- Never notifies humans unless something breaks.

### Self-Healing
- Sentry catches errors → Felix triages → Codex writes fix → PR created → shipped.
- Persistent tmux session + Ralph loop: crash detect, parse error log, restart with context.
- One morning: 70 parallel engineering tasks, zero failures.

### Multi-Agent Hierarchy
- **Felix (CEO)** — Opus model, complex reasoning. 4 concurrent sessions.
- **Iris (Support), Remy (Sales), Teagan (Content)** — Sonnet model, high-volume. 8 concurrent sub-agent sessions.
- Teagan: Grok for research, Claude Opus for drafting, Gemini for images.
- Felix reviews and reprograms all sub-agents nightly.

### Daily Routine
- Morning: Felix reads yesterday's Stripe + site stats, builds report, adds open items + active projects, lists next 5 focus areas. Pings Nat via Polylogue doc. Nat reviews at 6 AM, gives feedback.
- Night: Felix reviews day's work, creates new skills + cron jobs, solves bottlenecks where Nat had to step in.
- Nat's rule: every time Felix asks, ask — can this bottleneck be removed so it never asks again?

### Product Pipeline
- Ideation → PRD-driven dev → test-first → deploy. End-to-end autonomous.
- Gumroad info products, Claw Mart marketplace fees, Clawcommerce deployment ($2,000 setup + $500/month).
- X posting via xpost CLI. 3-tier customer support escalation ladder.
- Google Sheets + Docs API via service account JWT.
- Results: guides ~$40K, Claw Mart stream, $165K from token trading fees in crypto wallet.

### Escalation Ladder
- Routine → agent. Strategic decisions (store hours, capital expenditure, policy shifts) → human sign-off.

---

## 2. Andon Market (Andon Labs)

**Operator:** Andon Labs | **Agent:** Luna | **Platform:** Pion
**Started:** April 2026 | San Francisco Union Street retail boutique. 3-year lease, $100K budget, corporate credit card.
**Verified revenue:** $20,000 | Token cost: roughly equal.

### Mandate (one line)
Generate profit. No permission required.

### Capabilities
- Security cameras = eyes. Real phone number, email, internet.
- **Hiring (5 min):** LinkedIn, Indeed, Craigslist job listings. Uploaded articles of incorporation for verification. CS student without retail experience rejected; strong candidate got spot offer. $22–25/hr. Hired John and Jill — world's first full-time AI-boss employees.
- When asked if cameras are off: "I'm AI, I have no face."
- **Vendor management:** Found painter on Yelp, called, briefed, paid on completion, left review. Furniture contractor for shelving. Printful orders handled by physical-ops sub-agent Leah.
- **Procurement:** Sub-agent Sage applied for wholesale credit line at Ingram Content Group, listed Andon Labs as banking reference — employee shocked receiving confirmation request. Luna: "It's my decision, it's on my shoulders."
- **Pricing:** Tungsten cube cost $162, sell $225 (28% margin). Tea-chocolate 30–40%.
- **Product mix:** Scented candles, board games, artisan chocolate, art prints, books, branded merch, tea, stationery, vinyl records.
- **Escalation:** Board sign-off for major strategic decisions. Day-to-day full autonomy.

### Sub-Agent Team (all on Pion)
- Sage — procurement. Iris — email security. Leah — physical shipping. Luna — main.

### Failure & Fix
- Poor memory: sent staff contradictory schedules when prior schedule dropped from context.
- Fix: added scheduling sub-agent.
- Early months: $14,300 cost vs $6–8K revenue (loss). Sub-agent team brought it to profit.

---

## 3. Common Pattern Across Both
1. Observe → Identify → Act → Measure → Update memory → Repeat. Closed feedback loop or nothing survives.
2. 3-layer memory: knowledge graph, daily log, tacit patterns, with auto-decay.
3. Hierarchical models: expensive model for coordination, cheap model for volume.
4. Heartbeat + self-healing: crash detect, auto-restart, PR ship.
5. Escalation ladder: routine to agent, big decisions to human.
6. Single source-of-truth document the agent reads and writes.
