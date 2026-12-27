# RecallDesk — Never Solve It Twice, Never Reuse a Stale Fix

**ContextCon: Remember Everything** (Yugabyte / Meko, hosted on HackerEarth)
Theme 02 · Agentic support, with Theme 07 auditability and Theme 08 token
efficiency measured in the same run.

> If one agent fixed it yesterday, every agent knows it today.
> RecallDesk adds the missing half: **no agent serves yesterday's fix after
> the policy changed, and nothing becomes shared memory without a human.**

## The problem
Support agents re-diagnose the same root problems every shift. Worse, naive
memory reuse serves stale fixes after policies change. RecallDesk gives three
independent agents (morning / night / weekend shifts) one governed Meko
datapack and a strict loop:

1. **Triage searches before solving** — `context_search` across memory,
   knowledge base and past conversations.
2. **Auditor gates reuse** — a hit is reused only if its policy version is
   current and no shared memory contradicts it. Stale hits are blocked and
   traced, never served.
3. **Specialist solves misses** and proposes the fix as *private* memory.
4. **Human approves** — only then is the memory promoted
   (`memory_promote`) into shared knowledge every agent can recall.
5. **Every decision is traced** — `conversation_create` +
   `conversation_add_message` with reasoning and plan, so "why did the agent
   do that?" is answerable in under 2 minutes. Run reports are stored as
   versioned artifacts.

Reuse answers cite the memory, its match score, who learned it and who
approved it.

## Run it (no key needed — mock datapack)
Requires Node.js >= 20. Zero dependencies, nothing to install.

```bash
git clone https://github.com/zeyonghuang22-del/recalldesk-contextcon.git
cd recalldesk-contextcon
npm test          # 4 tests
npm run demo      # 10-second shift-rotation demo in the terminal
npm run benchmark # 40 tickets, 5 root problems, disclosed token estimate
npm start         # web UI at http://127.0.0.1:8787
```

Without `MEKO_API_KEY` the app runs against a local mock datapack with the
same interface (`src/store.js`), persisted to `data/store.json`.

## Run it against real Meko Cloud
1. In the Meko portal: **Settings > API Keys > Generate API key**
   (key starts with `mko_tkn_`, shown once — copy it then).
2. Set it in your shell environment only. Never commit it, never paste it
   into chat or code:

```bash
export MEKO_API_KEY='<your key>'
export MEKO_DATAPACK_ID='<optional; defaults to your first datapack>'
npm start
```

The UI header then shows `backend: meko`. The adapter (`src/meko.js`) speaks
MCP JSON-RPC to `https://mcp.mekodata.ai/mcp`
(`datapack_list`, `context_search`, `memory_add`, `memory_promote`,
`conversation_create`, `conversation_add_message`) and the Datapack REST API
for artifacts. Free-tier quotas are lifetime (1,000 searches of each type,
10,000 memory adds, 1,000 conversation turns) — the app makes one
`context_search` per ticket and syncs traces/artifacts once per event.

## Measured (mock, deterministic estimate — labeled, not provider-measured)
40 tickets, 5 root problems, paraphrased repeats, 3 agents alternating,
human approves each first fix:

| | Estimated tokens |
|---|---:|
| Baseline (re-diagnose every time) | 65,328 |
| Shared memory (RecallDesk) | 12,340 |
| **Saving** | **81.1%** |

35/40 tickets answered from shared memory; the 5 first occurrences are the
only full-price solves. Reproduce with `npm run benchmark`. Numbers will be
re-measured against Meko Cloud before submission and the method disclosed.

## Architecture
```
Customer ticket
  -> Triage agent      context_search (Meko MCP) / mock cosine search
  -> Auditor agent     policy-version + contradiction gate
  -> reuse with citation        OR        Specialist solves -> private proposal
  -> Human approves -> memory_add + memory_promote (private -> shared)
  -> Decision trace    conversation_add_message (reasoning + plan)
  -> Run report        artifact (REST) / local artifact store
```
- `src/agents.js` — agent loop, playbook, token estimator
- `src/store.js` — local mock datapack (same interface as Meko adapter)
- `src/meko.js` — Meko Cloud MCP + REST adapter, env-var key only
- `src/server.js` + `public/index.html` — zero-dependency web UI/API
- `docs/research.md` — official rules/themes/judging + Meko docs notes

## Demo script outline (under 5 minutes)
1. (0:00) Problem: three shifts, same VPN ticket, three re-diagnoses.
2. (0:30) Agent-A gets the ticket, memory miss, solves from scratch,
   proposes the fix. Show the pending-approval queue.
3. (1:15) Human approves → memory promoted to shared. Show datapack.
4. (1:45) Agent-B (fresh session) gets the reworded ticket → instant reuse
   with citation, ~93% fewer estimated tokens on that ticket.
5. (2:30) Policy change: bump version. Agent-C gets the same ticket →
   Auditor blocks the stale fix on camera; Specialist re-solves.
6. (3:30) Decision traces: answer "why did the agent do that?" from the
   trace log; export the artifact report.
7. (4:15) Benchmark table + architecture + how each Meko surface is used
   (context_search, memory, promote/learning, conversations/traces, artifacts).

## Submission checklist
- [x] Prototype runs locally (mock) with tests, demo, benchmark
- [x] Meko Cloud adapter implemented (MCP + REST), key via env var only
- [ ] **User step:** generate Meko API key (Settings > API Keys) and set
      `MEKO_API_KEY` in the shell where the app runs — do not send it in chat
- [ ] Verify end-to-end against the real datapack; re-measure benchmark;
      screenshot the datapack for the video
- [ ] Create public GitHub repo, push this folder (check `.gitignore`
      excludes `.env` and `data/store.json`)
- [ ] Record demo video (< 5 min) following the script above; upload link
- [ ] Fill HackerEarth submission: theme 02, repo link, video link,
      documentation (this README + metrics)
- [ ] Submit before **2027-01-17 23:59 PT**; keep final-demo availability
      in Jan 2027 (finalists demo live online, date TBD)

## License
MIT
