# Research Report: Supabase EU (`eu-central-1`) Constraints, GDPR Self-Service Account Deletion, Auth MVP Realities, and Rate Limiting Architecture

- **Ticket:** STR-7 (Wayfinder Research)
- **Project:** Strata (Next.js App Router + TypeScript on Vercel + Supabase EU `eu-central-1`, MIT OSS)
- **Date:** 2026
- **Source Policy:** All limits, API behaviors, and architectural claims are verified against primary documentation from Supabase, PostgreSQL, Upstash, and Vercel.

---

## Executive Summary

1. **Supabase Free Plan in `eu-central-1` (Frankfurt):** Fully supported on the Free plan ($0/mo) with 500 MB database size (~440–460 MB usable after Postgres overhead), 50,000 Auth MAU, 5 GB uncached egress + 5 GB cached Storage CDN egress, 1 GB file storage (50 MB max file), 500K Edge Function invocations, and 2 active projects. Critical operational constraints: **automatic pausing after 7 days of low DB activity** (restorable up to 1 year), **no automated backups**, **Nano shared compute (0.5 GB RAM, 60 direct / 200 Supavisor pooler connections)**, and **1-day log retention**. Pin both Supabase (`eu-central-1` specific region, not general "Europe") and Vercel Functions (`fra1`, overriding Vercel's `iad1` US East default) to Frankfurt.
2. **GDPR Self-Service Account Deletion:** Client-side `supabase.auth.signOut()` only revokes sessions; the `auth` schema is not exposed via PostgREST. The official pattern is a server-side Next.js Route Handler / Server Action that verifies the caller via `@supabase/ssr` (`supabase.auth.getUser()`), deletes any user-owned Storage objects first (otherwise deletion fails), and calls `supabaseAdmin.auth.admin.deleteUser(user.id)` (default `shouldSoftDelete: false`) using Supabase's new **secret key (`sb_secret_...`)** — legacy `anon` and `service_role` keys are scheduled for **deprecation in early 2027**. Under PostgreSQL RLS rules, `ON DELETE CASCADE` foreign keys referencing `auth.users(id)` bypass RLS and cleanly remove all child rows in RLS-protected `public.*` tables.
3. **Auth Providers for MVP:** Launch with **GitHub OAuth + Google OAuth** (neither depends on Supabase's built-in SMTP). Supabase's built-in SMTP is **unusable for external users**: it enforces a **2 emails/hour** project-wide cap *and* **blocks all recipients outside the Supabase organization's Team members** (`email_address_not_authorized`). Magic Link / Email OTP requires custom SMTP (e.g., Resend, AWS SES) or a Send Email Auth Hook.
4. **Rate Limiting & Quotas on Vercel:** Separate **durable user quotas** (e.g., daily/monthly AI evaluation budgets) from **IP burst/abuse protection**. For Strata's MVP (SWE 2 / SWE 2.1), use **Postgres/Supabase-native atomic SQL RPC + RLS table** (`ON DELETE CASCADE`) for per-user evaluation quotas ($0 extra vendor, zero local-dev friction for OSS contributors, GDPR-cascading) paired with **Vercel WAF Rate Limiting** (available on Hobby, up to 3 custom rules) for edge IP burst shielding. Add **Upstash Redis (`@upstash/ratelimit` in AWS `eu-central-1`, 500K free commands/mo)** behind a thin interface only if Strata introduces high-RPS unauthenticated APIs or strict sub-minute sliding-window burst limits.

---

## 1. Supabase Free Plan Constraints in `eu-central-1`

### 1.1 Region Availability & EU Data Residency

- **Frankfurt (`eu-central-1`) is available on the Free plan** alongside 16 other AWS regions (`eu-west-1` Ireland, `eu-west-3` Paris, `eu-north-1` Stockholm, etc.).[^sb-regions][^sb-regions-doc]
- **Choose the specific region, not the general grouping:** Supabase's general "Europe" grouping can deploy to London (`eu-west-2`, UK) or Zurich (`eu-central-2`, Switzerland). Neither is an EU member state (though both hold GDPR adequacy decisions). Always select **Central EU (Frankfurt) `eu-central-1`** explicitly. Once selected, a project's region **cannot be changed** without migrating to a new project.[^sb-regions-doc][^sb-gdpr]
- **What stays in `eu-central-1` vs. global:**
  - **Pinned to `eu-central-1`:** Primary Postgres database, Auth service, and Storage objects at origin.[^sb-regions]
  - **Not pinned by default:** Storage Smart CDN cache (global via Cloudflare) and Supabase Edge Functions (run globally at the edge nearest the caller unless regional invocation is explicitly pinned).[^sb-regions]
- **Vercel Co-Location Requirement (`fra1`):** Vercel Functions default to Washington, D.C. (`iad1`) on all new projects.[^vercel-regions] For Strata, pin Vercel Functions to **`fra1` (Frankfurt, `eu-central-1`)** in `vercel.json` (`"regions": ["fra1"]`) or Project Settings so serverless compute runs in the same region as Supabase (single-digit ms RTT instead of ~90–120 ms transatlantic round trips per query).[^vercel-region-cfg][^vercel-regions]

### 1.2 Free Plan Quotas & Hard Limits

All organization-level quotas apply across all active projects in a Free organization (limit: **2 active Free projects** across all organizations where a user is Owner or Admin; paused projects do not count).[^sb-billing][^sb-billing-faq]

| Resource | Free Plan Limit | Pro Plan ($25/mo base[^pro-note]) | Operational Caveat / Enforcement |
| --- | --- | --- | --- |
| **Compute** | Nano (Shared CPU, up to 500 MB RAM) | Micro included ($10 credit; Shared CPU, 1 GB RAM) | Shared CPU; Nano cannot be launched on paid orgs.[^sb-compute] |
| **Database Size** | **500 MB** / project (~40–60 MB preoccupied by Postgres defaults/extensions) | 8 GB disk included ($0.125/GB overage) | Fixed **2 GB disk** (no autoscaling). Enters **read-only mode at 95% disk usage**; Postgres shuts down if disk fills. Quota overages trigger Fair Use Policy grace period then restrictions/read-only.[^sb-db-size][^sb-billing-faq] |
| **API Requests** | Unlimited | Unlimited | Still subject to compute, egress, and connection limits.[^sb-pricing] |
| **Egress (Uncached)** | **5 GB** / month (Unified across DB/PostgREST, Supavisor, Auth, Storage, Functions, Realtime) | 250 GB included ($0.09/GB overage) | Org-wide monthly quota; resets next billing cycle.[^sb-egress] |
| **Cached Egress** | **5 GB** / month | 250 GB included ($0.03/GB overage) | Applies **only** to Storage Smart CDN cache hits.[^sb-egress] |
| **Auth MAU** | **50,000 MAU** / month (+ 50,000 Third-Party MAU) | 100,000 MAU ($0.00325/MAU) | Distinct users signing in or refreshing a token per billing cycle (includes social sign-in). SAML SSO unavailable on Free; max **3 custom OAuth/OIDC** providers on Free.[^sb-mau][^sb-billing][^sb-custom-oauth] |
| **File Storage** | **1 GB** total; **50 MB** max file upload | 100 GB; up to 500 GB max file | Image transformations unavailable on Free.[^sb-storage-limits][^sb-billing] |
| **Edge Functions** | **500,000 invocations** / mo; **100 functions** max; 256 MB RAM; **150s** wall-clock/idle timeout; **2s** CPU time | 2M invocations ($2/M); 1,000 functions; 400s wall-clock | 20 MB CLI bundle (5 MB server bundle). Outbound SMTP ports `25` and `587` blocked. Max 30 recursive calls/60s/trace.[^sb-fn-limits][^sb-fn-pricing] |
| **Realtime** | **200 concurrent connections**; **2M messages** / mo; 100 msg/s | 500 connections; 5M messages | 256 KB broadcast payload limit on Free.[^sb-rt-limits][^sb-rt-pricing] |
| **Automated Backups** | **None** | Daily backups (7-day retention) | Free tier requires manual CLI exports (`supabase db dump`).[^sb-backups][^sb-free-backups] |
| **Log Retention** | **1 day** API/DB logs (1 GB ingest); **24 hours** Auth Audit Logs | 7 days (20 GB ingest) | Log Drains unavailable on Free ($60/drain/mo on Pro+).[^sb-pricing] |
| **Custom Domain** | Unavailable | $10/domain/month add-on | Affects Google OAuth consent screen URL display (see §3.2).[^sb-pricing] |

[^pro-note]: Pro plan ($25/mo) includes $10/month in compute credits covering one Micro instance; each additional Micro project adds ~$10/mo.[^sb-pricing]

### 1.3 Project Pausing Policy (7-Day Inactivity)

- **Trigger:** Free projects with low user database activity over a **7-day window** are automatically paused to reclaim compute resources. Paid plans (Pro and above) are never paused.[^sb-pausing]
- **Notifications:** Supabase emails the project owner ~1 week before pausing and again once paused.[^sb-pausing]
- **Restore window:** Paused projects retain their data and configuration and can be restored from Supabase Studio for up to **1 year** after pausing[^sb-pausing] (note: current official docs state a 1-year restore window, superseding the earlier June 2024 90-day changelog announcement[^sb-pausing-changelog]).
- **Mitigation for OSS / Early Demo:** Regular real traffic (typically a few DB queries per day) usually prevents pausing, though Supabase explicitly notes this is not guaranteed and recommends upgrading to Pro for any user-facing production service.[^sb-pausing-faq] Note that automated synthetic keep-alive pings are brittle; if Strata reaches continuous external usage, upgrading to Pro ($25/mo) eliminates pausing and adds 7-day automated daily backups.

### 1.4 Connection Limits & Supavisor Transaction Mode with Next.js on Vercel

| Connection Type | Nano (Free) Default Limit | Protocol / Network | Next.js on Vercel Suitability |
| --- | --- | --- | --- |
| **PostgREST Data API (`@supabase/supabase-js`, `@supabase/ssr`)** | Built-in pooler (thousands of concurrent HTTPS requests) | HTTPS (IPv4 & IPv6) | **Recommended primary path.** Zero TCP pool exhaustion in serverless functions; enforces RLS natively.[^sb-serverless] |
| **Shared Pooler — Supavisor Transaction Mode (port `6543`)** | **200** client connections (fixed by compute size) | IPv4-compatible | **Required if using a Postgres driver/ORM** (Drizzle, Prisma, `postgres.js`) from Vercel Functions.[^sb-connect][^sb-pooling][^sb-max-conn] |
| **Shared Pooler — Supavisor Session Mode (port `5432`)** | Shares pooler ceiling | IPv4-compatible | Only for persistent IPv4 servers or GUI/BI tools; holds a backend Postgres slot for the whole session.[^sb-supavisor-faq] |
| **Direct Postgres Connection (port `5432`)** | **60** direct connections (`max_connections`) | **IPv6-only** (IPv4 requires paid add-on) | **Do not use from Vercel Functions** (short-lived serverless instances exhaust 60 slots rapidly and Vercel outbound is IPv4-first). Use only for migrations/`pg_dump`.[^sb-connect][^sb-pooling] |

**Mandatory Supavisor Transaction Mode Gotchas (if using Drizzle/Prisma/SQL driver):**
1. **Disable prepared statements** — Supavisor transaction mode does not support prepared statements (e.g., set `prepare: false` in `postgres.js` or `?pgbouncer=true` in Prisma).[^sb-connect]
2. **No query pipelining or session state** — `SET`, `LISTEN/NOTIFY`, advisory session locks, and cross-transaction temporary tables do not persist across pooled transactions.[^sb-connect][^sb-accessing-pg]
3. **Pool size budget:** Supavisor's configured `pool_size` applies **per unique `(role, database, mode)` combination** against your 60 direct `max_connections`. Supabase recommends keeping pool size ≤40% of `max_connections` when heavily using PostgREST, leaving headroom for Auth and system utilities.[^sb-conn-mgmt][^sb-supavisor-faq]

---

## 2. Official Pattern for GDPR Self-Service Account Deletion

### 2.1 Why Client-Side Calls Cannot Delete `auth.users`

- **`supabase.auth.signOut()` does not delete the account:** It only clears local session storage/cookies and revokes refresh tokens (default `global` scope revokes all devices' refresh tokens; `local` revokes only the current device).[^sb-signout]
- **`auth` schema is not exposed via PostgREST:** For security, Supabase does not expose `auth.users` on the auto-generated Data API, and there is no self-service `supabase.auth.deleteUser()` method callable with a publishable/`anon` key.[^sb-user-mgmt]
- **Deleting only `public.*` rows is insufficient:** Leaving the `auth.users` row intact allows the user to keep authenticating and refreshing sessions; a temporary ban also fails to revoke active sessions.[^sb-user-mgmt]

### 2.2 API Keys Transition: `sb_publishable_...` / `sb_secret_...` vs. Legacy Keys

> **Critical Deprecation Notice:** Supabase is **deprecating legacy JWT-based `anon` and `service_role` keys in early 2027**.[^sb-api-keys] New projects like Strata should exclusively adopt the new opaque API keys from day one:

| Role / Context | New Key (Recommended) | Legacy Key (Deprecated Early 2027) | Postgres Role | RLS Behavior |
| --- | --- | --- | --- | --- |
| Browser / Client / SSR user client | `sb_publishable_...` (`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`) | `anon` (long-lived HS256 JWT) | `anon` or `authenticated` (with user JWT) | **RLS enforced** |
| Server-only Admin / Route Handlers / Cron | `sb_secret_...` (`SUPABASE_SECRET_KEY`) | `service_role` (long-lived HS256 JWT) | `service_role` | **Bypasses RLS (`BYPASSRLS`)** |

**Security advantages of `sb_secret_...` over legacy `service_role`:**[^sb-api-keys]
- **Built-in browser misuse block:** Supabase inspects the `User-Agent` header and returns `HTTP 401 Unauthorized` if a secret key is mistakenly used in a browser.
- **Independent rotation & scoping:** You can mint separate named secret keys per backend component and rotate/revoke them without rotating the project's JWT signing secret.
- **Full `auth.admin.*` compatibility:** All `supabase.auth.admin.*` methods accept the secret key in `createClient(url, secretKey, ...)` (and `supabase start` locally prints `sb_publishable_...` and `sb_secret_...` keys).[^sb-api-keys][^sb-auth-admin]

### 2.3 Exact Server-Side Self-Service Deletion Pattern (Next.js App Router)

Supabase explicitly warns against passing a secret key into `@supabase/ssr`'s SSR cookie client.[^sb-kb-admin-ssr] Instead, use **two distinct clients** in a server-only Route Handler (`POST /api/account/delete` or `DELETE /api/account`) or Server Action:

1. **Authenticate the caller via user-scoped `@supabase/ssr` client** (`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` + request cookies) using **`await supabase.auth.getUser()`**:
   - Never accept `userId` from the request payload; derive `user.id` strictly from the verified session.
   - **Why `getUser()` instead of `getClaims()` here:** While `getClaims()` is faster for routine reads/middleware (it verifies asymmetric JWT signatures against cached `/.well-known/jwks.json`), it cannot detect if a session was already revoked server-side before JWT expiry.[^sb-getclaims][^sb-ssr-adv] For destructive actions like account deletion, `getUser()` contacts the Auth server to verify the user and session are currently active.[^sb-ssr-adv]
2. **Delete user-owned Storage objects first (if Storage is used):** Supabase blocks deleting an Auth user who owns any objects in `storage.objects`.[^sb-user-mgmt] Remove or reassign them before calling `deleteUser()`.
3. **Create an isolated admin client** with `@supabase/supabase-js` and `SUPABASE_SECRET_KEY`, disabling session persistence (`persistSession: false`, `autoRefreshToken: false`, `detectSessionInUrl: false`).[^sb-auth-admin][^sb-kb-admin-ssr]
4. **Hard-delete the user** via `await supabaseAdmin.auth.admin.deleteUser(user.id)` (`shouldSoftDelete` defaults to `false`).[^sb-deleteuser]
5. **Clear client auth cookies** by calling `await supabase.auth.signOut({ scope: 'local' })` on the SSR client so the response clears `sb-<project-ref>-auth-token*` cookies.[^sb-ssr-adv]

```ts
// app/api/account/delete/route.ts
import { NextResponse } from 'next/server'
import { createClient as createAdminClient } from '@supabase/supabase-js'
import { createServerSupabaseClient } from '@/lib/supabase/server' // @supabase/ssr using sb_publishable_...

export async function DELETE() {
  // 1. Verify active user against Supabase Auth server (never trust client-supplied userId)
  const supabase = await createServerSupabaseClient()
  const {
    data: { user },
    error: authError,
  } = await supabase.auth.getUser()

  if (authError || !user) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  // 2. Server-only admin client using sb_secret_... (never exported to client bundles)
  const supabaseAdmin = createAdminClient(
    process.env.SUPABASE_URL!,
    process.env.SUPABASE_SECRET_KEY!,
    {
      auth: {
        persistSession: false,
        autoRefreshToken: false,
        detectSessionInUrl: false,
      },
    }
  )

  // 3. (If Storage buckets are used) delete all objects owned by user.id first,
  //    otherwise auth.admin.deleteUser() fails due to storage.objects ownership constraint.

  // 4. Hard-delete auth.users row (shouldSoftDelete defaults to false)
  //    Cascades to auth.sessions, auth.refresh_tokens, auth.identities, and all public.* FK tables.
  const { error: deleteError } = await supabaseAdmin.auth.admin.deleteUser(user.id)
  if (deleteError) {
    return NextResponse.json({ error: 'Failed to delete account' }, { status: 500 })
  }

  // 5. Clear SSR auth cookies on the response
  await supabase.auth.signOut({ scope: 'local' })

  return NextResponse.json({ deleted: true }, { status: 200 })
}
```

### 2.4 How `ON DELETE CASCADE` Interacts with Row Level Security (RLS)

Every user-owned table in `public` should reference `auth.users(id)` (always the **primary key**, never non-PK unique columns on Supabase-managed schemas[^sb-user-mgmt]) with `ON DELETE CASCADE`:

```sql
create table public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  display_name text,
  created_at timestamptz not null default now()
);

alter table public.profiles enable row level security;

-- Example child table (e.g., Strata architecture diagrams / evaluations)
create table public.evaluations (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  prompt_id text not null,
  diagram_json jsonb not null,
  feedback_json jsonb,
  created_at timestamptz not null default now()
);

alter table public.evaluations enable row level security;
```

**Why cascading deletes succeed even with strict RLS enabled:**
- Per PostgreSQL official documentation (§5.10 *Row Security Policies*): *"Referential integrity checks, such as unique or primary key constraints and foreign key references, always bypass row security to ensure that data integrity is maintained."*[^pg-rls]
- Additionally, `auth.admin.deleteUser()` executes inside Supabase Auth's internal privileged database transaction (`supabase_auth_admin`), and PostgreSQL's internal RI cascade triggers bypass table RLS policies.
- **Result:** Even if `authenticated` has **no `DELETE` RLS policy** on `public.profiles`, `public.evaluations`, or `public.usage_quotas`, deleting the parent row in `auth.users` atomically deletes every cascading child row in those tables.
- **Schema design rule:** Audit every foreign key pointing directly or transitively to `auth.users(id)`. A single forgotten `ON DELETE RESTRICT` or `ON DELETE NO ACTION` (the PostgreSQL default!) on any table referencing `auth.users(id)` or `public.profiles(id)` will abort `auth.admin.deleteUser()` with a foreign-key constraint error.[^sb-cascade][^sb-kb-user-errors]

### 2.5 Critical Gotchas & GDPR Considerations

| Gotcha | Mechanism & Impact | Required Mitigation |
| --- | --- | --- |
| **Stateless Access JWT Window** | Deleting `auth.users` cascades to `auth.sessions` and `auth.refresh_tokens` (blocking new tokens), **but already-issued access JWTs remain valid until `exp`** (default 3600s / 1 hour).[^sb-user-mgmt][^sb-sessions] | (1) Lower JWT expiry in Auth settings (e.g., 5–15 minutes; Supabase advises ≥5 min[^sb-sessions]). (2) On sensitive/costly endpoints (LLM evaluation, account delete), call `getUser()` (hits Auth server) or validate `session_id` against `auth.sessions`.[^sb-user-mgmt][^sb-ssr-adv] |
| **Hard Delete vs. Soft Delete (`shouldSoftDelete`)** | `shouldSoftDelete: true` sets `deleted_at`, irreversibly hashes `email`/`phone`/`auth.identities.provider_id` with a random salt, and revokes refresh tokens[^gotrue-soft-delete] — **it does NOT delete the `auth.users` row, so `ON DELETE CASCADE` NEVER fires**, leaving all `public.*` user data orphaned. | **Always use hard delete (`shouldSoftDelete: false`, default)** for GDPR Art. 17 self-service erasure. |
| **Storage Object Ownership Block** | `deleteUser()` throws an error if the user owns any object in `storage.objects` (`owner_id` / deprecated `owner`).[^sb-user-mgmt][^sb-storage-owner] | Delete or reassign all objects owned by `user.id` via `supabaseAdmin.storage` before calling `deleteUser()`. |
| **Auth Audit Log PII (`auth.audit_log_entries`)** | In `supabase/auth` (`internal/api/admin.go`), `adminUserDelete` logs a `user_deleted` audit record containing `user_id`, `user_email`, and `user_phone` inside the deletion transaction.[^gotrue-admin] Platform log UI retains Auth Audit Logs for 24h on Free (7d Pro),[^sb-pricing] while `auth.audit_log_entries` table rows persist in Postgres unless pruned. | Document brief security/deletion audit retention under GDPR Art. 6(1)(f)/Art. 17(3) in Strata's privacy policy, and/or run a periodic cleanup (e.g., `DELETE FROM auth.audit_log_entries WHERE created_at < now() - interval '30 days'`) if strict DB-level PII purging is desired. |
| **Backups & Sub-Processors (DPA)** | Free tier has no automated backups; Pro retains daily backups for 7 days (deleted rows naturally age out).[^sb-backups] | Execute/reference Supabase's **Data Processing Addendum (DPA)**[^sb-dpa] and disclose sub-processors (Supabase EU `eu-central-1`, Vercel, LLM provider, and any SMTP/Redis vendor) in Strata's privacy notice.[^sb-gdpr] |

---

## 3. Supabase Auth Providers Setup Realities for MVP

### 3.1 GitHub OAuth (Recommended Primary MVP Provider)

- **Setup:** Register a GitHub OAuth App with Authorization Callback URL `https://<project-ref>.supabase.co/auth/v1/callback`, leave **Device Flow** unchecked, and paste Client ID + Client Secret into Supabase Dashboard (`Authentication > Sign In / Providers > GitHub`).[^sb-github-oauth]
- **Local Dev Gotcha:** Local Supabase CLI uses `http://localhost:54321/auth/v1/callback`.[^sb-github-oauth] Because a GitHub OAuth App only accepts a single callback URL, maintain two separate GitHub OAuth Apps (one for local dev, one for production).
- **Zero SMTP Dependency:** GitHub supplies a verified email during OAuth; sign-up and sign-in do not send confirmation emails via Supabase SMTP.
- **Fit for Strata:** Natural primary login for engineers/OSS contributors, fast setup (<5 min), no app review delay.

### 3.2 Google OAuth (Recommended Secondary MVP Provider)

- **Setup:** Create a Google Cloud project → configure Google Auth Platform Consent Screen (`External` audience) → add non-sensitive scopes (`openid`, `.../auth/userinfo.email`, `.../auth/userinfo.profile`) → create a Web Application OAuth Client ID with Authorized Redirect URI `https://<project-ref>.supabase.co/auth/v1/callback`.[^sb-google-oauth]
- **Consent Screen & Custom Domain Reality:**
  - Requesting only `openid`, `email`, and `profile` avoids sensitive/restricted scope security audits, though **Google Brand Verification** (displaying your app name and logo) takes a few business days.[^sb-google-oauth]
  - Without Supabase's **Custom Domain add-on ($10/mo per project, Pro plan+ only)**,[^sb-pricing] Google's consent screen displays `<project-ref>.supabase.co` as the destination domain (which Supabase recommends replacing with a custom domain in production for phishing resistance).[^sb-google-oauth] Acceptable for early Free-tier MVP, worth upgrading when moving to Pro.
- **Automatic Identity Linking:** If a user signs in with GitHub and later with Google using the same verified email address, Supabase Auth automatically links both identities to the same `auth.users` record.[^sb-identity-linking]
- **Zero SMTP Dependency:** Does not consume Supabase's built-in SMTP quota on standard sign-in.

### 3.3 Magic Link / Email OTP & Built-In SMTP Realities

Supabase's built-in email service is **strictly for non-production testing** and has **three hard limitations** that block external users:[^sb-smtp][^sb-rate-limits][^sb-test-auth]

1. **2 emails per hour project-wide** across all email-sending Auth endpoints (`/auth/v1/signup`, `/auth/v1/recover`, `/auth/v1/magiclink`, `/auth/v1/otp`, `/auth/v1/user`). Exceeding this returns `HTTP 429` (`over_email_send_rate_limit`).[^sb-rate-limits][^sb-test-auth]
2. **Team members only:** Without custom SMTP, Supabase Auth **refuses to send emails to any address not listed in your organization's Team tab**, returning `email_address_not_authorized`.[^sb-smtp][^sb-test-auth]
3. **No delivery or uptime SLA** (best-effort only).[^sb-smtp]

**To support Magic Link / Email OTP in production, you must configure one of:**
- **Custom SMTP** (`Authentication > Emails > SMTP Settings`, e.g., Resend, AWS SES, Postmark, Brevo): Removes the team-only restriction and raises the default rate limit to **30 emails/hour** (configurable in `Authentication > Rate Limits`).[^sb-prod-checklist][^sb-rate-limits]
- **Send Email Auth Hook:** Intercepts auth emails via an HTTP webhook/Edge Function to call an email provider API directly (also unlocks customizable rate limits).[^sb-email-hook][^sb-rate-limits]
- **Email Prefetching Gotcha:** Enterprise email scanners (e.g., Microsoft Defender Safe Links) automatically open `{{ .ConfirmationURL }}` magic links, consuming the single-use token before the user clicks it. Supabase recommends sending a **6-digit Email OTP (`{{ .Token }}`)** instead of or alongside clickable links.[^sb-email-templates]

**MVP Recommendation:** Ship MVP with **GitHub OAuth + Google OAuth** only. This avoids custom SMTP vendor setup, DNS/DKIM/SPF configuration, email deliverability ops, and extra required secrets for MIT OSS self-hosters. Add Email OTP later as an optional provider behind documented custom SMTP config.

---

## 4. Rate Limiting & Quota Architecture: Postgres/Supabase-Native vs. Upstash Redis on Vercel

### 4.1 Separate Two Different Problems First

| Problem Class | Example in Strata | Required Properties | Best-Fit Store |
| --- | --- | --- | --- |
| **Business Quotas** | 5 AI evaluations/day or 20/month per authenticated user; UI badge showing `3/5 remaining` | Strong durability, exact atomic enforcement, auditable per user, GDPR-cascading on delete, low write RPS | **Postgres / Supabase-native atomic RPC + RLS table** |
| **Burst / Abuse / IP Rate Limiting** | 15 req/min per IP on `/api/evaluate`, unauthenticated scraping/DDoS protection | Sub-10ms edge/serverless checks, ephemeral TTL keys, absorbs bot floods without hitting Postgres | **Vercel WAF** (coarse edge IP) + **Upstash Redis (`@upstash/ratelimit`)** (fine-grained app-level) |

### 4.2 Side-by-Side Comparison

| Dimension | Postgres / Supabase-Native (Atomic RPC + RLS Table) | Upstash Redis (`@upstash/ratelimit` + `@upstash/redis`) | Vercel WAF Rate Limiting (Complementary Edge Layer) |
| --- | --- | --- | --- |
| **Free Tier Quotas** | Included in Supabase Free (unlimited API requests, 500 MB DB, 5 GB egress).[^sb-pricing] | **$0/mo** (no credit card): **500,000 commands/mo**, 250 MB data, 10 GB bandwidth, 10K cmd/s, 1 DB.[^upstash-billing] | Included on **Vercel Hobby** (up to **3 custom rules**, Fixed Window).[^vercel-waf] |
| **EU Region (`eu-central-1`)** | Native (`eu-central-1` Frankfurt).[^sb-regions] | Supported on AWS **`eu-central-1` (Frankfurt)**.[^upstash-global] | Global edge; counters tracked **per-region** (not globally consistent).[^vercel-waf-rl] |
| **Serverless & Cold-Start Safety on Vercel** | **Safe via HTTPS PostgREST `.rpc()`** (zero TCP connections; built-in PostgREST pooler). Avoid direct TCP Postgres from Vercel.[^sb-serverless] | **Purpose-built HTTP/REST client** (zero TCP connections, works in Node & Edge Runtime). `ephemeralCache` caches blocked keys in-memory on warm instances (cold starts start empty).[^upstash-rl-overview][^upstash-rl-costs] | Runs at Vercel Edge **before** Vercel Function cold start (zero function invocation cost for blocked requests).[^vercel-waf-rl] |
| **Exact Command / Request Overhead** | 1 PostgREST HTTPS `.rpc()` round trip (~5–20 ms co-located `fra1` → `eu-central-1`). | Upstash internal 99th-pct same-region latency <1 ms read / <5 ms write + HTTP overhead (~5–15 ms). **Command counts per `limit()`:**[^upstash-rl-costs]<br>• Fixed Window: **2–3 cmds** (0 on blocked cache hit)<br>• Sliding Window: **4–5 cmds** (3 on blocked miss, 0 hit)<br>• Token Bucket: **4 cmds** (2 on blocked miss, 0 hit)<br>• Analytics adds **+1 cmd** (`ZINCRBY`) | Sub-ms at Edge CDN; does not consume DB or Redis quota. |
| **Throughput on Free Tier** | Ideal for low-to-moderate user action quotas (evaluations, exports). Poor under high-RPS bot floods (MVCC dead tuples, Nano 0.5 GB RAM/CPU pressure, unauthenticated IP keys could bloat 500 MB DB). | 500K cmds/mo ≈ **165K–250K** Fixed Window checks/mo or **100K–125K** Sliding Window checks/mo (more with warm cache hits). Exceeding 500K throws exceptions unless upgraded to PAYG ($0.20 / 100K cmds with budget cap).[^upstash-faq][^upstash-billing] | Coarse IP/path limiting; Pro regional rate is $0.65/1M allowed requests in `fra1` (Hobby has included usage caps).[^vercel-fra1] |
| **Inactivity / Pausing Risk** | Supabase Free pauses after **7 days** of low DB activity.[^sb-pausing] | Upstash Free DBs are **archived after ≥30 days** of inactivity (with warning emails).[^upstash-faq] | Always active while deployed. |
| **GDPR & Data Residency** | Single sub-processor (Supabase EU); `ON DELETE CASCADE` wipes user quota rows automatically. | GDPR-compliant with DPA & `eu-central-1`,[^upstash-compliance][^upstash-dpa] **but adds a second sub-processor** and requires manual key deletion/TTL expiry on account deletion. | Edge IP counters ephemeral; already under Vercel DPA. |
| **OSS Contributor & SWE 2 / 2.1 Simplicity** | **Highest simplicity:** `supabase start` runs everything locally with zero extra accounts, env vars, or cloud credentials. | Adds 2 env vars (`UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`), a second vendor account, and needs a local in-memory mock/fallback for `npm run dev`. | Configured in Vercel Dashboard (zero app code / zero local dev impact). |

### 4.3 Reference Implementation: Atomic Postgres Evaluation Quota (MVP)

This pattern is 100% atomic under concurrent requests (PostgreSQL row-level locking on `ON CONFLICT DO UPDATE`), safe over PostgREST HTTPS from Vercel Functions, readable by the user's UI via RLS, and automatically wiped by `ON DELETE CASCADE` on GDPR account deletion:

```sql
create table public.evaluation_quotas (
  user_id uuid not null references auth.users(id) on delete cascade,
  period_key text not null, -- e.g. '2026-04-19' (daily UTC) or '2026-04' (monthly UTC)
  used_count integer not null default 0 check (used_count >= 0),
  updated_at timestamptz not null default now(),
  primary key (user_id, period_key)
);

alter table public.evaluation_quotas enable row level security;

-- Revoke broad defaults; authenticated users can only read their own quota rows
revoke all on public.evaluation_quotas from anon, authenticated;
grant select on public.evaluation_quotas to authenticated;

create policy "Users can view their own evaluation quotas"
on public.evaluation_quotas for select
to authenticated
using ( (select auth.uid()) = user_id );

-- Atomic check-and-increment RPC called by authenticated session via supabase.rpc(...)
-- Runs as SECURITY DEFINER so authenticated users cannot directly UPDATE/reset used_count.
create or replace function public.consume_evaluation_quota(
  p_period_key text,
  p_limit integer
)
returns table (allowed boolean, used_count integer, remaining integer)
language plpgsql
security definer
set search_path = ''
as $$
declare
  v_user_id uuid := auth.uid();
  v_used integer;
begin
  if v_user_id is null then
    raise exception 'Not authenticated' using errcode = '42501';
  end if;

  insert into public.evaluation_quotas (user_id, period_key, used_count, updated_at)
  values (v_user_id, p_period_key, 1, now())
  on conflict (user_id, period_key) do update
    set used_count = public.evaluation_quotas.used_count + 1,
        updated_at = now()
    where public.evaluation_quotas.used_count < p_limit
  returning public.evaluation_quotas.used_count into v_used;

  if v_used is null then
    -- Conflict occurred and used_count >= p_limit (no row updated)
    select q.used_count into v_used
    from public.evaluation_quotas q
    where q.user_id = v_user_id and q.period_key = p_period_key;

    return query select false, coalesce(v_used, p_limit), 0;
  else
    return query select true, v_used, greatest(p_limit - v_used, 0);
  end if;
end;
$$;

revoke execute on function public.consume_evaluation_quota(text, integer) from public, anon;
grant execute on function public.consume_evaluation_quota(text, integer) to authenticated;
```

**Why this works cleanly for Strata's LLM evaluation endpoint:**
- Every AI evaluation takes 2–15+ seconds; a ~10 ms atomic Postgres RPC call is negligible overhead.
- If the upstream LLM provider errors out before delivering a result, a matching `refund_evaluation_quota` RPC (callable only by `service_role` / `sb_secret_...`) can decrement `used_count` safely (`GREATEST(used_count - 1, 0)`).
- Users cannot tamper with their quota because `authenticated` has `SELECT`-only table privilege and can only increment via the `SECURITY DEFINER` RPC (always remember `set search_path = ''` and schema-qualified identifiers[^sb-user-mgmt]).

### 4.4 Concrete Recommendation for Strata (SWE 2 / SWE 2.1 & OSS)

1. **MVP (SWE 2 / SWE 2.1):**
   - **Per-user evaluation quotas:** Implement in **Postgres/Supabase-native SQL RPC + RLS table** (zero extra vendor, zero extra secrets for OSS self-hosters, automatic GDPR cascade).
   - **Coarse IP burst protection:** Configure **1–2 Vercel WAF Rate Limiting rules** on `/api/evaluate` and `/api/account/delete` (e.g., Fixed Window per IP, available free on Hobby) so unauthenticated floods are rejected at the edge before hitting Vercel Functions or Nano Postgres.
   - **Region pinning:** Pin Supabase to **`eu-central-1`** and Vercel Functions to **`fra1`**.
2. **Post-MVP Evolution Path (when to add Upstash Redis):**
   - Wrap burst-limit checks behind a small `BurstRateLimiter` interface (defaulting to a no-op / Vercel-WAF-only mode when `UPSTASH_REDIS_REST_URL` is unset).
   - Enable **Upstash Redis (`@upstash/ratelimit` in AWS `eu-central-1`, Fixed Window for 2–3 cmds/req)** only if Strata introduces unauthenticated public API endpoints, high-frequency interactive endpoints (>5–10 writes/sec per user), or needs strict cross-region sliding-window burst limits beyond Vercel WAF's 3 Hobby rules.

---

## Primary Sources

[^sb-pricing]: Supabase Pricing — https://supabase.com/pricing
[^sb-regions]: Supabase Regions — https://supabase.com/regions
[^sb-regions-doc]: Supabase Docs: Available Regions — https://supabase.com/docs/guides/platform/regions
[^sb-gdpr]: Supabase Docs: GDPR Compliance and Supabase — https://supabase.com/docs/guides/security/gdpr-compliance
[^sb-dpa]: Supabase Data Processing Addendum — https://supabase.com/legal/customer-resources/data-processing-addendum
[^sb-billing]: Supabase Docs: About Billing on Supabase — https://supabase.com/docs/guides/platform/billing-on-supabase
[^sb-billing-faq]: Supabase Docs: Billing FAQ — https://supabase.com/docs/guides/platform/billing-faq
[^sb-compute]: Supabase Docs: Compute and Disk — https://supabase.com/docs/guides/platform/compute-and-disk
[^sb-db-size]: Supabase Docs: Understanding Database and Disk Size — https://supabase.com/docs/guides/platform/database-size
[^sb-egress]: Supabase Docs: Manage Egress Usage — https://supabase.com/docs/guides/platform/manage-your-usage/egress
[^sb-mau]: Supabase Docs: Manage Monthly Active Users Usage — https://supabase.com/docs/guides/platform/manage-your-usage/monthly-active-users
[^sb-custom-oauth]: Supabase Docs: Custom OAuth/OIDC Providers — https://supabase.com/docs/guides/auth/custom-oauth-providers
[^sb-storage-limits]: Supabase Docs: Storage Upload Limits — https://supabase.com/docs/guides/storage/uploads/file-limits
[^sb-fn-limits]: Supabase Docs: Edge Functions Limits — https://supabase.com/docs/guides/functions/limits
[^sb-fn-pricing]: Supabase Docs: Edge Functions Pricing — https://supabase.com/docs/guides/functions/pricing
[^sb-rt-limits]: Supabase Docs: Realtime Limits — https://supabase.com/docs/guides/realtime/limits
[^sb-rt-pricing]: Supabase Docs: Realtime Pricing — https://supabase.com/docs/guides/realtime/pricing
[^sb-backups]: Supabase Docs: Database Backups — https://supabase.com/docs/guides/platform/backups
[^sb-free-backups]: Supabase KB: Does Supabase automatically back up my database on the Free plan? — https://supabase.com/kb/faqs/platform/free-plan-backups
[^sb-pausing]: Supabase Docs: Project Pausing — https://supabase.com/docs/guides/platform/free-project-pausing
[^sb-pausing-changelog]: Supabase Changelog (June 2024): Paused Free Plan projects are restorable for 90 days — https://supabase.com/changelog/27497-paused-free-plan-projects-are-restorable-for-90-days
[^sb-pausing-faq]: Supabase KB: Do Supabase projects pause when they're inactive? — https://supabase.com/kb/faqs/platform/free-project-pausing
[^sb-serverless]: Supabase Docs: Serverless Drivers — https://supabase.com/docs/guides/database/connecting-to-postgres/serverless-drivers
[^sb-connect]: Supabase Docs: Connect to Your Database — https://supabase.com/docs/guides/database/connecting-to-postgres
[^sb-pooling]: Supabase Docs: Connection Pooling and Limits — https://supabase.com/docs/guides/database/connecting-to-postgres/pooling-and-limits
[^sb-max-conn]: Supabase KB: How to Change Max Database Connections — https://supabase.com/kb/troubleshooting/how-to-change-max-database-connections-_BQ8P5
[^sb-supavisor-faq]: Supabase KB: Supavisor FAQ — https://supabase.com/kb/troubleshooting/supavisor-faq-YyP5tI
[^sb-accessing-pg]: Supabase Docs: Accessing Postgres — https://supabase.com/docs/guides/self-hosting/accessing-postgres
[^sb-conn-mgmt]: Supabase Docs: Connection Management — https://supabase.com/docs/guides/database/connection-management
[^sb-signout]: Supabase Docs: Signing Out — https://supabase.com/docs/guides/auth/signout
[^sb-user-mgmt]: Supabase Docs: User Management — https://supabase.com/docs/guides/auth/managing-user-data
[^sb-api-keys]: Supabase Docs: API Keys — https://supabase.com/docs/guides/getting-started/api-keys
[^sb-auth-admin]: Supabase JS Reference: Auth Admin Overview — https://supabase.com/docs/reference/javascript/auth-admin
[^sb-deleteuser]: Supabase JS Reference: `auth.admin.deleteUser` — https://supabase.com/docs/reference/javascript/auth-admin-deleteuser
[^sb-kb-admin-ssr]: Supabase KB: Performing Administration Tasks on the Server Side with a Secret Key — https://supabase.com/kb/troubleshooting/performing-administration-tasks-on-the-server-side-with-the-servicerole-secret-BYM4Fa
[^sb-getclaims]: Supabase JS Reference: `auth.getClaims` — https://supabase.com/docs/reference/javascript/auth-getclaims
[^sb-ssr-adv]: Supabase Docs: Server-Side Auth Advanced Guide — https://supabase.com/docs/guides/auth/server-side/advanced-guide
[^pg-rls]: PostgreSQL 19 Official Documentation: §5.10 Row Security Policies — https://www.postgresql.org/docs/current/ddl-rowsecurity.html
[^sb-cascade]: Supabase Docs: Cascade Deletes — https://supabase.com/docs/guides/database/postgres/cascade-deletes
[^sb-kb-user-errors]: Supabase KB: Errors When Creating / Updating / Deleting Users — https://supabase.com/kb/troubleshooting/dashboard-errors-when-managing-users-N1ls4A
[^sb-sessions]: Supabase Docs: User Sessions — https://supabase.com/docs/guides/auth/sessions
[^sb-storage-owner]: Supabase Docs: Storage Ownership — https://supabase.com/docs/guides/storage/security/ownership
[^gotrue-soft-delete]: `supabase/auth` PR #489: Soft Delete Admin Endpoint — https://github.com/supabase/gotrue/pull/489
[^gotrue-admin]: `supabase/auth` Source: `internal/api/admin.go` (`adminUserDelete`) — https://github.com/supabase/auth/blob/master/internal/api/admin.go
[^sb-github-oauth]: Supabase Docs: Sign in with GitHub — https://supabase.com/docs/guides/auth/social-sign-in/auth-github
[^sb-google-oauth]: Supabase Docs: Sign in with Google — https://supabase.com/docs/guides/auth/social-sign-in/auth-google?platform=web
[^sb-identity-linking]: Supabase Docs: Identity Linking — https://supabase.com/docs/guides/auth/auth-identity-linking
[^sb-smtp]: Supabase Docs: Send Emails with Custom SMTP — https://supabase.com/docs/guides/auth/auth-smtp
[^sb-rate-limits]: Supabase Docs: Auth Rate Limits — https://supabase.com/docs/guides/auth/rate-limits
[^sb-test-auth]: Supabase Docs: Test Auth Flows — https://supabase.com/docs/guides/auth/testing-auth-flows
[^sb-prod-checklist]: Supabase Docs: Production Checklist — https://supabase.com/docs/guides/deployment/going-into-prod
[^sb-email-hook]: Supabase Docs: Send Email Hook — https://supabase.com/docs/guides/auth/auth-hooks/send-email-hook
[^sb-email-templates]: Supabase Docs: Email Templates — https://supabase.com/docs/guides/auth/auth-email-templates
[^upstash-billing]: Upstash Docs: Redis Pricing & Billing — https://upstash.com/docs/redis/overall/billing
[^upstash-global]: Upstash Docs: Global Database & Supported Regions — https://upstash.com/docs/redis/features/globaldatabase
[^upstash-rl-overview]: Upstash Docs: Ratelimit TypeScript SDK Overview — https://upstash.com/docs/redis/sdks/ratelimit-ts/overview
[^upstash-rl-costs]: Upstash Docs: Ratelimit TypeScript SDK Costs — https://upstash.com/docs/redis/sdks/ratelimit-ts/costs
[^upstash-faq]: Upstash Docs: Redis FAQ — https://upstash.com/docs/redis/help/faq
[^upstash-compliance]: Upstash Docs: Compliance & GDPR — https://upstash.com/docs/common/help/compliance
[^upstash-dpa]: Upstash Data Processing Addendum — https://upstash.com/trust/dpa.pdf
[^vercel-regions]: Vercel Docs: Global Network and Regions — https://vercel.com/docs/regions
[^vercel-region-cfg]: Vercel Docs: Configuring Regions for Vercel Functions — https://vercel.com/docs/functions/configuring-functions/region
[^vercel-waf]: Vercel Docs: Vercel WAF — https://vercel.com/docs/vercel-firewall/vercel-waf
[^vercel-waf-rl]: Vercel Docs: WAF Rate Limiting — https://vercel.com/docs/vercel-firewall/vercel-waf/rate-limiting
[^vercel-fra1]: Vercel Docs: Frankfurt (`fra1`) Regional Pricing — https://vercel.com/docs/pricing/regional-pricing/fra1
