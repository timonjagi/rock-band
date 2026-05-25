# SaaS Transformation Plan: Rock Band Template → Link-in-Bio Discovery Platform

## Goal
Transform this Next.js template into a multi-tenant SaaS link-in-bio product with:
- Artist-facing dashboard
- Admin dashboard
- Annual-only pricing
- Pro custom-domain feature
- Backend stack: Supabase Postgres + Drizzle Kit + React Query
- UI redesign using shadcn/ui

## Assumptions
- Start with a greenfield SaaS architecture while reusing selected visual assets where useful.
- Next.js App Router remains the application framework.
- Supabase is used for Auth + Postgres.

## Phase 0 — Product Definition (Required Before Build)
- [ ] Finalize plans (Free/Pro/Business) and annual pricing amounts.
- [ ] Define MVP discovery scope (search directory, tags, featured, etc.).
- [ ] Confirm auth methods (email magic link vs social providers).
- [ ] Confirm admin permissions and moderation requirements.
- [ ] Define artist profile schema for public pages.

## Phase 1 — Foundation & Architecture
- [ ] Add environment contract (`.env.example`) for Supabase/DB/app hosts.
- [ ] Create folder architecture:
  - `app/(public)`
  - `app/(app)`
  - `app/(admin)`
  - `server/{db,auth,services,billing,domains}`
  - `components/{ui,features}`
- [ ] Introduce shadcn/ui baseline and design tokens.
- [ ] Add React Query provider and query key conventions.

## Phase 2 — Data Layer (Supabase + Drizzle)
- [ ] Install/configure Drizzle Kit and schema organization.
- [ ] Define core tables:
  - users
  - tenants
  - memberships
  - link_pages
  - links
  - domains
  - plans
  - subscriptions
  - events_views/events_clicks
- [ ] Create and apply initial migrations.
- [ ] Add DB access module and typed repository/service layer.
- [ ] Document RLS strategy and service-role usage.

## Phase 3 — Auth, RBAC, and Tenant Resolution
- [ ] Integrate Supabase Auth server/client helpers.
- [ ] Implement route guards for `(app)` and `(admin)`.
- [ ] Implement RBAC roles (`owner`, `editor`, `admin`).
- [ ] Add tenant membership checks on all tenant-scoped operations.
- [ ] Add host resolution middleware (subdomain/custom domain → tenant).

## Phase 4 — Artist Dashboard MVP
- [ ] Build dashboard shell (sidebar/topbar/settings).
- [ ] Onboarding flow (claim subdomain, create first page, add first links).
- [ ] CRUD + reorder links with optimistic updates (React Query).
- [ ] Public profile settings (avatar, bio, socials, CTA blocks).
- [ ] Analytics overview (views/clicks basic charts).

## Phase 5 — Public Link-in-Bio Experience
- [ ] Create performant public page renderer per tenant.
- [ ] Add SEO metadata per artist page.
- [ ] Add discovery index page (if in MVP scope).
- [ ] Add anti-abuse basics (rate limits, input validation).

## Phase 6 — Billing (Annual Only)
- [ ] Implement annual-only plan model in DB + app logic.
- [ ] Build pricing page and upgrade UX.
- [ ] Enforce feature gates (Pro required for custom domain).
- [ ] Handle subscription lifecycle states (active/past_due/canceled/grace).

## Phase 7 — Custom Domain (Pro)
- [ ] Domain add/verify wizard in dashboard.
- [ ] DNS instructions + verification status polling.
- [ ] SSL status handling and activation states.
- [ ] Middleware/domain mapping fallback for unverified hosts.

## Phase 8 — Admin Dashboard
- [ ] Tenant/user management tables.
- [ ] Subscription and plan visibility.
- [ ] Domain health monitor.
- [ ] Analytics aggregates and moderation queue (if required).

## Phase 9 — QA, Security, and Launch Readiness
- [ ] Add validation schemas and error normalization.
- [ ] Add audit logging for admin actions.
- [ ] Add smoke tests for auth/tenant routing/feature gates.
- [ ] Performance checks for public pages and dashboards.
- [ ] Prepare launch checklist + rollback strategy.

## Delivery Milestones
1. **M1 (Core SaaS skeleton):** Phases 1–3 complete.
2. **M2 (Artist MVP live):** Phases 4–5 complete.
3. **M3 (Monetization + Pro domains):** Phases 6–7 complete.
4. **M4 (Operations-ready):** Phases 8–9 complete.

## Immediate Next Actions
- [ ] Confirm answers to the 8 product clarification questions.
- [ ] Approve MVP scope for discovery and analytics depth.
- [ ] Begin Phase 1 implementation after scope lock.
