# Problem → Solution → Command Reference

Each problem from doc 03 mapped to a concrete fix with implementation command/config.

## P1: No Feedback Loop → Solution: Action-Result Logger
**Command:** Add PocketBase collection `agent_logs` with fields: agent_id, action, input_hash, result, delta, timestamp. Every agent writes one record per action via REST API.
```
curl -X POST https://pb.alorjatra.com/api/collections/agent_logs/records \
  -H "Authorization: $PB_TOKEN" -d '{"agent_id":"hunter","action":"lead_found",...}'
```
**Weekly:** Cron job aggregates deltas, posts summary to Krishno's email.

## P2: Flat Memory → Solution: PARA File Store
**Command:** Create folder structure on server: `/memory/{projects,areas,resources,archive}/`. Orchestrator reads relevant files into context at session start. Daily cron writes session summary to `areas/daily/`.
```
mkdir -p /opt/alorjatra/memory/{projects,areas,resources,archive}
echo "# Session $(date)" >> /opt/alorjatra/memory/areas/daily/$(date +%F).md
```

## P3: One Model → Solution: Model Router
**Command:** Config file `router.yaml`:
```yaml
orchestrator: grok-4.7
volume: grok-4.3
creative: claude-opus
code: claude-opus
mechanical: grok-4.3
```
Agents read this at boot. No hardcoded model names in prompts.

## P4: No Heartbeat → Solution: Cron + Sentry
**Command:**
```
*/15 * * * * /opt/alorjatra/scripts/heartbeat.sh
```
heartbeat.sh pings each agent's health endpoint, restarts dead tmux sessions, forwards Sentry events.

## P5: No Escalation → Solution: Guard Middleware
**Command:** Every agent action passes through `guard.js` before execution:
- Price < FLOOR → block + notify Krishno.
- Action in BLOCKED_LIST (legal, financial commit, client data delete) → block + notify.
- Else → execute + log.

## P6: No Single Source of Truth → Solution: Master Doc
**Command:** This folder IS the source. Orchestrator system prompt: "Read /docs/alorjatra-agent-pipeline/00-master.md first. All other instructions derive from it."

## P7: Skipping Plumbing → Solution: Build Order
Phase 1 (week 1): logging + auth + one agent end-to-end.
Phase 2 (week 2-3): add agents 2-4.
Phase 3 (week 4+): agents 5-7 + social track.
No phase starts until previous passes QA.

## P8: Trusting Self-Report → Solution: External Verifiers
**Command:** CI pipeline runs `npm test && npm run lint` on every build branch. Deploy blocked on red. Agent cannot mark task done — only the CI green check can.

## P9: No Cost Cap → Solution: Spend Tracker
**Command:** Middleware wraps every LLM call, increments daily counter in Redis. At $5/day/agent → soft alert. At $10/day → hard kill + page Krishno.
```
if [ $(redis-cli GET spend:hunter:$(date +%F)) -gt 1000 ]; then kill $PID; fi
```

## P10: Demo-Only Build → Solution: Test Matrix Gate
**Command:** Playwright config: 3 browsers (Chromium, Firefox, WebKit) × 2 viewports (mobile 390px, desktop 1440px). `npx playwright test` must pass 100% before any Hostinger production push.
```
CI=true npx playwright test --project=chromium --project=firefox --project=webkit
```
