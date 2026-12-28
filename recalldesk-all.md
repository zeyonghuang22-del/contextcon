# RecallDesk — single-file bundle

All source files concatenated for easy upload. Original structure: src/, test/, docs/, public/, data/.


## src/store.js

```
// Local mock of a Meko datapack: shared memories, private proposals,
// conversations (decision traces) and artifacts. Same shape the Meko
// adapter exposes, so the agent logic does not care which backend runs.
import { readFileSync, writeFileSync, existsSync, mkdirSync } from 'node:fs';
import { dirname } from 'node:path';
import { randomUUID } from 'node:crypto';

const STOP = new Set('the a an and or to of in on for is are it i my we you our this that with when after before not no do does can cant cannot'.split(' '));
export const tokenize = (s) => (String(s).toLowerCase().match(/[a-z0-9]+/g) || []).filter(w => !STOP.has(w) && w.length > 1);

export function similarity(a, b) {
  const A = new Map(), B = new Map();
  for (const w of tokenize(a)) A.set(w, (A.get(w) || 0) + 1);
  for (const w of tokenize(b)) B.set(w, (B.get(w) || 0) + 1);
  let dot = 0, na = 0, nb = 0;
  for (const v of A.values()) na += v * v;
  for (const v of B.values()) nb += v * v;
  for (const [w, v] of A) dot += v * (B.get(w) || 0);
  return na && nb ? dot / Math.sqrt(na * nb) : 0;
}

export class LocalDatapack {
  constructor(path) {
    this.path = path;
    this.mode = 'mock';
    if (path && existsSync(path)) this.db = JSON.parse(readFileSync(path, 'utf8'));
    else this.db = { memories: [], proposals: [], traces: [], artifacts: [], policyVersion: 3 };
  }
  save() {
    if (!this.path) return;
    mkdirSync(dirname(this.path), { recursive: true });
    writeFileSync(this.path, JSON.stringify(this.db, null, 2));
  }
  async contextSearch(query, limit = 5) {
    return this.db.memories
      .map(m => ({ ...m, score: +similarity(query, `${m.title} ${m.symptoms} ${m.fix}`).toFixed(4) }))
      .filter(m => m.score > 0.08)
      .sort((a, b) => b.score - a.score)
      .slice(0, limit);
  }
  async addMemory(memory) {
    const m = { id: randomUUID(), createdAt: new Date().toISOString(), status: 'shared', ...memory };
    this.db.memories.push(m); this.save(); return m;
  }
  async propose(memory) {
    const p = { id: randomUUID(), createdAt: new Date().toISOString(), status: 'pending-human-approval', ...memory };
    this.db.proposals.push(p); this.save(); return p;
  }
  async approveProposal(id, approver) {
    const p = this.db.proposals.find(x => x.id === id);
    if (!p) throw new Error('proposal not found');
    p.status = 'approved'; p.approvedBy = approver;
    const { status, ...rest } = p;
    const m = await this.addMemory({ ...rest, approvedBy: approver });
    this.save(); return m;
  }
  async rejectProposal(id, approver, reason) {
    const p = this.db.proposals.find(x => x.id === id);
    if (!p) throw new Error('proposal not found');
    p.status = 'rejected'; p.approvedBy = approver; p.rejectReason = reason; this.save(); return p;
  }
  async addTrace(trace) {
    const t = { id: randomUUID(), at: new Date().toISOString(), ...trace };
    this.db.traces.push(t); this.save(); return t;
  }
  async putArtifact(name, content) {
    const a = { id: randomUUID(), name, content, at: new Date().toISOString() };
    this.db.artifacts.push(a); this.save(); return a;
  }
  state() { return { mode: this.mode, policyVersion: this.db.policyVersion, memories: this.db.memories, proposals: this.db.proposals, traces: this.db.traces.slice(-50), artifacts: this.db.artifacts.map(({content, ...a}) => a) }; }
}

```


## src/meko.js

```
// Meko Cloud adapter. Key comes ONLY from MEKO_API_KEY env var.
// Uses the documented MCP endpoint (memory/context/conversation tools)
// plus the Datapack REST API for artifacts.
// Docs: https://docs.mekodata.ai/reference/mcp-server/
//       https://docs.mekodata.ai/reference/datapack-api/
import { LocalDatapack } from './store.js';

const MCP_URL = process.env.MEKO_MCP_URL || 'https://mcp.mekodata.ai/mcp';
const API_URL = process.env.MEKO_API_URL || 'https://api.mekodata.ai/api/v1';

function parseMcpBody(text) {
  // Streamable HTTP may answer JSON or SSE (data: lines).
  const lines = text.split('\n').filter(l => l.startsWith('data:')).map(l => l.slice(5).trim());
  const raw = lines.length ? lines[lines.length - 1] : text;
  return JSON.parse(raw);
}
function toolText(result) {
  const parts = result?.content || [];
  return parts.map(p => p.text || '').join('\n');
}
function tryJson(s) { try { return JSON.parse(s); } catch { return null; } }

export class MekoDatapack {
  constructor(apiKey, datapackId) {
    this.mode = 'meko';
    this.key = apiKey;
    this.datapackId = datapackId || process.env.MEKO_DATAPACK_ID || null;
    this.sessionId = null;
    this.rpcId = 0;
    this.local = new LocalDatapack(null); // proposals/traces mirror for UI + audit
    this.db = this.local.db;
  }
  headers(extra = {}) {
    return { 'Authorization': `Bearer ${this.key}`, 'User-Agent': 'recalldesk/0.1.0', 'Content-Type': 'application/json', 'Accept': 'application/json, text/event-stream', ...extra };
  }
  async rpc(method, params) {
    const res = await fetch(MCP_URL, {
      method: 'POST',
      headers: this.headers(this.sessionId ? { 'Mcp-Session-Id': this.sessionId } : {}),
      body: JSON.stringify({ jsonrpc: '2.0', id: ++this.rpcId, method, params }),
    });
    const sid = res.headers.get('mcp-session-id');
    if (sid) this.sessionId = sid;
    const text = await res.text();
    if (!res.ok) throw new Error(`Meko MCP ${method} HTTP ${res.status}: ${text.slice(0, 300)}`);
    const msg = parseMcpBody(text);
    if (msg.error) throw new Error(`Meko MCP ${method}: ${JSON.stringify(msg.error).slice(0, 300)}`);
    return msg.result;
  }
  async init() {
    await this.rpc('initialize', { protocolVersion: '2025-03-26', capabilities: {}, clientInfo: { name: 'recalldesk', version: '0.1.0' } });
    await fetch(MCP_URL, { method: 'POST', headers: this.headers(this.sessionId ? { 'Mcp-Session-Id': this.sessionId } : {}), body: JSON.stringify({ jsonrpc: '2.0', method: 'notifications/initialized' }) }).catch(() => {});
    if (!this.datapackId) {
      const packs = await this.callTool('datapack_list', { limit: 20 });
      const items = packs?.data?.items || packs?.items || (Array.isArray(packs?.data) ? packs.data : []);
      const first = items[0];
      this.datapackId = first?.datapack_id || first?.id || null;
      if (!this.datapackId) throw new Error('No Meko datapack found. Create one in the Meko portal or set MEKO_DATAPACK_ID.');
    }
    return this;
  }
  async callTool(name, args = {}) {
    const result = await this.rpc('tools/call', { name, arguments: { datapack_id: this.datapackId, ...args } });
    const text = toolText(result);
    if (result?.isError) throw new Error(`Meko tool ${name}: ${text.slice(0, 300)}`);
    return tryJson(text) ?? text;
  }
  async contextSearch(query, limit = 5) {
    const out = await this.callTool('context_search', { query, limit, agent_id: 'recalldesk-triage' });
    // Normalize whatever buckets Meko returns into memory-shaped hits.
    const hits = [];
    const walk = (v) => {
      if (!v || typeof v !== 'object') return;
      if (Array.isArray(v)) return v.forEach(walk);
      const text = v.text || v.content || v.memory || v.chunk;
      if (typeof text === 'string' && (v.score !== undefined || v.id || v.memory_id)) {
        const parsed = tryJson(text);
        hits.push(parsed && parsed.fix ? { ...parsed, id: v.id || v.memory_id || parsed.id, score: v.score ?? 0.5 }
                                     : { id: v.id || v.memory_id, title: text.slice(0, 80), fix: text, score: v.score ?? 0.5, policyVersion: this.db.policyVersion });
      }
      Object.values(v).forEach(walk);
    };
    walk(out);
    // Merge with local mirror so seeded/approved fixes are always visible.
    const local = await this.local.contextSearch(query, limit);
    const seen = new Set(hits.map(h => h.title));
    return [...hits, ...local.filter(h => !seen.has(h.title))].sort((a, b) => b.score - a.score).slice(0, limit);
  }
  async addMemory(memory) {
    const out = await this.callTool('memory_add', { text: JSON.stringify(memory), agent_id: memory.agent || 'recalldesk-specialist', metadata: { title: memory.title, policyVersion: memory.policyVersion } });
    const id = out?.id || out?.memory_id || out?.data?.id;
    // Promote private -> shared knowledge so every agent can recall it.
    if (id) await this.callTool('memory_promote', { memory_ids: [id], agent_id: memory.agent || 'recalldesk-specialist' }).catch(e => console.error('memory_promote:', e.message));
    return this.local.addMemory({ ...memory, mekoMemoryId: id || null });
  }
  propose(m) { return this.local.propose(m); }
  async approveProposal(id, approver) {
    const p = this.local.db.proposals.find(x => x.id === id);
    if (!p) throw new Error('proposal not found');
    p.status = 'approved'; p.approvedBy = approver;
    const { status, ...rest } = p;
    return this.addMemory({ ...rest, approvedBy: approver });
  }
  rejectProposal(id, a, r) { return this.local.rejectProposal(id, a, r); }
  async addTrace(trace) {
    const t = await this.local.addTrace(trace);
    // Decision trace = a saved conversation turn with reasoning + plan.
    try {
      const conv = await this.callTool('conversation_create', { session_id: `recalldesk-${trace.ticketId || t.id}`, title: `Ticket ${trace.ticketId || ''} ${trace.action}`, agent_id: trace.agent || 'recalldesk' });
      const conversation_id = conv?.id || conv?.conversation_id || conv?.data?.id;
      if (conversation_id) await this.callTool('conversation_add_message', {
        conversation_id, agent_id: trace.agent || 'recalldesk',
        input: trace.input || '', output: trace.output || '',
        reasoning: trace.reasoning || '', plan: trace.plan || [],
        metadata: { action: trace.action, memoryId: trace.memoryId || null, policyVersion: trace.policyVersion },
      });
    } catch (e) { console.error('Meko trace sync:', e.message); }
    return t;
  }
  async putArtifact(name, content) {
    const a = await this.local.putArtifact(name, content);
    try {
      const res = await fetch(`${API_URL}/datapacks/${this.datapackId}/artifacts`, {
        method: 'POST', headers: this.headers(),
        body: JSON.stringify({ filename: name, content: Buffer.from(content).toString('base64'), content_type: 'text/markdown' }),
      });
      if (!res.ok) console.error('Meko artifact_put HTTP', res.status, (await res.text()).slice(0, 200));
    } catch (e) { console.error('Meko artifact sync:', e.message); }
    return a;
  }
  state() { return { ...this.local.state(), mode: 'meko', datapackId: this.datapackId }; }
}

export async function createDatapack(localPath) {
  const key = process.env.MEKO_API_KEY;
  if (!key) return new LocalDatapack(localPath);
  const meko = new MekoDatapack(key);
  await meko.init();
  return meko;
}

```


## src/agents.js

```
// Three agents + a human gate, one shared datapack.
// Triage searches memory BEFORE solving. Specialist solves misses.
// Auditor blocks stale/contradicting reuse. Human approves new shared memory.
export const KB = [
  { key: 'vpn-hotel', match: ['vpn', 'hotel', 'wifi', 'disconnect'], title: 'VPN drops on hotel Wi-Fi', symptoms: 'vpn disconnects drops every few minutes hotel wifi captive portal', fix: 'Re-authenticate the captive portal, then set VPN to TCP 443 with keepalive 25s and disable IPv6 on the adapter.', steps: ['Open captive portal page and re-login', 'Switch VPN transport to TCP 443', 'Set keepalive 25s, disable IPv6', 'Reconnect and watch 5 minutes'] },
  { key: 'sso-loop', match: ['sso', 'login', 'loop', 'redirect'], title: 'SSO login redirect loop', symptoms: 'sso login redirect loop saml okta sign in bounces', fix: 'Clear IdP cookies, check clock skew under 2 minutes, and re-issue the SAML assertion with the correct ACS URL.', steps: ['Check device clock skew', 'Clear IdP cookies', 'Verify ACS URL in IdP app', 'Retry login'] },
  { key: 'invoice-tax', match: ['invoice', 'tax', 'vat', 'billing'], title: 'Invoice shows wrong VAT', symptoms: 'invoice vat tax wrong rate billing country', fix: 'Customer tax country was taken from billing address, not VAT ID country. Correct the VAT ID, regenerate the invoice, credit the old one.', steps: ['Verify VAT ID country', 'Update tax profile', 'Credit old invoice', 'Regenerate invoice'] },
  { key: 'sync-stuck', match: ['sync', 'stuck', 'upload', 'files'], title: 'File sync stuck at 99%', symptoms: 'sync stuck 99 percent upload files never finishes', fix: 'A zero-byte lock file blocks the queue. Delete .sync-lock, restart the agent, force a delta rescan.', steps: ['Stop sync agent', 'Delete .sync-lock', 'Restart agent', 'Force delta rescan'] },
  { key: 'api-429', match: ['429', 'rate', 'limit', 'api'], title: 'API 429 rate limit bursts', symptoms: 'api 429 rate limit too many requests burst', fix: 'Client retries without jitter. Add exponential backoff with full jitter and respect Retry-After; batch reads to 100/request.', steps: ['Read Retry-After header', 'Add backoff with jitter', 'Batch reads', 'Monitor 429 rate'] },
];
const estTokens = (s) => Math.ceil(String(s).length / 4);

export class RecallDesk {
  constructor(datapack) { this.pack = datapack; this.seq = 0; }
  get policyVersion() { return this.pack.db.policyVersion; }

  async handleTicket({ customer = 'customer', text, agent = 'Agent-A (morning)' }) {
    const ticketId = `T-${++this.seq}`;
    const plan = ['Triage: context_search shared datapack before solving', 'Auditor: check policy version + contradictions', 'Reuse cited fix OR Specialist solves and proposes memory', 'Human approves before anything becomes shared'];
    const hits = await this.pack.contextSearch(text, 5);
    const top = hits[0];
    const baselineTokens = 1600 + estTokens(text) * 4; // full manual + re-diagnosis, disclosed estimate

    if (top && top.score >= 0.30) {
      const stale = (top.policyVersion ?? this.policyVersion) < this.policyVersion;
      const contradicted = hits.slice(1).some(h => h.key === top.key && h.fix !== top.fix && h.score >= 0.30);
      if (!stale && !contradicted) {
        const tokens = 90 + estTokens(top.fix);
        const trace = await this.pack.addTrace({ ticketId, agent, action: 'reuse', memoryId: top.id, input: text, output: top.fix, reasoning: `Memory hit score ${top.score}; policy v${top.policyVersion} == current v${this.policyVersion}; no contradiction. Reuse with citation instead of re-diagnosing.`, plan, policyVersion: this.policyVersion, tokens, baselineTokens });
        return { ticketId, agent, outcome: 'reused-shared-memory', fix: top.fix, steps: top.steps || [], citation: { memoryId: top.id, title: top.title, score: top.score, learnedBy: top.agent, approvedBy: top.approvedBy }, tokens, baselineTokens, savedPct: +(100 * (1 - tokens / baselineTokens)).toFixed(1), traceId: trace.id };
      }
      const reason = stale ? `memory is policy v${top.policyVersion}, current policy is v${this.policyVersion}` : 'two shared memories contradict each other';
      await this.pack.addTrace({ ticketId, agent, action: 'blocked-stale-reuse', memoryId: top.id, input: text, output: '', reasoning: `Auditor blocked reuse: ${reason}. Escalate to Specialist; do not serve a stale fix.`, plan, policyVersion: this.policyVersion });
      return this.solve({ ticketId, customer, text, agent, plan, baselineTokens, blockedReason: reason });
    }
    return this.solve({ ticketId, customer, text, agent, plan, baselineTokens });
  }

  async solve({ ticketId, text, agent, plan, baselineTokens, blockedReason }) {
    const entry = KB.map(k => ({ k, hits: k.match.filter(w => text.toLowerCase().includes(w)).length })).sort((a, b) => b.hits - a.hits)[0];
    if (!entry || entry.hits === 0) {
      await this.pack.addTrace({ ticketId, agent, action: 'escalate-human', input: text, output: '', reasoning: 'No memory hit and no known playbook. Escalate; never invent a fix.', plan, policyVersion: this.policyVersion });
      return { ticketId, agent, outcome: 'escalated-to-human', fix: null, tokens: baselineTokens, baselineTokens, savedPct: 0 };
    }
    const { k } = entry;
    const proposal = await this.pack.propose({ key: k.key, title: k.title, symptoms: k.symptoms, fix: k.fix, steps: k.steps, agent, policyVersion: this.policyVersion, sourceTicket: ticketId });
    const tokens = baselineTokens;
    await this.pack.addTrace({ ticketId, agent, action: 'solved-from-scratch', input: text, output: k.fix, reasoning: `${blockedReason ? `Stale reuse blocked (${blockedReason}). ` : 'Memory miss. '}Specialist diagnosed in ${k.steps.length} steps and proposed the fix as private memory ${proposal.id}; it becomes shared only after human approval.`, plan, policyVersion: this.policyVersion, tokens, baselineTokens });
    return { ticketId, agent, outcome: 'solved-from-scratch', fix: k.fix, steps: k.steps, proposalId: proposal.id, blockedReason: blockedReason || null, tokens, baselineTokens, savedPct: 0 };
  }

  async approve(proposalId, approver = 'Human (support lead)') {
    const m = await this.pack.approveProposal(proposalId, approver);
    await this.pack.addTrace({ ticketId: m.sourceTicket, agent: approver, action: 'human-approved-shared-memory', memoryId: m.id, input: m.title, output: m.fix, reasoning: 'Human verified the fix; memory promoted private -> shared so every agent can recall it.', plan: ['Verify fix', 'Promote to shared knowledge'], policyVersion: this.policyVersion });
    return m;
  }
  async bumpPolicy() {
    this.pack.db.policyVersion += 1;
    if (this.pack.save) this.pack.save();
    if (this.pack.local?.save) this.pack.local.save();
    return this.policyVersion;
  }
}

```


## src/server.js

```
import { createServer } from 'node:http';
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { dirname, join } from 'node:path';
import { createDatapack } from './meko.js';
import { RecallDesk } from './agents.js';

const here = dirname(fileURLToPath(import.meta.url));
const pack = await createDatapack(join(here, '..', 'data', 'store.json'));
const desk = new RecallDesk(pack);
const html = readFileSync(join(here, '..', 'public', 'index.html'), 'utf8');
const json = (res, code, body) => { res.writeHead(code, { 'Content-Type': 'application/json' }); res.end(JSON.stringify(body)); };
const readBody = (req) => new Promise(r => { let s = ''; req.on('data', c => s += c); req.on('end', () => r(s ? JSON.parse(s) : {})); });

createServer(async (req, res) => {
  try {
    if (req.url === '/' ) { res.writeHead(200, { 'Content-Type': 'text/html' }); return res.end(html); }
    if (req.url === '/api/state') return json(res, 200, pack.state());
    if (req.url === '/api/ticket' && req.method === 'POST') return json(res, 200, await desk.handleTicket(await readBody(req)));
    if (req.url === '/api/approve' && req.method === 'POST') { const b = await readBody(req); return json(res, 200, await desk.approve(b.proposalId, b.approver)); }
    if (req.url === '/api/reject' && req.method === 'POST') { const b = await readBody(req); return json(res, 200, await pack.rejectProposal(b.proposalId, b.approver || 'Human', b.reason || '')); }
    if (req.url === '/api/policy/bump' && req.method === 'POST') return json(res, 200, { policyVersion: await desk.bumpPolicy() });
    if (req.url === '/api/report' && req.method === 'POST') {
      const s = pack.state();
      const report = `# RecallDesk run report\n\nMode: ${s.mode}\nPolicy: v${s.policyVersion}\nShared memories: ${s.memories.length}\nPending proposals: ${s.proposals.filter(p => p.status.startsWith('pending')).length}\nTraces: ${s.traces.length}\n\n## Decision traces\n${s.traces.map(t => `- ${t.at} ${t.ticketId || ''} ${t.agent} **${t.action}** — ${t.reasoning}`).join('\n')}\n`;
      const a = await pack.putArtifact('recalldesk-report.md', report);
      return json(res, 200, { artifact: a.name, report });
    }
    json(res, 404, { error: 'not found' });
  } catch (e) { json(res, 500, { error: e.message }); }
}).listen(process.env.PORT || 8787, () => console.log(`RecallDesk (${pack.mode} mode) http://127.0.0.1:${process.env.PORT || 8787}`));

```


## src/demo.js

```
import { LocalDatapack } from './store.js';
import { RecallDesk } from './agents.js';
const desk = new RecallDesk(new LocalDatapack(null));
const show = (label, r) => console.log(`\n${label}\n  outcome=${r.outcome} tokens=${r.tokens} baseline=${r.baselineTokens} saved=${r.savedPct}%${r.citation ? ` cited="${r.citation.title}" score=${r.citation.score} learnedBy=${r.citation.learnedBy}` : ''}\n  fix=${r.fix}`);
let r = await desk.handleTicket({ text: 'VPN drops every few minutes on hotel wifi', agent: 'Agent-A (morning)' });
show('[Customer 1] VPN drops every few minutes on hotel wifi — Agent-A, fresh datapack', r);
await desk.approve(r.proposalId);
console.log('\n[Human] verified the fix -> promoted private memory to shared knowledge');
r = await desk.handleTicket({ text: 'vpn keeps disconnecting on hotel wifi every few minutes', agent: 'Agent-B (night)' });
show('[Customer 2, hours later] same problem, reworded — Agent-B, fresh session', r);
await desk.bumpPolicy();
console.log('\n[Policy] support policy changed to v4 — yesterday\'s fix is now stale');
r = await desk.handleTicket({ text: 'vpn disconnects on hotel wifi again', agent: 'Agent-C (weekend)' });
show('[Customer 3] same ticket after policy change — Auditor must block stale reuse', r);

```


## src/benchmark.js

```
// Disclosed deterministic benchmark: 5 root problems x paraphrases x rounds,
// agents alternating, human approves each first fix. Token counts are
// estimates (chars/4 + fixed diagnosis cost), labeled as such everywhere.
import { LocalDatapack } from './store.js';
import { RecallDesk } from './agents.js';
const TICKETS = [
  'VPN drops every few minutes on hotel wifi', 'vpn keeps disconnecting on hotel wifi', 'hotel wifi makes my vpn disconnect constantly', 'vpn drops on hotel wifi again and again',
  'SSO login redirect loop with Okta', 'sso sign in bounces in a redirect loop', 'login loop after SSO redirect', 'okta sso redirect loop cannot sign in',
  'invoice shows wrong VAT rate', 'billing invoice tax country wrong vat', 'vat on invoice is incorrect', 'wrong tax rate on our invoice',
  'file sync stuck at 99 percent', 'sync upload stuck never finishes', 'files sync stuck at 99', 'upload sync is stuck',
  'api 429 rate limit errors', 'too many requests 429 from api', 'rate limit burst api 429', 'api keeps returning 429',
];
const AGENTS = ['Agent-A (morning)', 'Agent-B (night)', 'Agent-C (weekend)'];
const desk = new RecallDesk(new LocalDatapack(null));
let tokens = 0, baseline = 0, reused = 0, solved = 0;
for (let round = 0; round < 2; round++)
  for (let i = 0; i < TICKETS.length; i++) {
    const r = await desk.handleTicket({ text: TICKETS[i], agent: AGENTS[(i + round) % 3] });
    tokens += r.tokens; baseline += r.baselineTokens;
    if (r.outcome === 'reused-shared-memory') reused++;
    if (r.proposalId) { solved++; await desk.approve(r.proposalId); }
  }
console.log(JSON.stringify({ tickets: TICKETS.length * 2, rootProblems: 5, solvedFromScratch: solved, reusedFromMemory: reused, estimatedTokensWithMemory: tokens, estimatedTokensBaseline: baseline, estimatedSavingPct: +(100 * (1 - tokens / baseline)).toFixed(1), note: 'deterministic estimate, not provider-measured' }, null, 2));

```


## test/recalldesk.test.js

```
import test from 'node:test';
import assert from 'node:assert/strict';
import { LocalDatapack, similarity } from '../src/store.js';
import { RecallDesk } from '../src/agents.js';

test('first solve proposes, human approval shares, second agent reuses with citation', async () => {
  const desk = new RecallDesk(new LocalDatapack(null));
  const r1 = await desk.handleTicket({ text: 'VPN drops every few minutes on hotel wifi', agent: 'Agent-A' });
  assert.equal(r1.outcome, 'solved-from-scratch');
  assert.ok(r1.proposalId);
  // Not shared yet: a second agent must NOT reuse an unapproved fix.
  const rPre = await desk.handleTicket({ text: 'vpn keeps disconnecting on hotel wifi', agent: 'Agent-B' });
  assert.notEqual(rPre.outcome, 'reused-shared-memory');
  await desk.approve(r1.proposalId);
  const r2 = await desk.handleTicket({ text: 'vpn keeps disconnecting on hotel wifi every few minutes', agent: 'Agent-B' });
  assert.equal(r2.outcome, 'reused-shared-memory');
  assert.equal(r2.citation.learnedBy, 'Agent-A');
  assert.ok(r2.savedPct > 80);
});

test('auditor blocks stale reuse after policy bump', async () => {
  const desk = new RecallDesk(new LocalDatapack(null));
  const r1 = await desk.handleTicket({ text: 'SSO login redirect loop', agent: 'Agent-A' });
  await desk.approve(r1.proposalId);
  await desk.bumpPolicy();
  const r2 = await desk.handleTicket({ text: 'sso login redirect loop again', agent: 'Agent-B' });
  assert.equal(r2.outcome, 'solved-from-scratch');
  assert.match(r2.blockedReason, /policy/);
});

test('unknown ticket escalates instead of inventing a fix', async () => {
  const desk = new RecallDesk(new LocalDatapack(null));
  const r = await desk.handleTicket({ text: 'the office plant looks sad', agent: 'Agent-A' });
  assert.equal(r.outcome, 'escalated-to-human');
  assert.equal(r.fix, null);
});

test('similarity ranks paraphrase above unrelated text', () => {
  assert.ok(similarity('vpn drops hotel wifi', 'vpn disconnecting hotel wifi') > similarity('vpn drops hotel wifi', 'invoice vat tax wrong'));
});

```


## docs/research.md

```
# ContextCon research notes (checked 2026-12-25)

## Official hackathon page
Source: https://hackerearth.com/challenges/hackathon/contextcon-remember-everything

- Prize pool USD 10,000, five awards: Grand $4,000, Runner-up $2,500,
  Second runner-up $1,500, Best use of shared memory $1,000, People's choice $1,000.
- Every project must use Meko as its context layer; any model / MCP client allowed.
- Teams 1-4, 18+, worldwide, free, fully virtual.
- Submissions due 2027-01-17 23:59 PT: demo video under 5 minutes,
  public/open-source GitHub repo with setup instructions, optional documentation
  (architecture, Meko usage, token/relevance metrics).
- Judging 2027-01-18 to 2027-01-24 by Yugabyte experts; finalists demo live
  online (date TBD); winners Feb 2027.
- Judging weights: Use of Meko 30% (conversations, memory, learning, knowledge,
  artifacts, decision tracing, Postgres-in-context, shared collaboration),
  Impact & usefulness 25%, Technical execution 20%, Innovation 15%, Presentation 10%.

## Themes (pick one)
1. Coding agents / ADLC — One Memory, Every Coding Agent
2. Agentic support — Never Solve It Twice  <-- RecallDesk targets this
3. Agentic fraud detection — Remember the Attacker
4. Agentic marketing — Campaigns That Know the Customer
5. Financial planning — The Planner That Remembers
6. Medical record management — Patient Context, Governed
7. Best auditability — Show Your Work (RecallDesk also covers this)
8. Token efficiency — Do More With Fewer Tokens (RecallDesk measures this)

Theme 02 brief points: search before solving; learn from every fix;
learn from people; prove it.

## Meko developer surface
Sources: https://docs.mekodata.ai/reference/mcp-server/ ,
https://docs.mekodata.ai/reference/datapack-api/ ,
https://docs.mekodata.ai/use-meko/api-keys/

- MCP endpoint (same for every datapack): https://mcp.mekodata.ai/mcp
  Select the datapack by passing `datapack_id` on each tool call.
- API key: portal Settings > API Keys, starts with `mko_tkn_`, shown once,
  max 10 active keys, 1-year expiry. Send `Authorization: Bearer <key>`
  plus a `User-Agent` header (requests without either are rejected).
- MCP tools used by RecallDesk: `datapack_list`, `context_search`
  (memory + knowledge base + conversations in parallel),
  `memory_add`, `memory_promote` (private -> shared knowledge, owner/maintainer),
  `conversation_create`, `conversation_add_message` (input/output/reasoning/plan
  = decision trace).
- REST base https://api.mekodata.ai/api/v1 — datapack CRUD, knowledge upload,
  artifacts (`POST /datapacks/{id}/artifacts`), `memory_promote` mirror
  `POST /promote-memories`. Memory search/add and conversation capture are MCP-only.
- Free tier (lifetime, one-time): 1,000 conversation turns, 10,000 memory adds,
  1,000 searches of each type. Budget demo runs accordingly.
- Open-source local Meko also exists (single binary, MCP at 127.0.0.1:7777/mcp,
  REST /api/v1) — a fallback if Cloud quotas run out.

## Competitive note
Public entries already target Theme 02 with plain reuse + token savings.
RecallDesk differentiates on governed reuse: human approval before sharing,
policy-version staleness blocking, contradiction checks, and cited traces —
aimed at Use of Meko (30%) + Best use of shared memory ($1,000).

```


## public/index.html

```
<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>RecallDesk — Never Solve It Twice</title>
<style>body{font-family:system-ui;margin:0;background:#0b1020;color:#e8ecf8}main{max-width:980px;margin:auto;padding:28px}h1{margin:0}.sub{color:#9fb0d8}.card{background:#141b33;border:1px solid #26325c;border-radius:14px;padding:18px;margin:16px 0}button{background:#6d5cff;color:#fff;border:0;border-radius:9px;padding:10px 16px;cursor:pointer}button.alt{background:#26325c}input,select{width:100%;padding:11px;border-radius:9px;border:1px solid #33427a;background:#0e1530;color:#fff;margin:6px 0 12px}pre{white-space:pre-wrap;background:#0e1530;padding:14px;border-radius:10px;overflow:auto}.pill{display:inline-block;background:#26325c;border-radius:99px;padding:3px 10px;margin-right:6px;font-size:13px}.grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}@media(max-width:760px){.grid{grid-template-columns:1fr}}</style></head>
<body><main>
<h1>RecallDesk</h1><p class="sub">If one agent fixed it yesterday, every agent knows it today — and no agent reuses a stale fix. ContextCon Theme 02 · Agentic support</p>
<p><span class="pill" id="mode">mode…</span><span class="pill" id="policy">policy…</span><span class="pill" id="counts">…</span></p>
<div class="card"><h2>New ticket</h2>
<label>Agent on shift</label><select id="agent"><option>Agent-A (morning)</option><option>Agent-B (night)</option><option>Agent-C (weekend)</option></select>
<label>Customer ticket</label><input id="ticket" value="VPN drops every few minutes on hotel wifi">
<button onclick="send()">Search memory, then solve</button>
<button class="alt" onclick="bump()">Simulate policy change (bump version)</button>
<button class="alt" onclick="report()">Export decision-trace artifact</button>
<pre id="out">Try: send the VPN ticket, approve the proposed fix, switch to Agent-B, rephrase the ticket and send again.</pre></div>
<div class="grid"><div class="card"><h2>Pending human approvals</h2><div id="proposals"></div></div>
<div class="card"><h2>Shared memory (datapack)</h2><div id="memories"></div></div></div>
<div class="card"><h2>Decision traces — why did the agent do that?</h2><div id="traces"></div></div>
</main><script>
const $=id=>document.getElementById(id);
async function api(p,b){const r=await fetch(p,{method:b?'POST':'GET',headers:{'Content-Type':'application/json'},body:b?JSON.stringify(b):undefined});return r.json()}
async function refresh(){const s=await api('/api/state');$('mode').textContent='backend: '+s.mode+(s.datapackId?' · datapack '+s.datapackId.slice(0,8)+'…':'');$('policy').textContent='policy v'+s.policyVersion;$('counts').textContent=s.memories.length+' shared memories · '+s.traces.length+' traces';
$('proposals').innerHTML=s.proposals.filter(p=>p.status.startsWith('pending')).map(p=>`<p><b>${p.title}</b><br>${p.fix}<br><button onclick="approve('${p.id}')">Approve → share with every agent</button></p>`).join('')||'<p>None. New fixes wait here for a human.</p>';
$('memories').innerHTML=s.memories.map(m=>`<p><b>${m.title}</b> <span class="pill">policy v${m.policyVersion}</span><br>${m.fix}<br><small>learned by ${m.agent} · approved by ${m.approvedBy||'-'}</small></p>`).join('')||'<p>Empty — nothing shared yet.</p>';
$('traces').innerHTML=s.traces.slice().reverse().map(t=>`<p><b>${t.action}</b> · ${t.agent}<br><small>${t.reasoning}</small></p>`).join('')||'<p>No traces yet.</p>';}
async function send(){$('out').textContent=JSON.stringify(await api('/api/ticket',{text:$('ticket').value,agent:$('agent').value}),null,2);refresh()}
async function approve(id){$('out').textContent=JSON.stringify(await api('/api/approve',{proposalId:id}),null,2);refresh()}
async function bump(){$('out').textContent=JSON.stringify(await api('/api/policy/bump',{}),null,2);refresh()}
async function report(){const r=await api('/api/report',{});$('out').textContent=r.report;refresh()}
refresh();
</script></body></html>

```
