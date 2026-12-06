# Specialty Coffee & Tea Storefront Constitution

## Core Principles

### I. UX Excellence (NON-NEGOTIABLE)

Every pixel matters. Every interaction must feel intentional, responsive, and delightful. Accessibility is not optional—WCAG 2.1 AA compliance mandatory. Mobile-first design from wireframe to production. Conversion funnels optimized through user testing and analytics. No bloated frameworks—native Web Components only. Pages load in <1s on 4G.

### II. Performance-First

Speed is a feature, not an afterthought. Server-renders all HTML—zero waterfall on client load. Metrics tracked: Core Web Vitals (LCP <2.5s, FID <100ms, CLS <0.1). Every feature must justify its performance cost. CSS/JS lazy-loaded per-feature. Database queries logged and optimized. Caching strategy documented before implementation.

### III. Attention to Detail (Market Differentiator)

Market is tight—precision execution wins customers. Code reviews mandatory on every PR; styling pixel-checked on all breakpoints. Error messages are helpful, not cryptic. Tests written before implementation (TDD). Documentation must be accurate and usable. Versioning follows SemVer; breaking changes blocked until migration path clear. No rushed releases.

### IV. Server-Side Rendering & Progressive Enhancement

Server owns the request→response cycle. Renders HTML directly; client-side JS _enhances_, never replaces. Form submission works without JavaScript. Search engines index content naturally. Client JS handles interactivity only (animations, real-time updates). Graceful degradation tested regularly. Reduces JavaScript payload and attack surface.

### V. Customer Trust Through Simplicity

No dark patterns. Clear pricing, transparent shipping, honest product info. Checkout is frictionless (3-step max). Security defaults: HTTPS everywhere, CSRF protection, input validation. User data handled minimally—no tracking beyond what's necessary for operations. Privacy policy is readable English, not legalese. Trust is our brand moat.

## Market Positioning Standards

Online specialty coffee & tea is a competitive space. We differentiate through:

- **Fastest checkout**: Measured, optimized, tested weekly
- **Clearest product pages**: High-res images, honest descriptions, third-party reviews
- **Mobile excellence**: 50%+ of revenue from mobile—every UI built mobile-first
- **Trust signals**: Returns policy clear upfront, verified reviews, no hidden fees
- **Operational visibility**: Order status updates, genuine customer support

## Testing & Quality Gates

- Unit tests: Minimum 70% coverage on critical paths (checkout, auth, payments)
- E2E tests: Entire checkout flow tested on Chrome + Safari + mobile browsers
- Performance testing: LCP/CLS/FID tracked in staging before deploy
- Accessibility: Every new component audited with axe-core + manual keyboard testing
- Code review: Two approvals required; one reviewer must verify mobile/performance impact

## Development Workflow

1. All work branches from `main`; PR required for any merge
2. Constitution compliance checked by reviewer (speed, accessibility, testing completeness)
3. Staging deploys automatically; production deploys require approval + performance sign-off
4. Post-deploy monitoring: Web Vitals dashboard checked within 1 hour
5. Bugs prioritized by customer impact; critical issues get hotfix branch

## Governance

This constitution supersedes all other practices. All team members must read and understand it before contributing. Amendments require written justification (why change is necessary + migration plan). Ratification happens when all stakeholders agree. Compliance verified at code review; non-compliance blocks merge.

**Version**: 1.0.0 | **Ratified**: 2026-05-07 | **Last Amended**: 2026-05-07
