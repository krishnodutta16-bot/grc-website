# Alorjatra Digital — Personalized Agent Pipeline

## Goal
Automate client acquisition → negotiation → creative → design → build → test → handover, plus social media management for GRC and PIX FILMS, at low cost and high speed with zero security leaks.

## Pipeline Stages (7 Agents)

### Stage 1 — Client Acquisition Agent (Hunter)
- **Job:** Find potential clients (Bangladesh market: KFC, Pran, RFL, Coca-Cola targets; B2B outreach via Facebook/LinkedIn).
- **Tools:** Exa/Tavily search, Facebook Graph API, LinkedIn scraping (respect ToS), email finder.
- **Output:** Lead list with company, contact, pain point, estimated budget.
- **Model:** Cheap (Sonnet/Grok 4.3). High volume, low reasoning.
- **Guard:** Never sends emails without human approval. Drafts only.

### Stage 2 — Negotiation Agent (Closer)
- **Job:** Draft outreach messages, respond to replies, negotiate scope + price + deadline.
- **Tools:** Email API (Hostinger), WhatsApp Business API.
- **Output:** Confirmed deal card — client name, deliverable, deadline date, agreed price (BDT).
- **Model:** Mid (Opus for complex negotiation, Sonnet for routine).
- **Guard:** Price floor set by Krishno. Any deal below floor → escalate. No contract signed without human.
- **Human checkpoint:** Krishno sees the deal card BEFORE any commitment. Agent proposes, human confirms.

### Stage 3 — Creative Director Agent
- **Job:** Take Krishno's creative input (voice notes, rough ideas, brand briefs) and expand into full creative direction — concept, mood, copy, shot list.
- **Tools:** Claude for copy, Grok Imagine/Kling for visual concepts.
- **Output:** Creative brief document (markdown) + reference images.
- **Model:** Expensive (Opus). Quality-critical stage.
- **Guard:** All output lands in a shared Drive folder Krishno reviews.

### Stage 4 — Design Agent
- **Job:** Build the actual design from the creative brief. Figma API for layouts, SVG assets, OG cards, brand kits.
- **Tools:** Figma API, Sharp/ImageMagick for raster, 4K export pipeline.
- **Output:** Design files + exported assets in organized folders.
- **Model:** Mid. Deterministic execution.
- **Guard:** Version control via Git. Every design change = commit.

### Stage 5 — Structural Build Agent (Five-Line Structure)
- **Job:** Implement the site/app following a fixed structural template (five core files: layout, content, style, logic, config).
- **Tools:** Claude Code, Node.js, Astro/React/Tailwind stack (Alorjatra standard).
- **Output:** Working build on staging branch.
- **Model:** Mid-expensive. Code quality matters.
- **Guard:** Must pass lint + typecheck before merge.

### Stage 6 — Cleanup + QA Agent
- **Job:** Remove dead code, unused imports, console.logs, orphaned files. Run full test suite. Check mobile/desktop/browser matrix.
- **Tools:** ESLint, Prettier, Vitest, Playwright.
- **Output:** Clean build + test report (pass/fail per page).
- **Model:** Cheap. Mechanical work.
- **Guard:** Zero failing tests = hard requirement. No exceptions.

### Stage 7 — Handover Agent
- **Job:** Package deliverable, write client-facing summary (what was built, how to use, credentials location), deploy to Hostinger production.
- **Tools:** Hostinger API/SSH, deployment scripts.
- **Output:** Live URL + handover doc sent to client.
- **Model:** Cheap. Final assembly.
- **Guard:** Production deploy only after Krishno's explicit GO.

## Social Media Management Track (parallel pipeline)
- **Target clients:** GRC, PIX FILMS.
- **Agents:** Content calendar agent, posting agent (FB/IG/LinkedIn via APIs), analytics agent (weekly report).
- **Model:** All cheap. Volume work.
- **Guard:** Posting schedule approved weekly by Krishno. Auto-post only within approved calendar.

## Cost Model
- Orchestrator: Opus (~$15/M tokens) — only routing decisions.
- Volume agents: Sonnet/Grok 4.3 (~$1.50/M in) — 80% of calls.
- Creative/code: Opus on-demand.
- Estimated monthly: $30–60 for Alorjatra-scale volume.

## Security Rules
1. API keys in env vars only. Never in code or chat.
2. All agent-to-agent communication via encrypted message queue (Redis or PocketBase).
3. Client data isolated per project folder. No cross-contamination.
4. Production credentials (Hostinger, Stripe) accessible only to Handover agent + human.
5. Every agent action logged with timestamp + actor. Audit trail in PocketBase.
6. Rate limits per agent. runaway loop = auto-kill after 3 consecutive errors.
