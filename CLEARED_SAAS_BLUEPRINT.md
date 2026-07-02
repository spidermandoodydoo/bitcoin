# CLEARED v2 — Hosted SaaS Blueprint
### UK ad-compliance pre-checker for regulated verticals · Path to £10k/mo
**Prepared for Dan Whitehouse · 2 July 2026**

---

## 1. The verdict (read this first)

**Build it. Cleared is more relevant in the age of AI, not less — because the regulator went AI-first before you did.**

The ASA's Active Ad Monitoring system processed **60M+ ads in 2025** across 30+ regulatory projects. **94% of enforcement actions now come from proactive AI sweeps**, not complaints. In weight-loss alone it captured 95,000 paid ads from 44 advertisers in 12 months and drove compliance to 99% under threat of MHRA/GPhC escalation. An enforcement notice went to **all 13,214 GPhC-registered pharmacies**. From **5 Jan 2026**, the less-healthy-food (HFSS) paid online ad ban is live and the ASA has said new rule regimes get AI monitoring from day one.

Translation: advertisers can no longer fly under the radar. The regulator scans everything, at machine speed. The only rational response is to pre-check at machine speed. **That is an arms race, and you sell the defensive weapon.**

**"Wouldn't people just use ChatGPT?"** Some will. Your answer is not "better AI" — it's four things a raw chat can't be:
1. **Deterministic first layer.** Named POMs, banned claim patterns, HFSS product categories are caught by versioned rules, not vibes. Zero hallucination on the stuff that gets people fined.
2. **Precedent-aware.** Verdicts cite the specific CAP/BCAP rule *and* the specific ASA ruling that set the precedent (e.g. the July 2025 rulings that killed "implied POM" ads with no drug named).
3. **An audit artifact.** Every check produces a timestamped, hash-stamped Compliance Receipt showing rule-pack version + verdict + citations. When the ASA letter arrives, "we pre-checked, here's the receipt" is worth the subscription alone. Agencies buy this to cover themselves with *their* clients.
4. **Always current.** Rule packs regenerate from the weekly ASA rulings feed. ChatGPT's knowledge of a ruling published last Wednesday is zero.

**Competitive gap (confirmed):** Cape.io is the serious UK player — CAP/BCAP trained with ex-Clearcast people — but it's enterprise, sales-led, broadcast/VOD-heavy. AdCreative.ai and the Meta-tool crowd ($249–599/mo bundles) check *platform* policy (Google/Meta), not UK statutory rules. GetGenAI/RegEd are US (FINRA/FDA). **Nobody owns self-serve, £49–399/mo, UK-statutory, regulated-vertical compliance.** That's the wedge.

**The honest £10k line:** 70% of micro-SaaS never breaks £1k/mo and median time to $1k MRR is 12–18 months. You are not the median: B2B (solo B2B founders make ~4x B2C by month 24), domain expert, professional acquisition marketer, product 70% built, AI-native (2x growth cohort), and the winning price band (£49–399, <250 customers to £10k) is exactly where the data says winners sit. **£10k/mo needs ~35–70 paying accounts.** Realistic window: **month 9–15 base case, month 6 stretch, month 18+ if distribution underperforms.** "Passive" is real from roughly month 6 onward (2–4 hrs/wk); months 0–3 are front-loaded (~6–8 hrs/wk).

---

## 2. Product definition

**Cleared** — paste ad copy, a landing-page URL, or upload creative → verdict in seconds:
- **CLEARED** / **NEEDS REVIEW** / **NOT CLEARED**
- Flagged phrases with the exact CAP/BCAP rule + relevant ASA ruling precedent
- A compliant rewrite for every flag
- A downloadable **Compliance Receipt** (audit PDF: verdict, rule-pack version, timestamp, SHA-256 of the checked content)

**Rule packs at launch (v1):**
1. **Weight-loss & POM-adjacent** (your deepest expertise; POM naming, implied-POM, injection-pen imagery, efficacy %, speed claims, before/afters)
2. **HFSS / less-healthy food** (ban live since 5 Jan 2026 — brand new, zero employer conflict, food & confectionery brands actively scrambling)
3. **Supplements & general health claims** (NHC register claims, "boosts immunity" class)

**v2 packs (month 3–6):** green/environmental claims, financial promotions (FCA s21 adjacent), cosmetics/aesthetics, gambling.

**ICP, in priority order:**
1. **Performance agencies** running regulated-vertical clients (5–50 staff). They buy the Agency tier for the receipts — it's professional indemnity in PDF form.
2. **In-house marketers** at supplement / aesthetics / food / fintech DTC brands.
3. **Pharmacies & clinics** (13,214 got the enforcement notice; they know the fear).

**Beachhead note (employer conflict):** lead marketing with **HFSS + supplements + agencies**. The weight-loss pack ships in-product but you don't proactively sell to direct CheqUp competitors. Own entity, own kit, own time, no CheqUp data — same guardrails as before.

---

## 3. Architecture — "must work" beats "zero cost"

```
┌─────────────────────────────  cleared.uk (Lovable)  ─────────────────────────────┐
│ Marketing site · Free checker · App (auth, dashboard, checks, receipts, billing) │
│ Lovable Cloud = Supabase: Postgres + Auth + RLS + Storage + Edge Functions       │
└──────────────┬────────────────────────────────────────────────┬──────────────────┘
               │                                                │
     Edge Fn: run-check                               Edge Fn: stripe-webhook
     1. Load active rule pack (DB)                    signature-verified, idempotent,
     2. Deterministic layer (regex/JSON rules)        updates subscriptions table
     3. LLM judgement (Anthropic API via secret)
     4. Merge → verdict → store → receipt hash
               │
               ▼
┌──────────────────────────  mama (the moat factory)  ─────────────────────────────┐
│ NOT in the request path. Nightly/weekly jobs:                                    │
│ · ASA rulings ingester (weekly Wed publish) → rulings table                      │
│ · Rule-pack compiler (Qwen drafts pattern candidates → YOU approve → publish     │
│   new versioned pack to Supabase)                                                │
│ · Eval suite: golden set of 150+ labelled ads; every pack/model change must      │
│   pass ≥ last score before publish (your 31-check Hermes discipline, applied)    │
│ · Content generator: each ruling → draft "ruling breakdown" article → approval   │
│   queue → publish to /rulings (the SEO/GEO engine)                               │
│ · Outreach front-half (already specced in CLAUDE_CODE.md): signal watcher →      │
│   Companies House enrich → draft → APPROVAL GATE → send. PECR gates stay.        │
└───────────────────────────────────────────────────────────────────────────────────┘
```

**Why cloud LLM in the request path, not the rig:** a paid product cannot depend on Bearsden's electricity. A check is ~3–4k tokens; Sonnet-class pricing puts it at **~2p/check**; a heavy customer doing 300 checks/mo costs ~£5–6 to serve against £149 revenue (<5% COGS; Haiku-class drops it ~10x). The rig's zero-marginal-cost advantage goes where downtime is free: rulings ingestion, pack compilation, eval runs, content drafting. Optional later: Cloudflare-Tunnel the rig as a *primary* with cloud fallback — but only after MRR justifies the complexity.

**Reuse from the existing repo (don't rebuild):** the prefilter rule logic (port patterns to JSON rule packs), the prompt in `prompt.py` (becomes the Edge Function system prompt), the verdict-merge scoring, the golden test cases, and the entire CLAUDE_CODE.md outreach spec. The FastAPI app itself is retired as the customer-facing product; it can live on as your local dev harness.

---

## 4. THE LOVABLE PROMPTS

Do **not** paste one mega-prompt. Lovable performs dramatically better staged. Paste **Prompt 0 into Project → Settings → Knowledge**, then run Prompts 1–6 in order, testing between each. Connect Supabase (Lovable Cloud default is fine) before Prompt 2, add the `ANTHROPIC_API_KEY` secret when Prompt 3 asks, and Stripe **test-mode** keys at Prompt 4.

---

### PROMPT 0 — paste into Lovable "Knowledge" (project context)

```
PROJECT: Cleared — a UK advertising compliance pre-checker SaaS.

WHAT IT DOES: Marketers paste ad copy (or a landing page URL). The app checks it
against UK advertising rules (CAP Code, ASA enforcement notices, MHRA rules for
medicines, the 2026 HFSS less-healthy-food ad ban) and returns a verdict:
CLEARED, NEEDS REVIEW, or NOT CLEARED — with flagged phrases, the specific rule
breached, a link to the relevant ASA ruling precedent, and a compliant rewrite.
Every check generates a "Compliance Receipt": a timestamped audit record.

WHO USES IT: UK performance-marketing agencies and in-house marketers in
regulated verticals (health, supplements, food/HFSS, finance). They pay monthly.

ARCHITECTURE PRINCIPLES (follow strictly):
1. Supabase for everything backend: Postgres, Auth, Row Level Security, Storage,
   Edge Functions. All third-party keys (Anthropic, Stripe) live ONLY in Edge
   Function secrets. NEVER put any secret in client code.
2. The compliance check runs in an Edge Function called "run-check". It is a
   two-layer engine: (a) a deterministic rules layer that scans text against
   versioned JSON rule packs stored in the database — this layer ALWAYS runs and
   its findings can never be overridden by the AI layer; (b) an AI judgement
   layer calling the Anthropic Messages API (model: claude-sonnet-4-6) for
   nuanced issues. Results merge into one verdict. If the AI call fails, return
   the deterministic results with verdict capped at NEEDS REVIEW and a notice
   "AI layer unavailable — rule-based result only". Never fail the whole check
   because the AI call failed.
3. Verdict logic: any CRITICAL deterministic hit => NOT CLEARED. Any MAJOR hit
   or AI-flagged issue => NEEDS REVIEW. No hits => CLEARED.
4. Every check is written to the checks table BEFORE returning, with a SHA-256
   hash of the submitted content, the rule_pack version id, and model id. This
   is the audit trail — it is the product's core value. Never skip it.
5. Plan limits are enforced SERVER-SIDE in the Edge Function (count this
   month's checks for the workspace against the plan limit). Client-side checks
   are cosmetic only.
6. RLS on every table. Users only see rows belonging to their workspace.
   rule_packs and rulings are world-readable (published rows only) but only
   service-role writable.
7. Tone of the product: calm, precise, professional. It is an assistive
   pre-check tool, NOT legal advice and NOT formal clearance (like Clearcast).
   That disclaimer appears in the footer, on every result, and on every receipt.
8. Language: British English throughout. Currency: GBP.

DESIGN: Clean, serious, regulatory-credible. White background, ink-navy text,
one accent (verdict colours: green #0E7A3D, amber #B45309, red #B91C1C).
Typeface: Inter or similar. Think "GOV.UK meets Linear" — zero gimmicks. The
verdict screen is the hero of the whole product; it must look like something
you could screenshot into a client deck.

PLANS: Free (3 checks/mo, 1 user, no receipts) · Solo £49/mo (100 checks,
receipts) · Pro £149/mo (400 checks, 3 users, all rule packs, API access
later) · Agency £399/mo (1,500 checks, 10 users, unlimited client workspaces,
white-label receipts). 14-day trial on paid plans, card required.
```

---

### PROMPT 1 — Marketing site + free checker shell

```
Build the public marketing site for Cleared with these pages:

1. HOME (/): Hero: "Check your ad against UK advertising rules — before the
   ASA does." Sub: "The ASA's AI now scans 60 million ads a year. Cleared
   pre-checks your copy against the CAP Code, enforcement notices and real ASA
   rulings in seconds — and gives you an audit-ready receipt." Primary CTA
   "Run a free check", secondary "See pricing". Below the fold: a 3-step
   how-it-works (Paste → Verdict with rule citations → Compliance Receipt),
   a section on the three launch rule packs (Weight-loss & POM, HFSS food,
   Supplements & health claims), a "Built for agencies" section highlighting
   client workspaces and white-label receipts, an FAQ, and a footer with the
   disclaimer: "Cleared is an assistive pre-check tool. It is not legal advice
   and not formal advertising clearance."
2. PRICING (/pricing): 4-tier table per the Knowledge plans, monthly/annual
   toggle (annual = 2 months free), FAQ underneath.
3. FREE CHECKER (/check): a large textarea ("Paste your ad copy — headline,
   body, CTA"), a vertical selector (Weight-loss & health / Food & drink /
   Supplements / Other), and a "Check my ad" button. For now, wire it to a
   placeholder that returns a mocked result object — I will connect the real
   engine next. Design the RESULT view now though: verdict banner (colour-coded,
   huge), a list of flagged phrases each showing the phrase highlighted in
   context, severity chip, rule reference, explanation, and suggested rewrite
   in a copy-to-clipboard block. Below results for anonymous users: an email
   capture — "Get the full report + rewrite pack by email" — and a CTA to
   create a free account for 3 checks/month.
4. RULINGS LIBRARY (/rulings and /rulings/[slug]): an index of ASA ruling
   breakdown articles (title, vertical tag, date, 1-line summary) and an
   article template page (prose + a "what this means for your ads" box + a
   CTA to run a check). Content comes from a rulings table later — for now,
   render 3 hard-coded sample articles.
Mobile responsive throughout. No login required for any of this yet.
```

---

### PROMPT 2 — Auth, database schema, RLS

```
Connect Supabase and set up the full backend schema with Row Level Security.

AUTH: Email+password and Google OAuth. After signup, create a workspace and
add the user as role "owner". Support inviting members by email (roles:
owner, member) up to the plan's user limit.

TABLES (create exactly, with RLS as specified):

workspaces: id uuid pk, name text, plan text default 'free'
  (free|solo|pro|agency), stripe_customer_id text, stripe_subscription_id
  text, subscription_status text default 'inactive', trial_ends_at
  timestamptz, created_at.
workspace_members: workspace_id fk, user_id fk (auth.users), role text,
  unique(workspace_id, user_id).
clients: id, workspace_id fk, name text, created_at.  -- agency client folders
rule_packs: id, slug text, name text, version int, vertical text,
  rules jsonb, status text default 'draft' (draft|published|retired),
  published_at, notes text.
  rules jsonb shape: [{id, pattern (regex, case-insensitive), flags,
  severity ('critical'|'major'|'minor'), rule_ref (e.g. "CAP 12.12"),
  explanation, rewrite_hint, ruling_url (nullable)}]
checks: id, workspace_id fk, client_id fk nullable, user_id fk,
  input_text text, input_url text nullable, vertical text,
  content_sha256 text, rule_pack_id fk, rule_pack_version int,
  model_id text, verdict text, deterministic_hits jsonb, ai_findings jsonb,
  rewrite text, ai_layer_ok boolean, latency_ms int, created_at.
receipts: id, check_id fk unique, receipt_number text unique
  (format CLR-YYYY-000001), pdf_path text nullable, created_at.
rulings: id, slug unique, title, vertical, ruling_date date, asa_url text,
  summary text, article_md text, status text default 'draft', published_at.
usage_counters: workspace_id, period (YYYY-MM), checks_used int,
  pk(workspace_id, period).
email_captures: id, email, source text, created_at.
events: id, workspace_id nullable, user_id nullable, type text,
  payload jsonb, created_at.  -- product analytics

RLS:
- workspaces / workspace_members / clients / checks / receipts /
  usage_counters: members can select rows for their workspace; inserts/updates
  scoped the same; only owners can update workspace or manage members.
- rule_packs, rulings: anyone (including anon) can SELECT where
  status='published'. No client-side writes at all (service role only).
- email_captures: anon can INSERT only. events: authenticated insert only,
  select restricted to own workspace.

APP SHELL after login: sidebar (New check, History, Clients, Rulings,
Settings, Billing). History = filterable table of checks (date, verdict chip,
vertical, client, user) opening a full result view identical to the checker
result design. Settings = workspace name, members, invite flow.
Seed one published rule_pack per launch vertical with 5 placeholder rules
each so the UI has real data; I will replace rule contents via SQL.
```

---

### PROMPT 3 — The compliance engine (Edge Function)

```
Create Edge Function "run-check" implementing the two-layer engine from the
project Knowledge. It needs the ANTHROPIC_API_KEY secret — prompt me for it.

INPUT (POST, authed user OR anonymous for the free public checker):
{ text?: string, url?: string, vertical: string, client_id?: uuid }

FLOW:
1. If url provided: fetch the page server-side (10s timeout), strip to
   visible text + meta title/description + any JSON-LD FAQ text (structured
   data is scanned by regulators too), cap at 15,000 chars. If fetch fails,
   return a clear error.
2. AUTH + LIMITS: if authenticated, resolve workspace, plan, and this
   period's usage_counters row; if checks_used >= plan limit return 402 with
   {error:"limit_reached", used, limit}. If anonymous: rate-limit by hashed
   IP to 1 check/day (store in events), and force the result to hide rewrites
   behind the email capture.
3. DETERMINISTIC LAYER: load the highest-version published rule_pack for the
   vertical (plus the 'universal' pack). Run every rule's regex against the
   text. Collect hits with matched phrase, char offsets, severity, rule_ref,
   explanation, rewrite_hint, ruling_url.
4. AI LAYER: call Anthropic Messages API, model claude-sonnet-4-6, max_tokens
   2000, with a system prompt stating: you are a UK advertising compliance
   reviewer applying the CAP Code, the ASA/MHRA/GPhC enforcement notice on
   weight-loss POMs, and the HFSS less-healthy-food ad restrictions; you are
   conservative; you NEVER approve content the deterministic layer flagged;
   respond ONLY with JSON: {findings:[{quote, issue, rule_ref, severity,
   suggested_fix}], overall_risk: "low"|"medium"|"high",
   compliant_rewrite: string}. User message = the ad text + vertical + a list
   of deterministic hits (so it doesn't duplicate them). Parse defensively:
   strip code fences, try/catch JSON.parse; on any failure set ai_layer_ok
   =false and continue.
5. MERGE: verdict = NOT CLEARED if any critical deterministic hit OR ai
   overall_risk high; NEEDS REVIEW if any major/minor hit or medium risk or
   ai_layer_ok=false; else CLEARED.
6. PERSIST: sha256 of input, insert into checks with all fields, increment
   usage_counters atomically, insert receipt row with next receipt_number
   (Postgres sequence). Insert an events row.
7. RETURN the full result object including receipt_number.

FRONTEND: wire /check and the in-app New Check page to this function.
Loading state: staged messages ("Scanning against rule pack v{n}…",
"Applying CAP Code judgement…"). Errors: friendly, specific, never a raw
stack. Result view: as designed, plus a "Download Compliance Receipt" button
(paid plans) → opens a print-optimised receipt page: Cleared wordmark,
receipt number, timestamp (UTC), verdict, rule pack slug+version, model id,
content SHA-256, flagged items with rule refs, and the disclaimer. Use the
browser print-to-PDF; no server PDF generation needed for v1.
```

---

### PROMPT 4 — Stripe subscriptions + metering

```
Add Stripe subscriptions (TEST MODE first — I'll provide test keys, then we
swap to live keys at launch).

1. Secrets: STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET.
2. Edge Function "create-checkout": authed; input {plan: solo|pro|agency,
   interval: monthly|annual}; creates/reuses the Stripe customer (store id on
   workspace), creates a subscription Checkout Session with a 14-day trial,
   success_url /billing?status=success, cancel_url /pricing. Look up price
   IDs from a PLAN_PRICES map I can edit.
3. Edge Function "stripe-webhook": verify signature on the RAW request body
   using STRIPE_WEBHOOK_SECRET (constructEvent). Handle
   checkout.session.completed, customer.subscription.updated,
   customer.subscription.deleted, invoice.payment_failed. Update the
   workspace's plan + subscription_status accordingly (map price id → plan).
   MUST be idempotent: record processed event ids in an events row and skip
   duplicates. Return 200 fast.
4. Edge Function "customer-portal": returns a Stripe Billing Portal session
   URL so customers self-serve card changes and cancellation.
5. BILLING PAGE: current plan, checks used vs limit this month (progress
   bar), trial countdown if trialling, upgrade/downgrade buttons → checkout,
   "Manage billing" → portal. Downgrade takes effect immediately in-app if
   Stripe confirms.
6. GATING: enforce plan limits ONLY via the server-side check in run-check
   (already built). Free plan: hide receipt downloads and client workspaces
   with tasteful upgrade prompts, never dead ends.
7. Add /billing success + cancelled states, and dunning: if
   subscription_status='past_due', show a non-dismissable banner with a
   "Fix payment" portal link; app stays read-only for new checks after 7
   days past_due.
```

---

### PROMPT 5 — Agency features + rulings CMS

```
1. CLIENT WORKSPACES (Pro/Agency): CRUD for clients; every new check can be
   assigned to a client; History filters by client; a client detail page
   shows their checks, verdict mix, and a "Client compliance summary" export
   (print view listing all receipts in a date range) — this is the artefact
   agencies attach to monthly client reports. Agency plan: receipts and the
   summary hide Cleared branding and show the agency's own name/logo
   (workspace setting, logo upload to Storage).
2. RULINGS ADMIN: a simple admin area gated to workspaces where
   plan='agency' AND a boolean is_admin flag on workspace (I'll set mine via
   SQL). CRUD for the rulings table with markdown editor and
   publish/unpublish. Published rulings render on the public /rulings pages
   with clean SEO: semantic HTML, title/meta description from fields,
   OpenGraph tags, and JSON-LD Article schema. Add an XML sitemap covering
   marketing pages + published rulings, and a robots.txt.
3. EMAIL CAPTURE FLOW: when an anonymous checker submits email, store it and
   show the full result inline (don't actually email for v1 — I'll wire
   ESP later). Add a settings toggle for me to export email_captures as CSV.
4. Add an in-app "What changed" panel on the dashboard listing the 5 newest
   published rulings and any rule-pack version bumps — the retention hook
   that makes the tool feel alive weekly.
```

---

### PROMPT 6 — Hardening pass (run before launch)

```
Quality pass. Go through the whole app and fix/verify:
1. RLS: confirm every table denies cross-workspace reads. Write a test plan
   listing each table and the expected deny behaviour.
2. run-check: confirm limits can't be bypassed by parallel requests
   (increment counter atomically / row lock), AI-layer failure degrades
   gracefully, malformed regex in a rule pack is caught per-rule (one bad
   rule must not kill the check), and 15k char cap is enforced.
3. stripe-webhook: signature verification on raw body confirmed; duplicate
   event replay is a no-op; unknown price ids log an event and don't crash.
4. Anonymous checker: IP rate limit works; no receipt or history leakage.
5. All secrets server-side only — grep the client bundle for 'sk_', 'whsec',
   'ANTHROPIC'.
6. Empty states, loading states, and error states on every page; 404 page;
   mobile pass on checker + result + billing.
7. Lighthouse: marketing pages ≥ 90 performance/SEO. Compress hero assets.
8. Add a /status note in the footer and a support mailto.
List everything you changed.
```

---

## 5. Rule packs & evals (the moat work, on mama)

The Edge Function is a shell; **the rule packs are the product.** Process:

1. **Seed packs (week 1, you + Qwen):** port `prefilter.py` patterns into the JSONB shape. Weight-loss pack: named POMs + brand names, implied-POM phrasing from the July 2025 rulings ("skinny jab", "weight loss injection" formulations, pen imagery keywords), efficacy %, speed-of-loss, "guaranteed", BMI-free targeting claims. HFSS pack: identifiable LHF product mentions in paid placements, brand-only exemption logic notes. Supplements: unauthorised health-claim verbs against the GB NHC register categories.
2. **Weekly refresh (automated, gated):** ASA publishes rulings Wednesdays. Ingester pulls new rulings → Qwen drafts (a) candidate rule additions and (b) a ruling-breakdown article → both land in an approval queue → you approve on your phone → publisher script bumps pack version in Supabase and publishes the article. **Your approval is the only human step, ~20 min/week.**
3. **Eval gate (non-negotiable, your Hermes discipline):** a golden set of 150+ labelled ads (30 min to assemble from rulings + your own compliant copy). Script runs the full engine against it on every pack/model/prompt change; publish only if precision/recall ≥ previous. Never print a verdict you can't defend — same rule, new product.

---

## 6. The automated GTM engine

You're the growth lever; the system's job is to make growth compounding and low-touch. One channel at a time, in this order:

**Engine 1 — Rulings SEO/GEO (weeks 1–∞, the compounding asset).** Every ASA ruling becomes a breakdown page within 48h of publication: what was banned, the exact rule, what compliant looks like, "check your own ad" CTA. Nobody else does this at speed and depth; it targets the exact moment a marketer Googles a ruling in a panic, and it's precisely the citable, structured content AI answer engines surface (your Boldspace GEO playbook, applied to your own asset). 40–60 pages by month 3. Cost: your 20-min weekly approval.

**Engine 2 — Free checker as lead magnet.** `/check` with no signup for the first check. Position pages per pack: "HFSS ad checker", "Is my weight-loss ad ASA-compliant?", "Supplement claim checker". Email capture → automated 4-email sequence (results recap → agency receipt use-case → ruling roundup → trial offer).

**Engine 3 — Rulings-triggered outreach (the CLAUDE_CODE.md build, reused).** A company named in a fresh upheld ruling is a lawful, public, bleeding-neck lead. Watcher → Companies House enrich → compliant draft → **your approval gate** (PECR stays; "automated" ≠ auto-send) → send. 5–15 ultra-warm sends/week, ~15 min of approvals.

**Engine 4 — Founder-led LinkedIn (month 2+).** One post/week: ruling teardowns. You already write these in your head daily. Drafts auto-generated from the same pipeline; you edit and post.

**Explicitly NOT doing:** paid ads before £3k MRR (CAC kills bootstrapped SaaS; the data says community/content wins first revenue), Product Hunt theatre, multi-channel spray.

---

## 7. The £10k model (numbers I'll defend)

Unit economics: blended ARPA target **£180–230/mo** (agency-weighted). COGS ~2p/check → <5% of revenue. Stripe ~2.4%. Fixed stack: Lovable + Supabase Pro + domain + ESP ≈ **£70–120/mo**. Net margin at £10k MRR: **~85–90%**.

| Scenario | Mix | MRR | Paying accounts | When |
|---|---|---|---|---|
| Floor (still a win) | 25 Solo + 10 Pro | £2,715 | 35 | Mo 6–9 |
| **Base — the target** | 15 Solo + 25 Pro + 15 Agency | **£10,445** | 55 | **Mo 9–15** |
| Stretch | 10 Solo + 30 Pro + 20 Agency | £12,940 | 60 | Mo 6–9 |

Funnel to base case (monthly steady-state by ~month 6): 6k organic visits → 300 free checks (5%) → 60 signups (20%) → 12 trials (20%) → 8 paid (65% trial-conv, card-required) → net +6/mo after ~5% monthly logo churn. Those rates are ordinary B2B-tool numbers, not heroics; the load-bearing assumption is the **traffic**, and traffic is your actual profession.

Market depth check: 13,214 noticed pharmacies + thousands of supplement/food/aesthetics SMBs + several hundred UK performance agencies. 55 accounts is not a market-size problem.

---

## 8. Ops automation (the "passive" part)

- **Support:** docs page + an in-app FAQ; email support with a 24h SLA note. At this ARPA, expect <2 tickets/week by month 6.
- **Monitoring:** Supabase log alerts + a daily self-test cron (runs one canary check end-to-end, pings you only on failure). Stripe radar defaults on.
- **Churn defence:** the weekly "What changed" panel + monthly "your compliance summary" email (auto) = the reason not to cancel in quiet months.
- **Weekly human loop (total ~2–3 hrs):** approve rules + article (20m) · approve outreach (15m) · LinkedIn post (30m) · support (30m) · metrics glance (15m).

---

## 9. Guardrails

1. **Not legal advice / not clearance** — footer, results, receipts, T&Cs. Verdicts show citations so humans can verify; NEEDS REVIEW exists precisely so you never over-promise.
2. **Your own marketing must be immaculate.** A compliance product with a non-compliant ad is dead on arrival. Every public claim goes through Cleared itself (nice story, also true).
3. **Entity + insurance:** Ltd company before first live payment; professional indemnity quote once MRR > £2k.
4. **Employer separation:** own entity, own hardware, own hours, zero CheqUp data or contacts; don't solicit direct CheqUp competitors. HFSS/supplements/agencies keep the beachhead clean.
5. **PECR/GDPR:** outreach gates stay human-approved; suppression list honoured automatically; corporate subscribers only.

---

## 10. Launch sequence

**Weekend 1:** Prompts 0–3 in Lovable · seed rule packs from prefilter.py · golden-set eval v1 · buy domain, connect.
**Week 1:** Prompt 4 (Stripe test) · full payment loop with Stripe CLI · Prompt 5 · first 10 ruling articles (backfill from 2025–26 weight-loss + HFSS rulings).
**Week 2:** Prompt 6 hardening · swap Stripe to live · soft launch: 15 warm contacts in agency-land (you know plenty who aren't conflicted) for feedback + founding-customer pricing (30% off year one, cap 20).
**Weeks 3–6:** rulings engine weekly cadence · outreach engine live with gates · LinkedIn cadence · iterate rule packs from real user checks (with consent flag).
**Month 3 checkpoint:** ≥£1k MRR and organic trending up → continue. Miss badly → see kill criteria below.

---

## 11. FULL QA — adversarial review of this plan

| # | Risk | Sev | Mitigation | Residual confidence |
|---|---|---|---|---|
| 1 | "People will just use ChatGPT" | High | Deterministic layer, precedent citations, receipts, weekly currency. Moat is thin on tech, real on trust+speed+distribution. | Medium-high — receipts + agency workflow are the true lock-in |
| 2 | Cape.io launches self-serve downmarket | Med | Own SMB wedge + verticals they ignore now; speed; if it happens, you're the acquisition target, not the corpse | Medium |
| 3 | False negative → customer gets ruled against anyway | High | NEEDS REVIEW class, conservative AI prompt, disclaimers, eval gate, citations for human verify. Never market "guarantee". | High that it's survivable; certain it will eventually happen |
| 4 | Lovable-generated security holes (RLS gaps, webhook spoofing) | High | Prompt 6 hardening is mandatory, plus your own manual pass: try cross-workspace reads, replay a webhook, race the usage counter | High after hardening; DO NOT launch without it |
| 5 | Traffic assumption fails (SEO slower than modelled) | High | It's the load-bearing assumption. Backup: outreach engine + LinkedIn are traffic-independent; agencies can be closed 1:1 | Medium — this is where £10k slips from mo 12 to mo 18 |
| 6 | Regulatory drift (rules change under you) | Med | That's the business model — drift is why they subscribe. Weekly pipeline turns the risk into the retention feature | High |
| 7 | Employer conflict perception | Med | Guardrails §9.4; beachhead choice; disclose if ever asked directly | High if beachhead respected |
| 8 | "Passive" disappointment | Med | Set honestly: 6–8 hrs/wk mo 0–3, 2–3 hrs/wk after. It's leveraged, not zero | High — stated plainly here |
| 9 | Churn higher than 5% (SMBs cancel in quiet months) | Med | Agency-weighting (annual plans, client lock-in via receipts archive), "What changed" cadence, annual discount | Medium-high |
| 10 | Verdict quality drifts as packs grow | Med | Eval gate blocks regressions; per-rule try/catch; version pinning on receipts | High |

**Kill criteria (pre-commit, so future-you can't rationalise):** kill or pivot if, by end of month 4: free-check → signup conversion < 8% after 500 checks, **and** organic sessions aren't compounding month-over-month, **and** fewer than 5 paying customers exist despite the outreach engine running. Any one alone is fixable; all three together means the wedge is wrong.

**What I will not certify:** "MUST work" is not a property any plan can have. What this plan has: a verified, growing, regulator-driven pain (60M ads scanned, 94% proactive enforcement, new bans landing with day-one AI monitoring); a confirmed gap at the self-serve UK-statutory price point; a founder whose day job is the exact missing skill (distribution); a product 70% built with the money path already proven by 15 passing tests; and unit economics with ~85–90% margins at target. Honest overall confidence: **~70% you reach £2–3k MRR by month 6–9; ~40–50% you reach £10k MRR inside 15 months; ~85–90% margin holds if you get there.** Those are strong odds for a nights-and-weekends build on assets you already own — and every input is on the defensible-numbers standard.

---

## Sources
- ASA, "Active Ad Monitoring system" — asa.org.uk/about-asa-and-cap/the-work-we-do/active-ad-monitoring-system.html (60M ads, 2025)
- ASA/CAP Enforcement Report, weight-loss POMs — asa.org.uk/resource/enforcement-report-weight-loss-prescription-only-medicines.html (95k ads, 44 advertisers, 99% compliance Jan 2026)
- ASA, updated Enforcement Notice (Sep 2025); "Trimming down problem ads" (13,214 pharmacies noticed; July 2025 implied-POM rulings)
- Higgs LLP, ASA AI monitoring analysis (94% of enforcement proactive; HFSS restrictions in force 5 Jan 2026)
- Cape.io Compliance Check launch (Oct 2025) — enterprise CAP/BCAP competitor positioning
- AdCreative.ai compliance checker pricing; AdStellar compliance-tool roundup 2026 (platform-policy focus of SMB tools)
- SaaSRanger 1,000-product study; Freemius State of Micro-SaaS 2025; SoftwareSeni solo-founder benchmarks; Stripe Atlas solo-founder report 2026 (B2B ~4x B2C by month 24)
- Lovable docs — Supabase integration, Edge Functions, Stripe webhooks (docs.lovable.dev; supabase.com/docs/guides/functions)
