# Feature Requirements: API-Level Tier Gating on Export Routes

**Document Version:** 1.0
**Created:** 2026-02-07
**Updated:** 2026-02-07
**Author:** Party Mode Session (John, Sally, Winston, Mary, Paige)
**Status:** Ready for Implementation
**Priority:** 2 (Security / Revenue Protection)
**Target Release:** Next sprint (after Purchase Flow Polish)

---

## Executive Summary

All export endpoints (`/api/export/[scenarioId]/*`) are currently public — anyone with the scenario UUID can access any export file. Tier-based feature gating (HR, Controlling) is only enforced on the UI level. This creates a **revenue leakage risk**: a Free/Lifetime user could bypass UI restrictions by calling export URLs directly.

---

## Background & Context

### Current State

- Export routes: `/api/export/[scenarioId]/finance.json`, `sales.json`, `hr.json`, `hr.csv`, `events.json`, `events.csv`
- **Authentication:** None — UUID serves as the access token (by design for scenario data)
- **Authorization:** None server-side — all files served to anyone with the UUID
- **UI Gating:** Client-side checks hide HR export links and blur views for non-entitled tiers

### Risk Analysis (Mary + Winston)

| Risk | Severity | Likelihood |
|---|---|---|
| Free user accesses HR data via direct URL | Medium | Low (requires UUID knowledge) |
| Automated scraping of generated data | Low | Very Low |
| Perception of insecurity if discovered | Medium | Low |

**Key Distinction (Winston):** This is an *Authorization* problem, not an *Authentication* problem. The UUID protects data privacy (only scenario owners have it). What's missing is tier-based feature gating on the server.

---

## Functional Requirements

### FR-1: Server-Side Tier Check on Gated Export Routes

Export routes for tier-gated content (currently: HR; future: Controlling) must verify the requesting user's tier before serving data.

**Gated Routes:**
- `/api/export/[scenarioId]/hr.json`
- `/api/export/[scenarioId]/hr.csv`
- (Future) `/api/export/[scenarioId]/controlling.json`

**Ungated Routes (available to all tiers):**
- `/api/export/[scenarioId]/finance.json`
- `/api/export/[scenarioId]/sales.json`
- `/api/export/[scenarioId]/events.json`
- `/api/export/[scenarioId]/events.csv`

### FR-2: Graceful Unauthorized Response

When a non-entitled user hits a gated route:
- Return `403 Forbidden` with a JSON body: `{ "error": "upgrade_required", "requiredTier": "lifetime_plus" }`
- Do NOT return a generic 401 — the user may be authenticated but not authorized

### FR-3: Session-Based Tier Resolution

Use the existing `/api/auth/me` session mechanism to resolve the user's tier. If no session exists (anonymous/direct URL access), treat as lowest tier.

---

## Technical Approach (Winston)

**Recommended:** Middleware or shared helper on export routes that:
1. Reads session cookie / auth token
2. Resolves user tier (reuse existing `hasHrDomain` / entitlement logic)
3. For gated routes: check tier, return 403 if insufficient
4. For ungated routes: pass through

**Keep it simple:** No new auth system. Reuse existing session infrastructure.

---

## Acceptance Criteria

- [ ] AC-1: `/api/export/.../hr.json` returns 403 for users without HR entitlement
- [ ] AC-2: `/api/export/.../hr.csv` returns 403 for users without HR entitlement
- [ ] AC-3: Ungated routes continue to work without authentication
- [ ] AC-4: ZIP bundle endpoint respects tier gating (excludes HR files)
- [ ] AC-5: Anonymous/no-session requests to gated routes return 403
- [ ] AC-6: Existing UI gating continues to work (defense in depth)

---

## Out of Scope

- Full authentication overhaul (JWT, API keys, etc.)
- Rate limiting on export routes
- Scenario ownership verification (UUID = access remains by design)

---

## Estimation

Medium — Shared middleware/helper + route updates + testing.

---

## References

- Party Mode Session 2026-02-07
- Related: Controlling View implementation revealed UI-only gating
- Current UI gating: `app/results/[scenarioId]/page.tsx` — `isHrLocked` checks
