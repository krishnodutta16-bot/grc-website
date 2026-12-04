# ChatGPT Command Pack — Alorjatra Automation

How to use ChatGPT (or any LLM chat) as a working agent for Alorjatra. Paste doc 05 as context first, then use these commands.

## Setup Command (run once per new chat)
```
You are my Alorjatra Digital operations agent. Context: [paste doc 05]. 
Rules: (1) Never execute — only propose. (2) Every proposal includes cost estimate and risk level. 
(3) Flag anything below my price floor. (4) Reply in English for client work, Bengali for personal. 
(5) End every response with: ACTION / WAITING / DONE.
```

## Command 1 — Lead Research
```
Find 10 potential clients in Bangladesh for [service]. For each: company name, decision-maker, LinkedIn/FB profile, pain point, estimated budget range. Output as markdown table. Do not contact anyone.
```

## Command 2 — Outreach Draft
```
Draft a cold outreach email to [company] for [service]. Tone: professional, local-market aware, 120 words max. Include one specific hook about their recent activity. Provide subject line A/B variants.
```

## Command 3 — Deal Card
```
Client [name] agreed to [deliverable] for [amount BDT] by [date]. Generate: scope summary, milestone schedule, payment terms (50% advance), and a client-facing confirmation message in Bengali + English.
```

## Command 4 — Creative Brief
```
Expand my rough idea "[idea]" into a full creative brief: concept, mood keywords, copy draft, shot list for a 30s ad. Target brand: [brand]. Deliver as structured markdown.
```

## Command 5 — Code Review
```
Review this code [paste]. Check: dead imports, unused vars, security issues (hardcoded keys, SQL injection), mobile responsiveness gaps. List fixes as prioritized bullets. Do not rewrite — suggest only.
```

## Command 6 — Social Calendar
```
Build a 30-day content calendar for [GRC/PIX FILMS] Facebook page. 3 posts/week. Mix: educational, behind-scenes, client-result. Include captions in Bengali + English and optimal posting times for Dhaka audience.
```

## Command 7 — Weekly Report
```
Summarize this week's agent logs [paste JSON]. Metrics: leads found, deals proposed, deals closed, revenue, token spend, errors. Highlight anomalies. Recommend next week's focus.
```

## Command 8 — Deployment Checklist
```
Pre-deploy verification for [project]: lint pass, tests pass, mobile check, OG tags present, SSL active, analytics installed. Output GO / NO-GO with reasons.
```

## Automation Wiring (beyond chat)
- ChatGPT API (or Grok API) called from a Node.js worker on Hostinger.
- Worker polls PocketBase `agent_tasks` queue every 5 min.
- Each task = command + context. Worker executes, writes result back, notifies Krishno via email/WhatsApp.
- Human approval step: task status moves PENDING → APPROVED → EXECUTED. Chat never auto-executes production actions.
- Cost tracking: every API call logged to `agent_logs` with token count. Daily Redis counter enforces caps.

## What ChatGPT Cannot Do (limitations to respect)
- No direct access to Hostinger, Figma, or GitHub without API wiring.
- No persistent memory between chats unless you paste context or use file upload.
- Cannot browse live sites reliably — use Exa/Tavily via API instead.
- Voice/video generation not available in standard chat — route to HeyGen/Kling APIs.
- Will hallucinate completion — always verify with external checks (CI, Stripe, file existence).
