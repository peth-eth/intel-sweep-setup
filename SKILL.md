---
name: intel-sweep-setup
description: Set up autonomous monitoring for a deployed app — signals, intel-digest endpoint, admin dashboard, and automated pipeline. Works on any stack and host. Always ends with a plain-language summary of what was done, what was skipped, and what needs human action.
---

You are setting up or auditing the autonomous monitoring pipeline for a deployed project. This gives you a continuous feed of crashes, user frustration, feature requests, and churn signals — without relying on users to report anything.

**End state:** A queryable endpoint that aggregates all intel from your app. An admin page to view it on demand. An automated process that checks it regularly and surfaces findings to wherever you work. You pick how automated: from "I'll check manually once a day" up to "fires every 15 minutes, writes to my notes, pings Telegram."

Two modes:
- **`/intel-sweep-setup`** — Audit what a project currently captures. Report gaps. Offer to fix.
- **`/intel-sweep-setup wire [project-name]`** — Full setup: signals → endpoint → admin page → automation.

**Always end with a plain-language summary** — what was done, what was skipped (and why), what needs human action.

---

# AUDIT MODE

## What you'll get at the end

```
INTEL COVERAGE AUDIT: [project name]
═════════════════════════════════════
Platform: [Vercel / Cloudflare / etc]   DB: [Turso / Supabase / etc]
Billing: yes/no   Chat: yes/no   Push: yes/no   Farcaster: yes/no
Observability already installed: [Sentry / none / etc]

── Tier 1: Eyes Open ─────────────────────────────────
[✓/✗/⚠] User counts (total, new today, DAU)
[✓/✗/⚠] Client errors
[✓/✗/⚠] Churn signals

── Tier 2: Understanding Users ───────────────────────
[✓/✗/⚠/N/A] Onboarding funnel
[✓/✗/⚠/N/A] Feature usage distribution
[✓/✗/⚠/N/A] Chat topics / emotional states   (chat only)
[✓/✗/⚠/N/A] Chat complaints + feature wishes (chat only)
[✓/✗/⚠/N/A] Prompt CTR                       (if prompts exist)
[✓/✗/⚠/N/A] Product intelligence             (shopping/content)
[✓/✗/⚠/N/A] Payment failures + cancellations (billing only)
[✓/✗/⚠/N/A] Feature / content dropoff
[✓/✗/⚠/N/A] User feedback / PMF

── Tier 3: Deep Ops ──────────────────────────────────
[✓/✗/⚠/N/A] Behavioral patterns (rage quit, consecutive failures)
[✓/✗/⚠/N/A] AI quality signals              (LLM only)
[✓/✗/⚠/N/A] Push notification health        (push only)
[✓/✗/⚠/N/A] Search dead ends                (search only)
[✓/✗/⚠/N/A] Rate limit hits
[✓/✗/⚠/N/A] Cron / content freshness
[✓/✗/⚠/N/A] Anti-abuse / bot detection      (game only)

── Farcaster add-on ──────────────────────────────────
[✓/✗/N/A] Frame → app conversion
[✓/✗/N/A] Cast-to-engagement
[✓/✗/N/A] Social-graph churn

── Infrastructure ────────────────────────────────────
[✓/✗] intel-digest endpoint exists
[✓/✗] Admin page exists and shows intel data
[✓/✗] Something calls the endpoint regularly (or manual check)
[✓/✗] Findings surfaced somewhere persistent

═════════════════════════════════════
BROKEN (will 500 the endpoint): ...
GAPS (applicable but missing): ...
NOT APPLICABLE: ...
UNCLEAR: ...
═════════════════════════════════════
```

✓ covered | ⚠ exists but broken/incomplete | ✗ missing | N/A not applicable

Then ask: "Want me to fix the gaps? I'll implement what applies and skip what doesn't."

---

## Step 0: Readiness check

Before anything else:
- **Deployed URL?** Can you hit `https://[domain]/` and get a response?
- **Users table?** Does the DB have a `users` (or equivalent) table with `id` and `created_at`?
- **Analytics events table?** A central event log (see Phase 1 for what this is and why you need it).

If any of these is missing, the intel pipeline can still be *built now* — and should be, before users arrive. Some queries will return empty until you have data. Note what's missing in the audit output.

## Step 1: Identify project type

Read the codebase:
- **DB layer**: Prisma, Turso/libsql, Supabase, Drizzle, Mongoose?
- **Has billing?** Stripe, Lemon Squeezy, or free?
- **Has chat/AI?** LLM responses, user messages stored?
- **Has onboarding/trials?** Multi-step flow, trial periods?
- **Has recurring features?** Habits, streaks, scheduled content?
- **Has push?** Web push, FCM, APNs?
- **Has search?** Free-text or content search?
- **Has analytics events table?** Central event log?
- **Is it a game?** Missions, deaths, progression?
- **Is it a Farcaster miniapp?** `@farcaster/frame-sdk` in package.json, frame metadata in layout, Farcaster auth?

Mark inapplicable tiers explicitly — don't skip silently.

## Step 2: Detect platform

Check project root:

| File | Platform |
|------|----------|
| `vercel.json` or `.vercel/` | Vercel |
| `wrangler.toml` or `wrangler.jsonc` | Cloudflare Workers / Pages |
| `fly.toml` | Fly.io |
| `railway.json` or `.railway/` | Railway |
| `Dockerfile` + none above | VPS / self-hosted |
| None found | Ask the user |

Then check `package.json` for existing observability tools:
- `@sentry/nextjs` or `@sentry/cloudflare` → Sentry installed — skip custom `client_errors` table, use Sentry API in digest instead
- `@vercel/analytics` → real user metrics already captured
- `@vercel/speed-insights` → Core Web Vitals already covered
- `@umami-js/tracker` or Umami script tag in layout → Umami already set up — add `umamiWebsiteId` to intel config
- `posthog-js` / `@posthog/node` → behavioral analytics present

## Step 3: Check existing admin page

Look for `src/app/admin/`, `src/app/app/admin/`, or any route with "admin" or "dashboard" in its path. If one exists, note what it already shows — intel-digest data belongs here, not in a separate tool.

## Step 4: Check signal coverage

For each applicable tier item: does the endpoint query it? Does the underlying table exist in schema? Is it actively written to in code?

---

## Signal Tiers

> ⚠️ **Data privacy:** The intel-digest endpoint returns user emails, messages, and behavioral data. It must be admin-only. Never expose the URL publicly, never commit the secret to version control, never log it in error messages or public channels.

### Tier 1: Eyes Open — every app, day 1, no exceptions

| Signal | What to look for | Why it matters |
|--------|-----------------|----------------|
| **User counts** | New signups today, total users, DAU (active last 24h), WAU (active last 7d) | Did anyone sign up? Are they coming back? |
| **Client errors** | `client_errors` table + dedup by message + `POST /api/client-error` + `window.onerror` hook mounted in main layout | Crashes you'll never hear about otherwise |
| **Churn signals** | Active/paying users silent 3+ days, with last event context | Early warning before cancellation |

### Tier 2: Understanding Users — feature-dependent

| Signal | Applies when | What to look for |
|--------|-------------|-----------------|
| **Onboarding funnel** | Multi-step onboarding exists | Step completion rates — where do users drop? |
| **Feature usage distribution** | Analytics events table exists | Which events fire most? Which features are people actually using vs. ignoring? |
| **Chat topics** | Chat/AI exists | Top topics from `chat_topic` events or LLM metadata |
| **Emotional state distribution** | Emotional state is tracked | User mood/energy signals from conversation |
| **Chat complaints** | Chat/AI exists | Keyword filter on messages: broken, bug, doesn't work, stuck, can't, error, frustrated, hate, quit |
| **Feature wishes** | Chat/AI exists | Wish patterns: "I wish", "can you add", "would be great if", "please add" → `feature_signals` table |
| **Prompt CTR** | Suggested prompts exist | Impressions vs clicks per prompt — what's resonating vs ignored? |
| **Product intelligence** | Shopping, content, or inventory features | Top items/content across all users |
| **Payment failures** | Billing exists | Stripe `invoice.payment_failed` → logged to events |
| **Trial-to-paid conversion** | Trials exist | Users whose trial ended — converted or churned? |
| **Subscription cancellations** | Billing exists | Cancel reasons captured via Stripe flow? |
| **Feature / content dropoff** | Habits, streaks, or recurring content | Active features with no recent activity |
| **Trial abandonments** | Trials exist | Started but missing check-in milestones |
| **User feedback / PMF** | Any product | Survey: most valuable, biggest gap, PMF answer, open to call |

### Tier 3: Deep Ops — at scale or complex products

| Signal | Applies when | What to look for |
|--------|-------------|-----------------|
| **Behavioral patterns** | Event log exists | Consecutive failures, burst-then-silence (rage quit), rapid retry loops |
| **AI quality signals** | LLM chat | Regenerations, "that's wrong" messages, very short AI responses |
| **Push notification health** | Push exists | Delivery rate, click-through, opt-out rate |
| **Search dead ends** | Search exists | Queries returning 0 results |
| **Rate limit hits** | Rate limiting implemented | Frequent hits per user — confusion or abuse signal |
| **Cron / content freshness** | Scheduled jobs exist | Did the job run? Is the data current? |
| **Anti-abuse / bot detection** | Game or competitive product | Flagged accounts, suspicious behavioral patterns |
| **Session quality** | Any product at scale | Actions per session, single-action bounce rate |

### Farcaster miniapp add-on

Detected if: `@farcaster/frame-sdk` in package.json, frame metadata in `layout.tsx`, or Farcaster-based auth.

| Signal | What to look for |
|--------|-----------------|
| **Frame → app conversion** | Frame views vs app opens — % of frame viewers who actually enter |
| **Cast-to-engagement** | Users who arrived via a specific cast — retention after day 1 |
| **Social-graph churn** | Users who followed via influencer cast but never returned |

## Step 5: Check automation

- Does `/api/admin/intel-digest` exist?
- Is there a cron, scheduled action, or MetaBrain sweep that calls it regularly?
- Is there an admin page where you can view results on demand?
- Is there a persistent place where findings land (TODO file, admin page, Telegram)?

---

# WIRE MODE

Full implementation. Run phases in order.

## Phase 0: Pre-flight

Read before writing anything:
1. DB schema file — what tables actually exist
2. Existing admin route — what auth pattern it uses
3. `package.json` — Sentry? Any existing observability?
4. Existing intel-digest if any — what's already there

Note: DB client type, auth method, applicable tiers. These determine what you build.

---

## Phase 1: Implement missing signal sources

Only build what's applicable. Skip tiers that don't apply.

### The analytics_events table (required by most of Tier 2+)

If it doesn't exist, create it first. This is your central event log — every meaningful user action goes here. One row per event: who did what, when, with optional context.

```sql
CREATE TABLE IF NOT EXISTS analytics_events (
  id TEXT PRIMARY KEY,
  user_id TEXT,
  event TEXT NOT NULL,
  page TEXT,
  metadata TEXT,
  created_at TEXT NOT NULL
)
```

Then log meaningful actions throughout your app:
```typescript
// Examples of what to log
await logEvent(userId, "onboarding_step", "/onboarding", { step: "allergies" });
await logEvent(userId, "feature_used", "/app", { feature: "shopping_list" });
await logEvent(userId, "chat_topic", "/app", { topic: "sleep" });
await logEvent(userId, "emotional_state", "/app", { state: "stressed" });
await logEvent(userId, "prompt_shown", "/app", { prompt: "Add to shopping list" });
await logEvent(userId, "prompt_clicked", "/app", { prompt: "Add to shopping list" });
```

### Client errors (Tier 1 — always, unless Sentry is installed)

**Schema** — add if missing:
```sql
CREATE TABLE IF NOT EXISTS client_errors (
  id TEXT PRIMARY KEY,
  message TEXT NOT NULL,
  stack TEXT, url TEXT, user_agent TEXT, user_id TEXT,
  count INTEGER DEFAULT 1,
  last_seen TEXT DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
  first_seen TEXT DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
)
```

**POST endpoint** — `src/app/api/client-error/route.ts`:
```typescript
import { NextResponse } from "next/server";
import { execute, queryOne } from "@/lib/db";

export async function POST(request: Request) {
  try {
    const { message, stack, url, userAgent, userId } = await request.json();
    console.error(`[CLIENT_ERROR] ${message}`);
    const existing = await queryOne("SELECT id FROM client_errors WHERE message = ?", [message]);
    if (existing) {
      await execute("UPDATE client_errors SET count = count + 1, last_seen = datetime('now') WHERE id = ?", [existing.id]);
    } else {
      await execute(
        "INSERT INTO client_errors (id, message, stack, url, user_agent, user_id) VALUES (?, ?, ?, ?, ?, ?)",
        [crypto.randomUUID(), message, stack, url, userAgent, userId ?? null]
      );
    }
  } catch {}
  return NextResponse.json({ ok: true });
}
```

**Client hook** — `src/hooks/useErrorReporter.ts`:
```typescript
"use client";
import { useEffect } from "react";

function reportError(error: { message: string; stack?: string }) {
  fetch("/api/client-error", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message: error.message, stack: error.stack, url: window.location.href }),
  }).catch(() => {});
}

export function useErrorReporter() {
  useEffect(() => {
    const onError = (e: ErrorEvent) => reportError({ message: e.message, stack: e.error?.stack });
    const onReject = (e: PromiseRejectionEvent) =>
      reportError({ message: `Unhandled: ${e.reason?.message || e.reason}`, stack: e.reason?.stack });
    window.addEventListener("error", onError);
    window.addEventListener("unhandledrejection", onReject);
    return () => {
      window.removeEventListener("error", onError);
      window.removeEventListener("unhandledrejection", onReject);
    };
  }, []);
}
```

Mount with `useErrorReporter()` in your main client component (usually `page.tsx` or `Shell.tsx`).

### Feature signals (Tier 2 — chat apps only)

> These patterns assume free-form conversational input. Only add this if your app has an LLM chat interface. They will produce noise in non-chat apps.

**Schema:**
```sql
CREATE TABLE IF NOT EXISTS feature_signals (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  signal TEXT NOT NULL,
  message_snippet TEXT,
  created_at TEXT NOT NULL
)
```

**Detection** — add to chat message handler (fire-and-forget after saving user message):
```typescript
const WISH_PATTERNS = [
  /\b(?:i wish|i'd love|i'd like)\b(.{10,100})/i,
  /\b(?:it would be (?:nice|great|helpful))\b(.{10,100})/i,
  /\b(?:please add|you should add|feature request)\b(.{10,80})/i,
];
const FALSE_POSITIVES = [/can you (?:tell me|explain|help|look at|check)/i];
if (WISH_PATTERNS.some(p => p.test(userMessage)) && !FALSE_POSITIVES.some(p => p.test(userMessage))) {
  execute("INSERT INTO feature_signals (id, user_id, signal, message_snippet, created_at) VALUES (?, ?, ?, ?, ?)",
    [crypto.randomUUID(), userId, userMessage.slice(0, 200), userMessage.slice(0, 300), new Date().toISOString()]
  ).catch(() => {});
}
```

### Payment failures (Tier 2 — billing only)

In Stripe webhook handler:
```typescript
case "invoice.payment_failed":
  await logEvent(userId, "payment_failed", undefined, {
    amount: event.data.object.amount_due,
    attempt: event.data.object.attempt_count
  });
```

### Push notification health (Tier 3 — push only)

```typescript
await logEvent(userId, "push_sent", undefined, { type: notifType });
// In service worker push click handler:
await fetch("/api/analytics/event", { body: JSON.stringify({ event: "push_clicked", type: data.type }) });
```

---

## Phase 2: Build the intel-digest endpoint

> ⚠️ **Security:** Never use a hardcoded fallback secret. If `INTEL_DIGEST_SECRET` is not configured, return a 500 with a configuration error — do not fall through to a known default value.

File: `src/app/api/admin/intel-digest/route.ts`

Rules:
- `export const maxDuration = 30`
- Fail with 500 if secret env var is not set — not 401 with a fallback
- Single try/catch wrapping all queries — one bad query must not kill the whole response
- `Promise.all` for parallel execution
- Only query tables that actually exist in schema — verify each before writing
- For "days elapsed" calculations use DB date math, not stored counters:
  - SQLite: `CAST((julianday('now') - julianday(started_at)) AS INTEGER) + 1`
  - Postgres: `EXTRACT(DAY FROM now() - started_at)::int + 1`
- `since` defaults to 15 min ago; churn/dropoff windows typically last 7 days
- **Every query function must accept `since` as a parameter** — no exceptions. Time-invariant queries (churn, flagged users, anti-bot) are the #1 cause of notification spam because they return the same data every sweep. See "Deduplication Pitfalls" below.

### Deduplication Pitfalls

These mistakes cause repeated Telegram notifications for the same bugs every 15 minutes:

**1. Time-invariant query functions**

Bad — returns same 30 churned users every sweep:
```typescript
async function getChurnSignals() {
  return prisma.agent.findMany({ where: { lastSeenAt: { lt: threeDaysAgo } } });
}
```

Good — only returns agents who newly crossed the churn threshold since last sweep:
```typescript
async function getChurnSignals(since: Date) {
  const newChurnCutoff = new Date(since.getTime() - 3 * 24 * 60 * 60 * 1000);
  return prisma.agent.findMany({
    where: { lastSeenAt: { lt: new Date(Date.now() - 3 * DAY), gte: newChurnCutoff } }
  });
}
```

Same pattern applies to anti-bot flags, feature requests, flagged users — anything not filtered by `since` will repeat every sweep.

**2. Title-based dedup fails when the LLM rewrites titles**

The LLM generates different titles for the same underlying bug each sweep ("Fix mission generation failure" vs "Mission scenario generation errors blocking progression"). Exact string match and even normalized match won't catch these.

Fix — use word-overlap dedup (3+ significant words = duplicate):
```typescript
const STOP_WORDS = new Set(["fix", "the", "a", "an", "in", "on", "for", "to", "of", "and", "or", "is", "are", "with"]);
function keyWords(s: string): Set<string> {
  return new Set(s.toLowerCase().replace(/[^a-z0-9 ]/g, "").split(/\s+/).filter(w => w.length > 3 && !STOP_WORDS.has(w)));
}
function isDuplicate(newTitle: string, existingTitles: string[]): boolean {
  const newWords = keyWords(newTitle);
  return existingTitles.some(existing => {
    let overlap = 0;
    for (const w of newWords) { if (keyWords(existing).has(w)) overlap++; }
    return overlap >= 3;
  });
}
```

**3. Notification gate on triage count, not write count**

Bad — fires even when all items were duplicates and nothing was written:
```typescript
const hasFindings = results.some(r => r.triaged > 0);
```

Good — only fires when something new was actually written to disk:
```typescript
// writeToTodo and writeToApprovalQueue must return number of items written
const hasNewFindings = results.some(r => r.bugs > 0 || r.newTasks > 0 || r.mentions > 0);
```

```typescript
import { NextRequest, NextResponse } from "next/server";
import { queryAll, queryOne } from "@/lib/db";

export const maxDuration = 30;

const SECRET = process.env.INTEL_DIGEST_SECRET;

export async function GET(req: NextRequest) {
  if (!SECRET) {
    return NextResponse.json({ error: "INTEL_DIGEST_SECRET not configured" }, { status: 500 });
  }
  if (req.nextUrl.searchParams.get("secret") !== SECRET) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const since = req.nextUrl.searchParams.get("since");
  const sinceISO = since
    ? new Date(since).toISOString()
    : new Date(Date.now() - 15 * 60 * 1000).toISOString();
  const sevenDaysAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000).toISOString();
  const yesterday = new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString();

  try {
    const [
      userCounts,
      clientErrors,
      churnSignals,
      // add applicable queries below
    ] = await Promise.all([
      getUserCounts(yesterday),
      getClientErrors(sinceISO),
      getChurnSignals(sinceISO),
      // ...
    ]);

    return NextResponse.json({
      since: sinceISO,
      generatedAt: new Date().toISOString(),
      userCounts,
      clientErrors,
      churnSignals,
      // ...
    });
  } catch (e) {
    return NextResponse.json(
      { error: e instanceof Error ? e.message : "Failed" },
      { status: 500 }
    );
  }
}
```

**Standard query blocks** (adapt table/column names to your schema):

```typescript
// Tier 1: User counts
async function getUserCounts(yesterday: string) {
  const [total, newToday, dau, wau] = await Promise.all([
    queryOne("SELECT COUNT(*) as count FROM users", []),
    queryOne("SELECT COUNT(*) as count FROM users WHERE created_at >= ?", [yesterday]),
    queryOne("SELECT COUNT(DISTINCT user_id) as count FROM analytics_events WHERE created_at >= ?", [yesterday]),
    queryOne("SELECT COUNT(DISTINCT user_id) as count FROM analytics_events WHERE created_at >= ?",
      [new Date(Date.now() - 7 * 86400000).toISOString()]),
  ]);
  return {
    total: total?.count ?? 0,
    newToday: newToday?.count ?? 0,
    dau: dau?.count ?? 0,
    wau: wau?.count ?? 0,
  };
}

// Tier 1: Client errors (deduplicated)
async function getClientErrors(since: string) {
  return queryAll(
    `SELECT message, COUNT(*) as count, MAX(last_seen) as last_seen, SUM(count) as total_occurrences
     FROM client_errors WHERE last_seen >= ? GROUP BY message ORDER BY count DESC LIMIT 20`,
    [since]
  );
}

// Tier 1: Churn signals
async function getChurnSignals() {
  const threeDaysAgo = new Date(Date.now() - 3 * 86400000).toISOString();
  return queryAll(
    `SELECT u.id, u.name, u.email, u.subscription_status,
            MAX(ae.created_at) as last_event, COUNT(DISTINCT ae.id) as event_count
     FROM users u LEFT JOIN analytics_events ae ON ae.user_id = u.id
     WHERE u.subscription_status IN ('active', 'trialing')
     GROUP BY u.id HAVING last_event IS NULL OR last_event < ?
     ORDER BY last_event ASC LIMIT 20`,
    [threeDaysAgo]
  );
}

// Tier 2: Feature usage distribution
async function getFeatureUsage(since: string) {
  return queryAll(
    `SELECT event, COUNT(*) as count, COUNT(DISTINCT user_id) as unique_users
     FROM analytics_events WHERE created_at >= ?
     GROUP BY event ORDER BY count DESC LIMIT 30`,
    [since]
  );
}

// Tier 2: Feature wishes (chat apps only)
async function getFeatureSignals(since: string) {
  const rows = await queryAll(
    `SELECT fs.signal, fs.message_snippet, fs.created_at, u.name as user_name
     FROM feature_signals fs LEFT JOIN users u ON u.id = fs.user_id
     WHERE fs.created_at >= ? ORDER BY fs.created_at DESC LIMIT 30`,
    [since]
  );
  const grouped = new Map<string, { signal: string; count: number; users: string[]; snippets: string[] }>();
  for (const r of rows) {
    const key = (r.signal as string).toLowerCase().slice(0, 80);
    const existing = grouped.get(key);
    const user = (r.user_name as string) || "anon";
    const snippet = (r.message_snippet as string) || "";
    if (existing) {
      existing.count++;
      if (!existing.users.includes(user)) existing.users.push(user);
      if (snippet && existing.snippets.length < 3) existing.snippets.push(snippet);
    } else {
      grouped.set(key, { signal: r.signal as string, count: 1, users: [user], snippets: snippet ? [snippet] : [] });
    }
  }
  return [...grouped.values()].sort((a, b) => b.count - a.count);
}

// Tier 2: Chat complaints (chat apps only)
async function getChatComplaints(since: string) {
  const KEYWORDS = ["broken", "bug", "doesn't work", "not working", "wrong", "error",
    "confused", "can't", "stuck", "weird", "frustrated", "help", "problem", "hate", "quit", "waste"];
  const placeholders = KEYWORDS.map(() => "LOWER(content) LIKE ?").join(" OR ");
  return queryAll(
    `SELECT content, created_at FROM chat_messages
     WHERE role = 'user' AND (${placeholders}) AND created_at >= ?
     ORDER BY created_at DESC LIMIT 20`,
    [...KEYWORDS.map(k => `%${k}%`), since]
  );
}

// Tier 2: Payment failures (billing only)
async function getPaymentFailures(since: string) {
  return queryAll(
    `SELECT metadata, created_at FROM analytics_events
     WHERE event = 'payment_failed' AND created_at >= ?
     ORDER BY created_at DESC LIMIT 20`,
    [since]
  );
}

// Tier 3: Push health (push only)
async function getPushHealth(since: string) {
  const rows = await queryAll(
    `SELECT event, COUNT(*) as count FROM analytics_events
     WHERE event IN ('push_sent', 'push_clicked', 'push_dismissed') AND created_at >= ?
     GROUP BY event`,
    [since]
  );
  const counts: Record<string, number> = {};
  for (const r of rows) counts[r.event as string] = r.count as number;
  const sent = counts["push_sent"] || 0;
  return {
    sent,
    clicked: counts["push_clicked"] || 0,
    ctr: sent > 0 ? Math.round(((counts["push_clicked"] || 0) / sent) * 100) : null,
  };
}
```

---

## Phase 3: Add env secret

Generate: `openssl rand -hex 16`

Add to `.env.local`:
```
INTEL_DIGEST_SECRET=<generated value>
```

> Add `.env.local` to `.gitignore` if not already. Never commit this value.

Add to production — detect platform from Phase 0 findings:

- **Vercel:** `echo "INTEL_DIGEST_SECRET=<value>" | /usr/local/bin/node /opt/homebrew/lib/node_modules/vercel/dist/vc.js env add INTEL_DIGEST_SECRET production --cwd /path/to/project`
- **Cloudflare Workers/Pages:** `wrangler secret put INTEL_DIGEST_SECRET` (prompts for value interactively)
- **Fly.io:** `fly secrets set INTEL_DIGEST_SECRET=<value> --app <app-name>`
- **Railway:** Dashboard → project → Variables tab
- **VPS / self-hosted:** Add to `.env` on server, restart process
- **Unknown host:** Tell the user — "I couldn't detect your platform from config files. Where is this deployed? I'll give you the exact command."

---

## Phase 4: Admin page

> **Single project:** Add to the app's existing `/admin` page, or create one. This is the best home for on-demand intel viewing.
>
> **Multiple projects:** Don't add separate admin pages to each project — it becomes a maintenance burden and you'll forget to check half of them. Flag this to the user: "Once you have 2+ projects, consider a centralized dashboard — a separate lightweight app or even a static HTML page that queries all intel endpoints and shows them together. For now, the per-project admin page works."

**Check first** — look for `src/app/admin/`, `src/app/app/admin/`, or any "admin" route. If found, add a section to it. If not, create one.

The admin page should call the intel-digest via a server action or API route — don't expose the secret client-side. The cleanest pattern is a server component that fetches the endpoint internally, or a thin API proxy that checks session auth before forwarding the request.

Minimal approach — server component reading the endpoint directly:
```typescript
// src/app/admin/intel/page.tsx  (Server Component)
import { cookies } from "next/headers";

export default async function IntelPage({
  searchParams,
}: {
  searchParams: { period?: string };
}) {
  // Gate behind your app's existing auth check here
  const mins = searchParams.period === "24h" ? 1440 : searchParams.period === "7d" ? 10080 : 60;
  const since = new Date(Date.now() - mins * 60000).toISOString();

  const res = await fetch(
    `${process.env.NEXT_PUBLIC_APP_URL}/api/admin/intel-digest?secret=${process.env.INTEL_DIGEST_SECRET}&since=${since}`,
    { cache: "no-store" }
  );
  const data = await res.json();

  return (
    <div style={{ fontFamily: "monospace", padding: 24, maxWidth: 900 }}>
      <h1>Intel — {searchParams.period ?? "1h"}</h1>
      <div style={{ marginBottom: 16 }}>
        {["1h", "24h", "7d"].map(p => (
          <a key={p} href={`?period=${p}`} style={{ marginRight: 12 }}>{p}</a>
        ))}
      </div>
      <pre style={{ background: "#f5f5f5", padding: 16, borderRadius: 8, overflow: "auto", fontSize: 12 }}>
        {JSON.stringify(data, null, 2)}
      </pre>
    </div>
  );
}
```

---

## Phase 5: Set up automation

> The endpoint is useless if nothing calls it. Pick the option that fits your current setup. You can always upgrade later.

### Option A — Manual daily check (zero setup)

Bookmark your admin page: `https://[your-domain]/admin/intel`

Or run from terminal:
```bash
# With jq:
curl "https://[your-domain]/api/admin/intel-digest?secret=[SECRET]" | jq .

# Without jq:
curl "https://[your-domain]/api/admin/intel-digest?secret=[SECRET]" | python3 -m json.tool

# Or just open in browser — paste the URL with your secret appended
```

This is the right choice at zero users. Upgrade when you have real activity.

### Option B — Hosting platform cron (no extra tools)

**Vercel** — add to `vercel.json`:
```json
{
  "crons": [{ "path": "/api/cron/intel-check", "schedule": "0 8 * * *" }]
}
```

Create `src/app/api/cron/intel-check/route.ts`:
```typescript
export async function GET() {
  const res = await fetch(
    `${process.env.NEXT_PUBLIC_APP_URL}/api/admin/intel-digest?secret=${process.env.INTEL_DIGEST_SECRET}`
  );
  const data = await res.json();
  // Results visible in Vercel function logs
  console.log("[DAILY_INTEL]", JSON.stringify(data, null, 2));
  // Optionally POST a summary to Telegram, Slack, or email here
  return Response.json({ ok: true });
}
```

**Cloudflare Workers** — add to `wrangler.toml`:
```toml
[triggers]
crons = ["0 8 * * *"]
```
Handle the `scheduled` event in your worker.

**Railway / Fly.io** — add a cron job in the platform dashboard pointing to `/api/cron/intel-check`.

### Option C — GitHub Actions (free, works on any host)

Create `.github/workflows/intel-check.yml`:
```yaml
name: Daily intel check
on:
  schedule:
    - cron: '0 8 * * *'
  workflow_dispatch:
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Fetch intel digest
        run: |
          curl -s "${{ secrets.APP_URL }}/api/admin/intel-digest?secret=${{ secrets.INTEL_DIGEST_SECRET }}" \
            | python3 -m json.tool
```

Add `APP_URL` and `INTEL_DIGEST_SECRET` as GitHub repository secrets (Settings → Secrets → Actions). Results appear in the Actions run log. Add `workflow_dispatch` lets you trigger manually from the GitHub UI.

### Option D — MetaBrain + Hermes (full pipeline)

Findings are automatically triaged with AI, written to `TODO.md` + `approved-tasks.md`, and sent to Telegram. Requires MetaBrain vault, Hermes running, and Telegram bot configured.

Wire into sweep config:
```json
// MetaBrain 3/🐙 Shippa/ops/scripts/projects-intel-config.json
{
  "name": "[Project Name]",
  "slug": "[slug]",
  "intelUrl": "https://[prod-domain]/api/admin/intel-digest",
  "authType": "query",
  "authKey": "[INTEL_DIGEST_SECRET value]",
  "projectDir": "📱 Projects/[emoji] [Project Name]",
  "farcasterSearchTerm": "[search term]",
  "cursorFile": ".[slug]-intel-cursor.json"
}
```

Wire MetaBrain:
- `TODO.md` — convert pointer file to real, ensure `## Active` section exists (sweep appends after this anchor)
- `approved-tasks.md` — create if missing: Pending Approval / Approved / Completed sections

---

## Phase 6: Verify

```bash
# With jq:
curl "https://[prod-domain]/api/admin/intel-digest?secret=[SECRET]" | jq '{keys: keys}'

# Without jq:
curl "https://[prod-domain]/api/admin/intel-digest?secret=[SECRET]" | python3 -m json.tool

# Or paste the URL in your browser
```

Healthy response: `since`, `generatedAt`, plus all your signal keys with data.

A 500 means a broken query — usually a table that doesn't exist. Check which table is referenced but missing from schema and add it.

## Phase 7: Commit and push both repos

---

## REQUIRED: End-of-Wire Summary

After completing wire mode, always output this in plain language. No tier numbers.

```
INTEL SWEEP COMPLETE: [project name]
══════════════════════════════════════════

✅ DONE:
- Added analytics_events table to schema (src/lib/db/schema.ts)
- Added client error endpoint (src/app/api/client-error/route.ts)
- Mounted useErrorReporter hook in page.tsx
- Added intel-digest endpoint with: user counts, client errors, churn signals, [etc.]
- Created admin intel page (src/app/admin/intel/page.tsx)
- Added INTEL_DIGEST_SECRET to .env.local
- Set up GitHub Actions daily cron (.github/workflows/intel-check.yml)

⏭ SKIPPED:
- Payment tracking — no paid plans yet
- Feature wishes / chat complaints — no chat feature
- Habit dropoff — no recurring features in this app
- Push notification health — no push implemented
- [etc. in plain language]

⚠ NEEDS YOUR INPUT:
- INTEL_DIGEST_SECRET needs to be added to [Vercel dashboard / Railway / etc.] manually — CLI failed or platform requires dashboard entry
- Unclear if Venice API failures are intentional fire-and-forget or a gap — check with the team

📋 MANUAL STEPS:
- Deploy to production to pick up schema changes and new endpoint
- Add INTEL_DIGEST_SECRET to hosting platform
- Add APP_URL + INTEL_DIGEST_SECRET as GitHub secrets (if using GitHub Actions)
- Visit /admin/intel to confirm data shows up

💡 WHEN YOU SCALE UP:
- Add Sentry for real error tracking (stack traces, session replays, source maps)
- If you reach multiple projects: set up a centralized dashboard instead of checking each separately
- Upgrade from manual check / GitHub Actions to MetaBrain + Hermes for real-time triage
══════════════════════════════════════════
```

---

# What to do with findings

When the endpoint or admin page shows something, triage in this order:

**Crashes (client errors):** Fix immediately if count > 1 or it affects a core flow. One-off errors from browser extensions or unrelated third-party scripts are usually noise — look for patterns across multiple users or sessions.

**Churn count high:** First check if `subscription_status` is actually set — an empty churn list may just mean no status column, not that everyone is active. If real churn, look at last events to understand what users were doing before they went quiet.

**Feature wishes:** Directional, not binding. Three or more different users asking for the same thing in different words = worth building. One request = interesting but not yet validated.

**Chat complaints:** Read the actual messages — "it doesn't work" with no context only tells you something is broken. Check the timestamp and correlate with recent deploys or changes.

**Low DAU:** At zero users, expected. At 10+ users, if DAU is below 30% of total, fix onboarding before adding new features.

**Triage order:** Crashes → churn signals → chat complaints → feature wishes → everything else.

---

# On External Observability

**Detect platform first (same files as Step 2), check what's installed, then recommend. Don't assume.**

## Step 1: Check what's already installed

Grep `package.json` before recommending anything:
- `@sentry/nextjs` / `@sentry/cloudflare` → Sentry installed — skip `client_errors`, use Sentry API in digest instead
- `@vercel/analytics` → real user metrics already covered — skip Umami
- `@vercel/speed-insights` → Core Web Vitals covered
- `posthog-js` / `@posthog/node` → behavioral analytics present — audit before building custom event tables
- `@umami-js/tracker` or Umami script tag → Umami already set up — add `umamiWebsiteId` to intel config

## Step 2: Umami Analytics (default recommendation)

**Umami is the default analytics recommendation** — open source (MIT), privacy-friendly, no cookies, lightweight script, clean REST API, and has a **free cloud tier** covering 3 sites + 10k events/month. Works on any platform.

The intel sweep pulls daily visitors, trend vs yesterday, and bounce rate per project. Umami's API returns the `change` field (delta vs previous period) natively — no second API call needed.

### Setup (5 min)

1. Sign up at **app.umami.is** — free tier: 3 websites, 10k events/month
2. Add each project as a website, get the UUID for each
3. Add tracking script to each app's layout:
   ```html
   <!-- Next.js: in app/layout.tsx -->
   <script defer src="https://cloud.umami.is/script.js"
     data-website-id="your-uuid-here"></script>
   ```
4. Generate an API key: Settings → API Keys → Create
5. Add to `~/.config/env/global.env`:
   ```
   UMAMI_URL=https://app.umami.is
   UMAMI_API_KEY=your-key-here
   ```
6. Add `umamiWebsiteId` (the UUID) to each project in `projects-intel-config.json`:
   ```json
   { "umamiWebsiteId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890" }
   ```

The intel sweep will then include in every Telegram message (once per hour):
```
AI The Game
📊 142 visitors (+23% vs yesterday) · 34% bounce
🐛 1 new bug
```

### What Umami adds to the sweep
- **Daily visitors** — real traffic number, correlates with bug/churn signals
- **Trend vs yesterday** — catches sudden drops automatically
- **Bounce rate** — high bounce = landing page or UX problem
- **Zero resource cost** — cloud free tier, no Docker, no RAM tax

### Analytics sweep cadence
Analytics send once per hour (`:00` sweep only). Bug/mention notifications fire immediately when new. This means you get a traffic pulse every hour without noise from 15-min repeats of the same stale stats.

### Self-hosting Umami (optional)
If you want everything local later: Umami runs on Node.js + PostgreSQL, ~200-300MB RAM total. No ClickHouse, no Docker required (just `npm start`).
```bash
git clone https://github.com/umami-software/umami
cd umami && npm install && npm run build
# set DATABASE_URL=postgresql://... in .env
npm start
# then set UMAMI_URL=http://localhost:3000 in global.env
```

### Analytics tool comparison
| Tool | Free tier | Self-host weight | API | Notes |
|------|-----------|-----------------|-----|-------|
| **Umami** ✓ | 3 sites, 10k events/mo | Light (Node + Postgres) | ✓ | **Recommended** |
| Plausible | None ($9/mo) | Heavy (ClickHouse) | ✓ | More polished UI |
| Vercel Analytics | Yes (Vercel only) | N/A (cloud only) | Limited | Skip if using Umami |
| PostHog | 1M events/mo | Heavy | ✓ | Use for session replay / funnels |
| Cloudflare Analytics | Free (CF only) | N/A | ✗ | No API — can't feed sweep |

**Skip Umami if:** the project is already on Vercel Analytics (they overlap). **Use PostHog instead if:** you need session replay, funnel analysis, or feature flags.

**Umami is web/PWA only** — the `<script>` tag approach doesn't work in native mobile apps (React Native, iOS, Android). If the project has a native mobile app, analytics needs a different path:

- **Expo/React Native web export** (`expo export --platform web`): Umami works on the web version. The native app needs a separate solution (e.g. Expo's built-in analytics, Mixpanel RN SDK, or custom event endpoint).
- **Separate web + native frontends** (most common for Next.js apps): Umami covers the web app. Wire a `POST /api/analytics/event` endpoint in your backend for native app events — same intel-digest can aggregate both.
- **PostHog** has a React Native SDK if you want one tool for both surfaces.

For Rhea specifically: it's currently Next.js/Vercel (web-only), so Umami works. If a native app is added later, keep Umami for web and add a custom event endpoint for native — the intel-digest aggregates both.

## Step 3: Platform-specific recommendations

### Vercel (serverless)
No persistent process — Grafana/Prometheus add nothing here.
- **Sentry** (`@sentry/nextjs`) — add before you have real users. Far better than custom `client_errors`: stack traces, session replays, source maps, release tracking.
- **Vercel Analytics** (`@vercel/analytics`) — real user metrics, Web Vitals, geography. Free tier.
- **Vercel Speed Insights** (`@vercel/speed-insights`) — Core Web Vitals per route.
- **Vercel function logs** — already in dashboard, 7-day retention, no setup.
- **Better Stack / Logtail** — if you need logs beyond 7 days.

### Cloudflare Workers / Pages (serverless)
Same serverless model — no persistent infra to monitor.
- **Sentry** (`@sentry/cloudflare`) — same value, Cloudflare-specific package.
- **Cloudflare Analytics** — built into dashboard, no setup needed.
- **Cloudflare Workers Observability** (beta) — distributed tracing. Worth enabling.
- **No Vercel packages** — `@vercel/analytics` and `@vercel/speed-insights` don't work here.
- **Logpush** — Cloudflare's log export to R2, S3, or Datadog.
- **Umami** — add if you want the intel sweep traffic pulse (Cloudflare Analytics doesn't have a REST API).

### Fly.io / Railway (persistent containers)
Persistent process — infrastructure monitoring now meaningful.
- **Sentry** — always recommended.
- **Umami** — recommended for intel sweep traffic pulse (self-host alongside, or use cloud free tier).
- **Grafana + Prometheus** — `prom-client` (Node) exposes metrics, Prometheus scrapes, Grafana dashboards. Good for request latency, DB pool, memory.
- **Loki** — log aggregation via Grafana stack.
- **Uptime monitoring** — Grafana Synthetic Monitoring or Better Stack. Your infra can go down; Vercel/Cloudflare handles this for you, here you don't.

### VPS / self-hosted
Everything in the Fly.io/Railway column, plus:
- **Node Exporter** — OS-level metrics (CPU, disk, memory) to Prometheus.
- **Alertmanager** — attach to Prometheus for threshold-based paging.

---

# Reference: What each existing project captures

| Signal | AI The Game | Roadmapr | Rhea |
|--------|------------|---------|------|
| User counts / DAU | ✓ activeToday, humans/bots | ✗ | ✓ total, onboarded, active7d (admin page) |
| New signups | ✗ | ✗ | ✗ |
| Client errors | ✓ client_errors | ✓ client_errors | ✓ client_errors |
| Feature signals | ✓ Suggestion model | ✓ features table | ✓ feature_signals |
| Chat complaints | ✓ FeedEntry keyword | ✗ (no chat) | ✓ chat_messages keyword |
| AI quality signals | ✗ | ✗ | ✗ |
| Frustration / rage quit | ✓ death churn, burst analysis | ✗ | ✗ |
| Chat topics | ✗ | ✗ | ✓ (admin page only, not in digest) |
| Emotional distribution | ✗ | ✗ | ✓ (admin page only, not in digest) |
| Prompt CTR | ✗ | ✗ | ✓ (admin page only, not in digest) |
| Product intelligence | ✗ | ✗ | ✓ shopping/wishlist (admin page only) |
| Onboarding funnel | ✗ | ✗ | ✓ (admin page only, not in digest) |
| User feedback / PMF | ✓ endgame suggestions | ✓ votes | ✓ PMF survey |
| Churn signals | ✓ rich (events, msgs, notifs) | ✗ | ✓ silent check |
| Payment failures | ✗ (no billing) | ✗ (no billing) | ✗ (Stripe present, not logged) |
| Trial abandonments | ✗ | ✗ | ✓ missed check-ins |
| Habit dropoff | ✗ | ✗ | ✓ habit_checks |
| Push health | ✗ | ✗ | ✗ (push exists, not tracked) |
| Anti-abuse | ✓ composite bot score | ✗ | ✗ |
| Third-party failures | ✗ | ✗ | ✗ |
| Search dead ends | ✗ | ✗ | ✗ (vault search exists) |

**Note for Rhea:** Chat topics, emotional distribution, prompt CTR, product intelligence, and onboarding funnel are all tracked in the admin analytics page but not pulled into the intel-digest. These should be added to the digest so the sweep can surface them automatically.

---

# How the sweep writes to MetaBrain (Option D only)

1. **TODO.md** — bugs and UX issues appended after `## Active` anchor. Deduped by normalized title. Tagged `*(auto-intel YYYY-MM-DD)*`.
2. **approved-tasks.md** — all actionable items go to `## Pending Approval`. Move to `## Approved` to trigger implementation in next Claude Code session.
3. **🔔 Notifications/intel-sweep-YYYY-MM-DD.md** — one file per day, new `## HH:MM sweep` block appended per run. First line after frontmatter = LifeOS notification preview.
4. **Telegram** — consolidated summary across all projects, only sent when there are findings.
