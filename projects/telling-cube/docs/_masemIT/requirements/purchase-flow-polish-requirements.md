# Feature Requirements: Purchase Flow Polish

**Document Version:** 1.0
**Created:** 2026-02-07
**Updated:** 2026-02-07
**Author:** Party Mode Session (John, Sally, Winston, Mary, Paige)
**Status:** Ready for Implementation
**Priority:** 1 (Conversion-critical)
**Target Release:** Next sprint

---

## Executive Summary

The purchase flow has **three consecutive UX breaks** in the most critical user journey (Upgrade/Buy). This epic consolidates three related fixes into one coherent improvement: Pricing Page layout bug, Stripe Embedded Checkout migration, and Return Page polish.

**Business Case:** Each break in the purchase flow costs conversion. Stripe reports 3-5% higher conversion with Embedded Checkout vs. Hosted. Combined with the Pricing Page layout fix, the cumulative funnel impact is significant.

---

## Background & Context

### Current State (Problems)

1. **Pricing Page:** Missing shared layout — no Header, no Footer, no Dark Mode. Feels like a different app. Especially bad because this is the page where the user decides to buy.
2. **Stripe Checkout:** Uses `mode: 'hosted'` which redirects to stripe.com. User leaves the tellingCube context entirely — different design, different fonts, no branding.
3. **Return Page:** After payment, user is redirected back — another context switch.

### Impact Analysis (Mary)

| Break Point | Impact | Conversion Risk |
|---|---|---|
| Dashboard → Pricing Page | Layout mismatch, trust erosion | Medium-High |
| Pricing → Stripe Hosted | Complete context loss | High |
| Stripe → Return | Re-orientation needed | Medium |

---

## Story 1: Fix Pricing Page Layout (Bug)

### Description

Integrate the Pricing Page into the shared app layout with Header, Footer, and Dark Mode support — consistent with all other pages.

### Acceptance Criteria

- [ ] AC-1: Pricing page renders with shared Header and Footer
- [ ] AC-2: Dark Mode works correctly on the Pricing page
- [ ] AC-3: Navigation back to Dashboard works from Pricing page
- [ ] AC-4: Visual consistency with landing page and dashboard

### Estimation

Small — Layout wrapper fix, no business logic changes.

---

## Story 2: Migrate to Stripe Embedded Checkout

### Description

Replace Stripe Hosted Checkout (`mode: 'hosted'`) with Stripe Embedded Checkout (`ui_mode: 'embedded'`). The checkout form renders inside the tellingCube app, maintaining Header, Footer, Dark Mode, and branding context.

### Technical Approach (Winston)

**Backend changes:**
- API route: Change from `mode: 'hosted'` + `success_url` to `ui_mode: 'embedded'` + `return_url`
- Return a `client_secret` instead of a redirect URL

**Frontend changes:**
- New checkout page/modal using `<EmbeddedCheckoutProvider>` + `<EmbeddedCheckout>` from `@stripe/react-stripe-js`
- Wrapped in shared layout (Header, Footer, Dark Mode)
- Return URL handling with session status check

**What does NOT change:**
- Webhooks and fulfillment logic
- Pricing configuration
- Coupon/discount handling
- All existing Stripe event handling

### Acceptance Criteria

- [ ] AC-1: Checkout form renders inline within tellingCube layout
- [ ] AC-2: Header, Footer, and Dark Mode visible during checkout
- [ ] AC-3: Payment completes successfully (card, SEPA if configured)
- [ ] AC-4: After payment, user is redirected to return URL within the app
- [ ] AC-5: Existing webhooks and fulfillment continue to work unchanged
- [ ] AC-6: Mobile responsive checkout experience

### Out of Scope

- Stripe Elements (full custom form) — Over-engineering, PCI scope expansion
- Custom payment method UI — Stripe handles this

### Estimation

Medium — API route change + new frontend component + testing.

---

## Story 3: Return Page Polish

### Description

After successful Stripe payment, the user lands on a return page within the tellingCube app. This page should confirm the purchase, show next steps, and provide a smooth transition back into the app.

### Acceptance Criteria

- [ ] AC-1: Return page is within the shared layout
- [ ] AC-2: Clear purchase confirmation message
- [ ] AC-3: CTA to proceed (e.g., "Go to Dashboard" or "Generate your first scenario")
- [ ] AC-4: Handles edge cases (session expired, payment pending)

### Estimation

Small — Mostly UI, leverages existing post-purchase flow.

---

## Dependencies

- `@stripe/react-stripe-js` and `@stripe/stripe-js` packages (check if already installed)
- Stripe API version must support `ui_mode: 'embedded'`

---

## References

- Party Mode Session 2026-02-07: John, Sally, Winston, Mary, Paige
- Stripe Embedded Checkout Docs: https://docs.stripe.com/checkout/embedded/quickstart
- Related: Controlling View implementation revealed the Pricing Page bug
