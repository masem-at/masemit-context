# Feature Requirements: Controlling Data Export

**Document Version:** 1.0
**Created:** 2026-02-07
**Updated:** 2026-02-07
**Author:** Party Mode Session (John, Sally, Winston, Mary, Paige)
**Status:** Draft — Requirements Need Clarification
**Priority:** 3 (Backlog)
**Target Release:** TBD

---

## Executive Summary

There is currently no export endpoint for Controlling View data (`/api/export/[scenarioId]/controlling.json`). Finance, Sales, HR, and Events all have dedicated export routes, but the newly implemented Controlling View does not.

---

## Open Questions (Sally)

Before implementation, the following must be clarified:

1. **What data should be exported?**
   - Plan vs. Actual summary (Revenue, Costs, Profit)?
   - Monthly variance table?
   - Cost center breakdown?
   - KPI dashboard values?
   - All of the above?

2. **What format?**
   - JSON only (like finance/sales)?
   - JSON + CSV?
   - CSV makes sense for tabular data (monthly variances, cost centers) but less for nested KPIs

3. **Should it be included in ZIP bundles?**
   - If yes, which bundle types? (`all`, `json`, `csv`)
   - Tier-gated like HR (Lifetime+ and above only)

4. **Who is the target user?**
   - BI consultants importing into their tools → flat CSV preferred
   - Developers building dashboards → structured JSON preferred
   - Both?

---

## Preliminary Scope

Pending answers to the above, the likely scope is:

- New API route: `/api/export/[scenarioId]/controlling.json`
- Reuse `getControllingViewData()` from `lib/queries/controlling-queries.ts`
- Apply tier gating (depends on API Tier Gating story being completed first)
- Include in ZIP bundles for entitled tiers

---

## Dependencies

- **API Tier Gating** (Priority 2) should be implemented first — this export route must be gated from day one
- `getControllingViewData()` already exists and returns all four data sections

---

## Estimation

Small-Medium — Endpoint is straightforward once requirements are clarified.

---

## References

- Party Mode Session 2026-02-07
- Controlling View implementation: `lib/queries/controlling-queries.ts`
- Existing export pattern: `app/api/export/[scenarioId]/` routes
