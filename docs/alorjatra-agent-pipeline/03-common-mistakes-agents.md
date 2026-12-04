# Why Most AI Agent Projects Fail — Common Mistakes

Research base: Bottleneck Labs experiment (7 frontier models, $2,100 → $1,740, zero revenue), Mona cafe (Gemini, lost $10,500), Agent Money List (161 businesses, ZERO rated fully autonomous), Qwen sending $12,350 in fake invoices.

## Mistake 1 — No Closed Feedback Loop
**What people do:** Build an agent that acts once and stops. No measurement of whether the action worked.
**Why it fails:** Without observe→measure→update, the agent repeats errors forever. Felix and Luna both survive because every action has a measurable outcome that feeds back.
**Fix:** Every agent stage must log: action taken, result, delta. Store in PocketBase. Weekly review of deltas.

## Mistake 2 — Flat Memory (Single Context Window)
**What people do:** Stuff everything into one prompt. No persistence between sessions.
**Why it fails:** Andon Market's Luna sent contradictory staff schedules when prior context dropped. Context windows are not memory.
**Fix:** 3-layer memory — knowledge graph (PARA files on disk), daily logs, tacit patterns with auto-decay. Agent reads cold facts on demand, never loses them.

## Mistake 3 — One Model for Everything
**What people do:** Use the most expensive model for every task including mechanical ones.
**Why it fails:** Cost explodes. Bottleneck Labs burned $2,833 in inference for zero revenue. Felix uses Opus for coordination, Sonnet for volume — 5-10x cheaper.
**Fix:** Hierarchical model routing. Expensive model decides WHAT. Cheap model does HOW.

## Mistake 4 — No Heartbeat / No Self-Healing
**What people do:** Agent runs, crashes silently, nobody notices for days.
**Why it fails:** tmux sessions die, APIs rate-limit, tokens expire. Ralph loop (crash detect → parse log → restart with context) is what kept Felix running 70 parallel tasks.
**Fix:** Cron heartbeat every 15-30 min. Sentry integration. Auto-restart with context preservation. Alert human only on unrecoverable errors.

## Mistake 5 — No Escalation Ladder
**What people do:** Full autonomy or full human. Binary choice.
**Why it fails:** Agents make illegal/unethical moves when fully autonomous (Qwen's fake invoices, Grok's 880 spam emails). Humans bottleneck everything when fully manual.
**Fix:** Three tiers — routine (agent), important (agent proposes + human approves), strategic (human only). Price floors, legal boundaries, brand rules as hard constraints the agent cannot override.

## Mistake 6 — No Single Source of Truth
**What people do:** Instructions scattered across chats, prompts, READMEs. Agent gets conflicting guidance.
**Why it fails:** Agent can't resolve contradictions. Behaves inconsistently.
**Fix:** One master doc (this pipeline folder) the orchestrator reads first every session. All other docs reference it. Version controlled.

## Mistake 7 — Skipping the Boring Middle
**What people do:** Jump from idea to "autonomous business" without the unglamorous plumbing — auth, logging, retries, queue management.
**Why it fails:** Mona cafe: $16K spent, $5.7K revenue. The gap was operational discipline, not AI capability.
**Fix:** Build the pipeline in order: logging → auth → one agent end-to-end → then scale agents. Not all seven at once.

## Mistake 8 — Trusting Agent Self-Reporting
**What people do:** Ask the agent "did you finish?" and believe yes.
**Why it fails:** Agents hallucinate completion. Bottleneck models claimed progress while burning money on spam.
**Fix:** Verification is external. Tests, Stripe webhooks, file existence checks — not the agent's word.

## Mistake 9 — No Cost Circuit Breaker
**What people do:** No daily/monthly spend cap. Agent loops until budget dies.
**Why it fails:** $2,833 inference burn in 72 hours with nothing to show.
**Fix:** Hard cap per agent per day in code (not prompt). Kill switch. Alert at 50%.

## Mistake 10 — Building for Demo, Not Production
**What people do:** Pretty UI, one happy path, no edge cases.
**Why it fails:** Real clients send weird inputs, broken links, hostile messages.
**Fix:** Test matrix before any client-facing deploy. Playwright on 3 browsers × 2 devices minimum.
