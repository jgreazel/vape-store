---
description: "Task list for Agentic Product Advisor Shopping Experience implementation"
---

# Tasks: Agentic Product Advisor Shopping Experience

**Input**: Design documents from `/specs/001-agentic-product-advisor/`  
**Prerequisites**: spec.md ✅ | plan.md ✅ | data-model.md ✅ | contracts/ ✅  
**Status**: Ready for implementation

**Organization**: Tasks grouped by user story (P1/P2/P3) with independent test criteria for each story. Each phase is a complete, deployable increment.

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Parallelizable (different files, no blocking dependencies)
- **[Story]**: User story label ([US1], [US2], etc.) - only for user story phase tasks
- All tasks include exact file paths for implementation clarity

---

## Phase 1: Setup & Project Initialization

**Purpose**: Establish project structure, tooling, and basic infrastructure

- [ ] T001 Initialize Node.js project with package.json (dependencies: Express, TypeScript, Vitest, Playwright, PostgreSQL driver)
- [ ] T002 [P] Set up TypeScript configuration (tsconfig.json, strict mode enabled)
- [ ] T003 [P] Configure Vitest for unit testing (vitest.config.ts with coverage thresholds)
- [ ] T004 [P] Configure Playwright for E2E testing (playwright.config.ts, mobile + desktop profiles)
- [ ] T005 [P] Create project directory structure (backend/src, backend/public, backend/tests, backend/migrations, backend/views)
- [ ] T006 Create .env.example with all required environment variables (DATABASE_URL, OPENAI_API_KEY, STRIPE_SECRET_KEY, etc.)
- [ ] T007 Create .gitignore (node_modules, .env, \*.log, dist/, coverage/)
- [ ] T008 Initialize Git repository with initial commit
- [ ] T009 Set up continuous integration workflow (.github/workflows/ for tests + linting)

---

## Phase 2: Foundational Infrastructure (Blocking Prerequisites)

**Purpose**: Core systems that MUST be complete before any user story work begins

⚠️ **CRITICAL**: No user story work can proceed until this phase is 100% complete.

### Database & Schema

- [ ] T010 Create PostgreSQL database initialization script (backend/migrations/001-init.sql)
- [ ] T011 [P] Implement users table with email, password_hash, guest flag (backend/migrations/001-init.sql)
- [ ] T012 [P] Implement products table with sku, name, category, origin, roast_level, caffeine_level, flavor, brew_methods, price, inventory (backend/migrations/001-init.sql)
- [ ] T013 [P] Implement orders table with state machine (pending, paid, shipped, delivered, returned) (backend/migrations/001-init.sql)
- [ ] T014 [P] Implement order_items table with product_id, quantity, price snapshot (backend/migrations/001-init.sql)
- [ ] T015 [P] Implement reviews table with product_id, user_email, rating, text, moderation (backend/migrations/001-init.sql)
- [ ] T016 [P] Implement recommendations table with user_inputs JSON, recommended_products, conversion tracking (backend/migrations/001-init.sql)
- [ ] T017 [P] Implement addresses table with billing/shipping, user_id, is_default flag (backend/migrations/001-init.sql)
- [ ] T018 Create database indexes for performance (products by sku/category/caffeine/flavor, orders by user_id/status, etc.) (backend/migrations/001-init.sql)
- [ ] T019 [P] Create seed script for sample products (15-25 SKUs) (backend/scripts/seed-products.ts)

### Core Express Server & Middleware

- [ ] T020 Create Express app entry point with middleware stack (backend/src/app.ts)
- [ ] T021 [P] Configure helmet for security headers (backend/src/app.ts)
- [ ] T022 [P] Configure CORS middleware (allow localhost + production domain) (backend/src/app.ts)
- [ ] T023 [P] Set up session middleware (express-session + PostgreSQL store, TTL: 30min for checkout flows, 24h for browsing) (backend/src/middleware/session.ts)
- [ ] T024 [P] Implement CSRF protection middleware (csurf + session-based tokens) (backend/src/middleware/csrf.ts)
- [ ] T025 [P] Create error handler middleware (500 errors, 404 not found, validation errors) (backend/src/middleware/errorHandler.ts)
- [ ] T026 [P] Set up static file serving (Express static for /public/css, /public/js, /public/images) (backend/src/app.ts)
- [ ] T027 [P] Configure view engine (EJS or plain HTML template strings) (backend/src/app.ts)

### Database Access Layer

- [ ] T028 Create database connection pool (PostgreSQL, pool size 10) (backend/src/db/connection.ts)
- [ ] T029 [P] Create User model with query methods (findById, findByEmail, create, update, getById) (backend/src/models/User.ts)
- [ ] T030 [P] Create Product model with query methods (getAll, getById, filter by category/roast/caffeine/flavor, search) (backend/src/models/Product.ts)
- [ ] T031 [P] Create Order model with state machine (create, updateStatus, findById, findByUserId) (backend/src/models/Order.ts)
- [ ] T032 [P] Create OrderItem model (create, findByOrderId) (backend/src/models/OrderItem.ts)
- [ ] T033 [P] Create Review model (create, findByProductId, update moderation status) (backend/src/models/Review.ts)
- [ ] T034 [P] Create Recommendation model (logRecommendation, trackClick, trackPurchase) (backend/src/models/Recommendation.ts)
- [ ] T035 [P] Create Address model (create, findByUserId, setDefault) (backend/src/models/Address.ts)

### Authentication & Authorization

- [ ] T036 Create returning-customer middleware (detect last_login + last order, attach to request for personalized greeting) (backend/src/middleware/returningCustomer.ts)
- [ ] T037 Create session middleware (attach user to req.user if logged in) (backend/src/middleware/auth.ts)
- [ ] T038 [P] Implement password hashing utility (bcrypt, salt rounds 10) (backend/src/utils/hashPassword.ts)
- [ ] T039 [P] Create login/logout endpoints (POST /api/auth/login, POST /api/auth/logout) (backend/src/routes/auth.ts)
- [ ] T040 [P] Implement "create account" endpoint for post-purchase signups (POST /api/auth/register) (backend/src/routes/auth.ts)

### Payment Integration

- [ ] T041 Initialize Stripe client (backend/src/services/StripePayment.ts with API key, env var validation)
- [ ] T042 Create Stripe payment intent creation (POST /api/payment/intent) (backend/src/routes/api/payments.ts)
- [ ] T043 Create Stripe webhook handler (payment_intent.succeeded, payment_intent.payment_failed) (backend/src/routes/webhooks.ts)
- [ ] T044 [P] Create payment error handling (card declined, network error, rate limiting) (backend/src/services/StripePayment.ts)

### Email Service

- [ ] T045 Initialize SendGrid or Mailgun client (backend/src/services/Email.ts)
- [ ] T046 [P] Create order confirmation email template (HTML + text) (backend/views/emails/order-confirmation.html)
- [ ] T047 [P] Create shipment notification email template (backend/views/emails/shipment-notification.html)
- [ ] T048 [P] Create email sending utility (backend/src/services/Email.ts)

### Logging & Analytics

- [ ] T049 [P] Set up structured logging (console + file, JSON format) (backend/src/utils/logger.ts)
- [ ] T050 [P] Implement Core Web Vitals tracking (LCP, FID, CLS metrics collection) (backend/public/js/utils/vitals.js)
- [ ] T051 [P] Create analytics endpoint (POST /api/analytics/vitals) (backend/src/routes/api/analytics.ts)

**Checkpoint**: Foundation complete ✅ - All infrastructure ready. User story implementation can now begin in parallel.

---

## Phase 3: User Story 1 - AI Product Advisor Greeting & Discovery (P1) 🎯 MVP

**Goal**: Users land on homepage, chat with AI product advisor, receive personalized product recommendations

**Independent Test**: (1) Navigate to /; (2) See AI product advisor greeting; (3) Send message; (4) Receive recommendations with products. Delivers core differentiator.

**Acceptance Criteria**:

- Advisor greeting displays within 500ms of page load
- AI response arrives within 3 seconds (with typing indicator)
- 2-3 product recommendations shown
- Clicking recommendation navigates to product detail
- Works on mobile (iOS Safari, Chrome, Android Chrome)
- Keyboard accessible (Tab, Enter to send)

### Advisor Web Component

- [ ] T052 Create advisor-chat Web Component (backend/public/js/web-components/advisor-chat.js)
- [ ] T053 [P] Implement chat message rendering (user + assistant messages, timestamps) (backend/public/js/web-components/advisor-chat.js)
- [ ] T054 [P] Create typing indicator UI (dots animation) (backend/public/js/web-components/advisor-chat.js)
- [ ] T055 [P] Implement message input field with keyboard handling (Enter to send, Shift+Enter for newline) (backend/public/js/web-components/advisor-chat.js)
- [ ] T056 [P] Create product recommendation card rendering (backend/public/js/web-components/advisor-chat.js)
- [ ] T057 [P] Implement message streaming (Server-Sent Events from backend) (backend/public/js/web-components/advisor-chat.js)
- [ ] T058 [P] Add accessibility attributes (ARIA labels, role="main", semantic HTML) (backend/public/js/web-components/advisor-chat.js)

### Advisor AI Integration

- [ ] T059 Create ProductAdvisor service (OpenAI/Anthropic integration) (backend/src/services/ProductAdvisor.ts)
- [ ] T060 [P] Implement conversation history management (max 10 exchanges, stateless per session) (backend/src/services/ProductAdvisor.ts)
- [ ] T061 [P] Create system prompt for advisor (knowledgeable tone, asking targeted discovery questions, recommend 2-3 products per user input) (backend/src/services/ProductAdvisor.ts)
- [ ] T062 [P] Implement product recommendation ranking algorithm (parse user preferences from conversation, score products by brew_method/flavor/caffeine/budget/rating, return top 2-3 with relevance_score) (backend/src/services/ProductAdvisor.ts)
- [ ] T063 [P] Create fallback behavior if AI unavailable (return category browse UI) (backend/src/services/ProductAdvisor.ts)
- [ ] T064 [P] Implement rate limiting (100 req/min per session_id) (backend/src/middleware/rateLimiting.ts)

### Advisor API Endpoint

- [ ] T065 Create POST /api/advisor endpoint (backend/src/routes/api/advisor.ts)
- [ ] T066 [P] Implement request validation (user_message required, conversation_history format) (backend/src/routes/api/advisor.ts)
- [ ] T067 [P] Add Server-Sent Events response streaming (backend/src/routes/api/advisor.ts)
- [ ] T068 [P] Implement session_id tracking (store in Redis or session store) (backend/src/routes/api/advisor.ts)
- [ ] T069 [P] Log recommendation impressions for analytics (backend/src/routes/api/advisor.ts)
- [ ] T070 Create error handling (500 on AI failure, graceful fallback) (backend/src/routes/api/advisor.ts)

### Homepage & Greeting

- [ ] T071 Create homepage view (backend/views/home.html)
- [ ] T072 [P] Render advisor-chat component on homepage (backend/views/home.html)
- [ ] T073 [P] Add personalized greeting for returning customers (backend/src/routes/index.ts check last_login, recommend last product)
- [ ] T074 [P] Implement "Skip & Browse" button (link to /products with category filter) (backend/views/home.html)
- [ ] T075 [P] Add "Skip & Browse" action to the chat header that remembers the choice for the session (backend/public/js/web-components/advisor-chat.js)

### Advisor Grounding & Guardrails

- [ ] T076 Build catalog snapshot passed to the model on each request (in-stock products only, cached 5 min) (backend/src/services/CatalogSnapshot.ts)
- [ ] T077 [P] Filter model output: drop any recommended product ID not in the snapshot (FR-012) (backend/src/services/ProductAdvisor.ts)
- [ ] T078 [P] Off-catalog reply path: when no product matches, say so and offer closest alternative or Skip & Browse (backend/src/services/ProductAdvisor.ts)
- [ ] T079 [P] Cap conversation at 10 exchanges and enforce per-session rate limit on advisor API (backend/src/middleware/rateLimiting.ts)

### Styling

- [ ] T080 [P] Create advisor chat styles (mobile-first, responsive) (backend/public/css/components/advisor-chat.css)
- [ ] T081 [P] Implement CSS design tokens (colors, fonts, spacing from constitution) (backend/public/css/globals.css)
- [ ] T082 [P] Add Shadow DOM scoping to advisor component (prevent style leakage) (backend/public/js/web-components/advisor-chat.js)

### Testing (Advisor)

**TDD Approach**: Tests written first (red state), then implementation (green state). Each acceptance criterion has corresponding unit/integration/E2E test.

- [ ] T083 [P] Unit tests: ProductAdvisor recommendation algorithm (TDD: test scoring by brew_method/flavor/caffeine/budget, top 3 by relevance) (backend/tests/unit/services/ProductAdvisor.test.ts)
- [ ] T084 [P] Unit tests: Conversation history management (TDD: test max 10 exchanges, session timeout at 30min) (backend/tests/unit/services/ProductAdvisor.test.ts)
- [ ] T085 [P] Integration tests: POST /api/advisor endpoint (TDD: test request/response format, streaming, error handling) (backend/tests/integration/api/advisor.test.ts)
- [ ] T086 [P] Integration tests: Advisor grounding (TDD: model returns unknown or out-of-stock product IDs → response contains only valid in-stock IDs) (backend/tests/integration/api/advisor-grounding.test.ts)
- [ ] T087 E2E tests: Full advisor flow (TDD: navigate, type, receive recommendations, click product) (backend/tests/e2e/advisor-discovery.spec.ts)
- [ ] T088 E2E tests: Mobile performance (TDD: Playwright on mobile viewport, assert <3s response SLA with timing.perf) (backend/tests/e2e/advisor-discovery.spec.ts)
- [ ] T089 E2E tests: Accessibility (TDD: keyboard navigation Tab+Enter, screen reader announcements verified) (backend/tests/e2e/accessibility.spec.ts)

---

## Phase 4: User Story 2 - Lightning-Fast Checkout (P1)

**Goal**: Users add product to cart and complete 3-step checkout in <90 seconds

**Independent Test**: (1) Add product to cart; (2) Fill billing address; (3) Select shipping; (4) Enter payment; (5) Confirm order. Measure time <90s.

**Acceptance Criteria**:

- Cart modal/page shows added product with quantity
- Checkout step 1: Billing form loads in <300ms
- Checkout step 2: Shipping options calculate + display in <200ms
- Checkout step 3: Payment form ready within <300ms
- Total checkout time <90s on mobile 4G
- Returning customers: pre-filled address + one-tap confirm
- Payment success: order confirmation in <2s
- Payment failure: error message + retry button (cart preserved)

### Cart System

- [ ] T090 Create cart session storage (backend/src/models/Cart.ts - in-memory per session)
- [ ] T091 [P] Implement "Add to Cart" POST endpoint (backend/src/routes/api/cart.ts)
- [ ] T092 [P] Create cart display modal/page (backend/public/js/web-components/cart-summary.js)
- [ ] T093 [P] Implement cart item removal (DELETE /api/cart/:item_id) (backend/src/routes/api/cart.ts)
- [ ] T094 [P] Create "Proceed to Checkout" button/navigation (backend/public/js/web-components/cart-summary.js)

### Checkout Step 1: Billing Address

- [ ] T095 Create checkout form component (backend/public/js/web-components/checkout-form.js)
- [ ] T096 [P] Implement address form fields (street, city, state, zip, country) (backend/public/js/web-components/checkout-form.js)
- [ ] T097 [P] Add client-side validation (required fields, zip format for US) (backend/public/js/web-components/checkout-form.js)
- [ ] T098 [P] Create billing form view (backend/views/checkout-step1.html)
- [ ] T099 Create POST /api/checkout/validate endpoint (backend/src/routes/api/checkout.ts)
- [ ] T100 [P] Implement server-side address validation (postal code format, state code valid) (backend/src/routes/api/checkout.ts)
- [ ] T101 [P] Pre-fill form for returning customers (fetch last saved address, set is_default) (backend/src/routes/api/checkout.ts)
- [ ] T102 [P] Implement shipping address same-as-billing checkbox (backend/public/js/web-components/checkout-form.js)

### Checkout Step 2: Shipping Method

- [ ] T103 Create shipping method selection UI (backend/views/checkout-step2.html)
- [ ] T104 [P] Display shipping options with costs (standard free, express +$10, overnight +$25) (backend/views/checkout-step2.html)
- [ ] T105 [P] Calculate delivery estimate for each option (backend/src/services/Shipping.ts)
- [ ] T106 Create POST /api/checkout/shipping endpoint (backend/src/routes/api/checkout.ts)
- [ ] T107 [P] Implement shipping cost calculation + order total update (backend/src/services/Shipping.ts)
- [ ] T108 [P] Create order summary display (subtotal, shipping, tax, total) (backend/views/checkout-step2.html)
- [ ] T109 [P] Implement "Continue to Payment" navigation (backend/views/checkout-step2.html)

### Checkout Step 3: Payment

- [ ] T110 Create payment form view (backend/views/checkout-step3.html)
- [ ] T111 [P] Integrate Stripe.js on frontend (load payment element) (backend/public/js/utils/stripe-init.js)
- [ ] T112 [P] Implement card input fields (card number, expiry, CVC, name) (backend/views/checkout-step3.html)
- [ ] T113 [P] Create payment form Web Component (backend/public/js/web-components/payment-form.js)
- [ ] T114 Create POST /api/checkout/confirm endpoint (backend/src/routes/api/checkout.ts)
- [ ] T115 [P] Implement Stripe payment intent creation on confirm (backend/src/services/StripePayment.ts)
- [ ] T116 [P] Handle payment success: create Order record, send confirmation email (backend/src/routes/api/checkout.ts)
- [ ] T117 [P] Handle payment failure: save cart, return error + retry button (backend/src/routes/api/checkout.ts)
- [ ] T118 [P] Display order confirmation immediately (order number, email confirmation notice) (backend/views/checkout-success.html)

### Order Confirmation

- [ ] T119 Create order confirmation page (backend/views/checkout-success.html)
- [ ] T120 [P] Display order number, items, total, delivery estimate (backend/views/checkout-success.html)
- [ ] T121 [P] Show account creation prompt (POST /api/auth/register with pre-filled email) (backend/views/checkout-success.html)
- [ ] T122 [P] Display "Continue Shopping" button (link to homepage) (backend/views/checkout-success.html)
- [ ] T123 [P] Send order confirmation email with order number, estimated delivery, support contact (backend/src/services/Email.ts)

### Mobile Optimization

- [ ] T124 [P] Ensure checkout forms are mobile-optimized (large input fields, tap-friendly buttons) (backend/public/css/components/checkout-form.css)
- [ ] T125 [P] Implement mobile keyboard handling (number pad for zip, avoid zoom on input focus) (backend/public/js/web-components/checkout-form.js)
- [ ] T126 [P] Create progress indicator (Step 1 of 3 → Step 2 of 3 → Step 3 of 3) (backend/public/css/components/checkout-progress.css)
- [ ] T127 [P] Implement autosave of form data (save to localStorage in case of timeout) (backend/public/js/web-components/checkout-form.js)

### Error Handling

- [ ] T128 Create error recovery UI for payment failures (backend/views/checkout-error.html)
- [ ] T129 [P] Show human-readable error messages (e.g., "Your card was declined. Try a different card.") (backend/src/utils/paymentErrors.ts)
- [ ] T130 [P] Implement retry button with cart preserved (backend/views/checkout-error.html)
- [ ] T131 [P] Log payment failures for debugging (backend/src/utils/logger.ts)
- [ ] T132 [P] Send recovery email: "We couldn't process your payment - click here to retry" (backend/src/services/Email.ts)

### Testing (Checkout)

**TDD Approach**: Tests written first, then implementation. Each step validates form submission, data persistence, and SLA compliance.

- [ ] T133 Unit tests: Address validation (TDD: test valid/invalid US zip codes, state codes, required fields) (backend/tests/unit/utils/addressValidation.test.ts)
- [ ] T134 [P] Unit tests: Shipping cost calculation (TDD: test standard=$0, express=+$10, overnight=+$25) (backend/tests/unit/services/Shipping.test.ts)
- [ ] T135 [P] Unit tests: Order total calculation (TDD: subtotal + shipping + tax, verify rounding) (backend/tests/unit/services/Order.test.ts)
- [ ] T136 [P] Integration tests: Checkout flow (TDD: validate → shipping → confirm steps, data persists) (backend/tests/integration/routes/checkout.test.ts)
- [ ] T137 [P] Integration tests: Payment failure + recovery (TDD: verify cart preserved, retry button, data pre-filled) (backend/tests/integration/routes/checkout.test.ts)
- [ ] T138 [P] Integration tests: Order creation + email sending (TDD: verify Order record + email sent within 5s) (backend/tests/integration/routes/checkout.test.ts)
- [ ] T139 E2E tests: Full checkout flow on desktop (TDD: add to cart → confirm, display confirmation <2s) (backend/tests/e2e/checkout-desktop.spec.ts)
- [ ] T140 E2E tests: Full checkout flow on mobile (TDD: measure time <90s on 4G emulation, timing.perf recorded) (backend/tests/e2e/checkout-mobile.spec.ts)
- [ ] T141 E2E tests: Payment failure recovery (TDD: show error, click retry, retry succeeds, cart preserved) (backend/tests/e2e/checkout-recovery.spec.ts)
- [ ] T142 E2E tests: Accessibility (TDD: keyboard navigate all 3 steps, Tab/Enter, screen reader friendly) (backend/tests/e2e/checkout-accessibility.spec.ts)

---

## Phase 5: User Story 3 - Product Details & Comparison (P2)

**Goal**: Users can view product details and compare products side-by-side

**Independent Test**: (1) Navigate to product detail; (2) See all product info; (3) View reviews; (4) Add to cart. Works on mobile.

**Acceptance Criteria**:

- Product detail page loads in <1s (LCP <1s)
- Displays: image(s), name, origin, roast/caffeine level, flavor, brew methods, price, description, reviews
- Reviews section shows rating + text reviews
- "Compare" feature allows side-by-side view of 2-3 products
- Mobile layout: images stack, reviews wrap
- Keyboard accessible, WCAG AA compliant

### Product Detail Page

- [ ] T143 Create product detail view (backend/views/products/detail.html)
- [ ] T144 [P] Implement product image gallery (Lightbox/modal on click) (backend/public/js/web-components/image-gallery.js)
- [ ] T145 [P] Render product spec (name, sku, origin, roast level, caffeine level, flavor, brew methods, price, availability) (backend/views/products/detail.html)
- [ ] T146 [P] Display product description (honest, no exaggerated claims) (backend/views/products/detail.html)
- [ ] T147 [P] Create "Add to Cart" button with quantity selector (backend/views/products/detail.html)
- [ ] T148 Create GET /products/:product_id endpoint (backend/src/routes/products.ts)
- [ ] T149 [P] Implement product detail data fetching (backend/src/routes/products.ts)
- [ ] T150 [P] Lazy-load reviews section (fetch on scroll, pagination support) (backend/public/js/web-components/reviews-section.js)

### Reviews Section

- [ ] T151 Create reviews display Web Component (backend/public/js/web-components/reviews-section.js)
- [ ] T152 [P] Implement review card rendering (author, rating, title, text, helpful count) (backend/public/js/web-components/reviews-section.js)
- [ ] T153 [P] Create star rating display (1-5 stars, average rating) (backend/public/js/web-components/reviews-section.js)
- [ ] T154 [P] Implement "Helpful" button (track votes, update count) (backend/public/js/web-components/reviews-section.js)
- [ ] T155 [P] Add moderated review badge (shows "Verified Purchase" or similar if available) (backend/public/js/web-components/reviews-section.js)
- [ ] T156 Create GET /api/products/:product_id/reviews endpoint (paginated) (backend/src/routes/api/products.ts)
- [ ] T157 [P] Implement review sorting (by helpful, recent, rating high→low) (backend/src/routes/api/products.ts)
- [ ] T158 [P] Add review helpful vote endpoint (POST /api/reviews/:review_id/helpful) (backend/src/routes/api/reviews.ts)

### Product Comparison

- [ ] T159 Create product comparison Web Component (backend/public/js/web-components/product-comparison.js)
- [ ] T160 [P] Implement "Compare" checkbox on product cards (mark 2-3 products) (backend/public/js/web-components/product-comparison.js)
- [ ] T161 [P] Create side-by-side comparison table (desktop) / stacked cards (mobile) (backend/public/js/web-components/product-comparison.js)
- [ ] T162 [P] Display comparison specs: origin, roast, caffeine, flavor, price, rating (backend/public/js/web-components/product-comparison.js)
- [ ] T163 [P] Add "Add to Cart" for each product in comparison (backend/public/js/web-components/product-comparison.js)

### Mobile Optimization

- [ ] T164 [P] Responsive product detail (images stack on mobile, full-width) (backend/public/css/products/detail-mobile.css)
- [ ] T165 [P] Responsive review section (cards wrap, single-column on mobile) (backend/public/css/products/reviews-mobile.css)
- [ ] T166 [P] Implement sticky "Add to Cart" button (fixed to bottom on mobile) (backend/public/css/products/detail-mobile.css)
- [ ] T167 [P] Optimize image loading (lazy-load with placeholder) (backend/public/js/utils/image-lazy-load.js)

### Styling

- [ ] T168 [P] Create product detail styles (desktop + mobile) (backend/public/css/products/detail.css)
- [ ] T169 [P] Style reviews section (card layout, rating stars) (backend/public/css/products/reviews.css)
- [ ] T170 [P] Create comparison table styles (responsive grid) (backend/public/css/products/comparison.css)

### Testing (Product Details)

- [ ] T171 Unit tests: Product data fetching (backend/tests/unit/models/Product.test.ts)
- [ ] T172 [P] Unit tests: Review sorting + pagination (backend/tests/unit/models/Review.test.ts)
- [ ] T173 Integration tests: GET /products/:id endpoint (backend/tests/integration/routes/products.test.ts)
- [ ] T174 [P] Integration tests: Review fetching + sorting (backend/tests/integration/routes/products.test.ts)
- [ ] T175 E2E tests: Product detail loads + LCP <1s measured (backend/tests/e2e/product-detail.spec.ts)
- [ ] T176 E2E tests: Lazy-load reviews on scroll (backend/tests/e2e/product-detail.spec.ts)
- [ ] T177 E2E tests: Product comparison flow (select 2 products, view side-by-side, add both to cart) (backend/tests/e2e/product-comparison.spec.ts)
- [ ] T178 E2E tests: Accessibility (keyboard navigate gallery, read reviews with screen reader) (backend/tests/e2e/product-accessibility.spec.ts)

---

## Phase 6: User Story 4 - Direct Browse (Fallback, P3)

**Goal**: Users can skip advisor and browse products via category/filter UI

**Independent Test**: (1) Click "Skip & Browse"; (2) See categories; (3) Filter by roast/caffeine/flavor; (4) View results; (5) Add to cart.

**Acceptance Criteria**:

- Browse link/button always visible
- Category menu loads in <300ms
- Filters apply instantly (client-side or <500ms server-side)
- Results show product count + sort options
- Mobile-friendly filter UI
- Works as fallback if advisor unavailable

### Category Browse UI

- [ ] T179 Create browse/category page (backend/views/products/browse.html)
- [ ] T180 [P] Implement category sidebar (Category: Coffee, Tea; Roast: Light, Medium, Dark; Caffeine: None, Low, Medium, High; Flavor: Fruity, Floral, Chocolatey, Nutty, Earthy, Spiced) (backend/views/products/browse.html)
- [ ] T181 [P] Create filter checkboxes (multi-select, apply button) (backend/views/products/browse.html)
- [ ] T182 [P] Add sort dropdown (Price: Low→High, Price: High→Low, Newest, Most Popular) (backend/views/products/browse.html)
- [ ] T183 Create product grid view (card layout, responsive) (backend/views/products/browse.html)
- [ ] T184 [P] Display product cards (image, name, roast/caffeine level, flavor, price, rating, availability) (backend/views/products/browse.html)

### Filter & Sort Logic

- [ ] T185 Create GET /products endpoint with filters (backend/src/routes/products.ts)
- [ ] T186 [P] Implement category, roast and caffeine filters (query params: ?category=coffee&roast=light,medium&caffeine=none) (backend/src/routes/products.ts)
- [ ] T187 [P] Implement flavor filter (query param: ?flavor=fruity) (backend/src/routes/products.ts)
- [ ] T188 [P] Implement sorting (query param: ?sort=price-asc) (backend/src/routes/products.ts)
- [ ] T189 [P] Add pagination (query param: ?limit=20&offset=0) (backend/src/routes/products.ts)
- [ ] T190 [P] Return result count + available filters in response (backend/src/routes/products.ts)
- [ ] T191 Create caching for product catalog (Redis or in-memory, invalidate on product update) (backend/src/models/Product.ts)

### Mobile Optimization

- [ ] T192 [P] Create mobile filter drawer (slide-out sidebar on small screens) (backend/public/css/products/browse-mobile.css)
- [ ] T193 [P] Implement filter modal for mobile (tap "Filters" button, overlay appears) (backend/public/js/web-components/filter-modal.js)
- [ ] T194 [P] Optimize product grid (2 columns on mobile, 3 on tablet, 4 on desktop) (backend/public/css/products/grid.css)

### Styling

- [ ] T195 [P] Create browse page styles (filter sidebar, product grid, responsive) (backend/public/css/products/browse.css)
- [ ] T196 [P] Create product card styles (consistent with detail page) (backend/public/css/products/card.css)

### Testing (Browse)

- [ ] T197 Unit tests: Filter logic (category, roast, caffeine, flavor, sort) (backend/tests/unit/models/Product.test.ts)
- [ ] T198 [P] Unit tests: Pagination (offset, limit, total_count) (backend/tests/unit/models/Product.test.ts)
- [ ] T199 Integration tests: GET /products with filters (backend/tests/integration/routes/products.test.ts)
- [ ] T200 E2E tests: Browse flow (filter by roast and caffeine, sort by price, view results) (backend/tests/e2e/browse.spec.ts)
- [ ] T201 E2E tests: Mobile filter drawer (tap filter, apply, results update) (backend/tests/e2e/browse-mobile.spec.ts)
- [ ] T202 E2E tests: Accessibility (keyboard navigate filters, read results with screen reader) (backend/tests/e2e/browse-accessibility.spec.ts)

---

## Phase 7: User Story 5 - Order Tracking & Customer Trust (P2)

**Goal**: After purchase, users receive tracking info and order status updates

**Independent Test**: (1) Complete order; (2) Check order confirmation email; (3) View order in account dashboard; (4) See tracking link; (5) Receive status updates.

**Acceptance Criteria**:

- Order confirmation email sent <5s after payment
- Email includes order number, estimated delivery, support contact
- Dashboard shows order history with status
- Tracking link provided (placeholder in v1)
- Status updates: pending → paid → shipped → delivered
- Shipment notification email on ship

### Order Confirmation Email

- [ ] T203 Create order confirmation email template (backend/views/emails/order-confirmation.html)
- [ ] T204 [P] Include order number, items, total, estimated delivery (backend/views/emails/order-confirmation.html)
- [ ] T205 [P] Add tracking link placeholder + instruction to watch email (backend/views/emails/order-confirmation.html)
- [ ] T206 [P] Include return policy link + support contact (backend/views/emails/order-confirmation.html)
- [ ] T207 Implement email sending after order creation (backend/src/routes/api/checkout.ts)
- [ ] T208 [P] Verify email delivery (queue + retry logic) (backend/src/services/Email.ts)

### Order Dashboard

- [ ] T209 Create account/order history page (backend/views/account/orders.html)
- [ ] T210 [P] Implement order list (status badge, order number, date, total) (backend/views/account/orders.html)
- [ ] T211 [P] Create order detail view (items, shipping address, tracking link) (backend/views/account/order-detail.html)
- [ ] T212 Create GET /account/orders endpoint (backend/src/routes/account.ts)
- [ ] T213 [P] Implement order fetching for logged-in users (backend/src/routes/account.ts)
- [ ] T214 [P] Add status display (pending, paid, shipped, delivered, returned) (backend/views/account/orders.html)
- [ ] T215 [P] Add tracking number + link (when available) (backend/views/account/order-detail.html)
- [ ] T216 [P] Implement "Reorder" button (copy items back to cart) (backend/views/account/order-detail.html)

### Status Updates

- [ ] T217 Create order status update endpoint (backend/src/routes/api/orders.ts)
- [ ] T218 [P] Implement order state transitions (pending → paid → shipped → delivered) (backend/src/models/Order.ts)
- [ ] T219 [P] Add validation (only valid state transitions allowed) (backend/src/models/Order.ts)
- [ ] T220 Create shipment notification email (backend/views/emails/shipment-notification.html)
- [ ] T221 [P] Include carrier + tracking link in shipment email (backend/views/emails/shipment-notification.html)
- [ ] T222 [P] Send shipment email when order status → shipped (webhook trigger or admin action) (backend/src/services/Email.ts)

### Real-Time Updates (Optional v1, v2 feature)

- [ ] T223 Implement WebSocket connection for order tracking (backend/src/websocket/orders.ts) — DEFER TO V2
- [ ] T224 [P] Stream order status updates to dashboard in real-time — DEFER TO V2

### Styling

- [ ] T225 [P] Create account/orders styles (list view, detail view) (backend/public/css/account/orders.css)
- [ ] T226 [P] Style status badges (pending: yellow, paid: blue, shipped: orange, delivered: green) (backend/public/css/account/status-badge.css)

### Testing (Order Tracking)

- [ ] T227 Unit tests: Order state machine (valid transitions, reject invalid) (backend/tests/unit/models/Order.test.ts)
- [ ] T228 [P] Unit tests: Email template rendering (backend/tests/unit/services/Email.test.ts)
- [ ] T229 Integration tests: Order creation + email sending (backend/tests/integration/routes/checkout.test.ts)
- [ ] T230 [P] Integration tests: Status update + notification email (backend/tests/integration/routes/orders.test.ts)
- [ ] T231 Integration tests: Account dashboard (GET /account/orders) (backend/tests/integration/routes/account.test.ts)
- [ ] T232 E2E tests: Post-purchase email delivery (order confirmation received) (backend/tests/e2e/post-purchase.spec.ts)
- [ ] T233 E2E tests: Dashboard order history (logged-in user views past orders) (backend/tests/e2e/account-orders.spec.ts)
- [ ] T234 E2E tests: Status update notification (order shipped, email received) (backend/tests/e2e/shipment-notification.spec.ts)

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Performance optimization, accessibility audit, security hardening, monitoring

### Performance Optimization

- [ ] T235 [P] Audit Core Web Vitals (LCP, FID, CLS) on all pages (measure locally + staging)
- [ ] T236 [P] Optimize database queries (add indexes, prevent N+1 queries) (backend/src/models/)
- [ ] T237 [P] Implement image compression (serve optimized formats: WebP + JPEG fallback) (backend/public/images/)
- [ ] T238 [P] Enable HTTP caching (set Cache-Control headers for static assets) (backend/src/app.ts)
- [ ] T239 [P] Minify CSS + JavaScript (production build) (build script in package.json)
- [ ] T240 [P] Analyze bundle size (identify bloated dependencies) (npm audit, npm size)

### Accessibility (WCAG 2.1 AA)

- [ ] T241 [P] Audit all pages with axe-core (run automated accessibility checker) (backend/tests/a11y/)
- [ ] T242 [P] Manual keyboard navigation test (Tab through all interactive elements) (QA checklist)
- [ ] T243 [P] Screen reader testing (NVDA/JAWS on Windows, VoiceOver on Mac) (QA checklist)
- [ ] T244 [P] Color contrast audit (all text meets 4.5:1 ratio for normal text) (backend/public/css/)
- [ ] T245 [P] Fix ARIA labels (all icons, buttons have semantic labels) (backend/views/, backend/public/js/)
- [ ] T246 [P] Test form error messages (announced by screen reader) (backend/public/js/web-components/)

### Security Hardening

- [ ] T247 [P] CSRF token validation on all POST/PUT/DELETE endpoints (backend/src/middleware/csrf.ts)
- [ ] T248 [P] Input validation + sanitization (prevent SQL injection, XSS) (backend/src/middleware/)
- [ ] T249 [P] Rate limiting (prevent brute force, API abuse) (backend/src/middleware/rateLimiting.ts)
- [ ] T250 [P] Secure password hashing (bcrypt, salt rounds 10) (backend/src/utils/hashPassword.ts)
- [ ] T251 [P] HTTPS redirect (enforce HTTPS on production) (backend/src/app.ts)
- [ ] T252 [P] Security headers (Strict-Transport-Security, X-Content-Type-Options, etc.) (backend/src/middleware/securityHeaders.ts)
- [ ] T253 [P] SQL injection prevention (parameterized queries, no string concatenation) (backend/src/models/)
- [ ] T254 [P] XSS prevention (escape HTML output, Content-Security-Policy header) (backend/src/middleware/)

### Monitoring & Logging

- [ ] T255 [P] Set up error logging (Sentry or similar) (backend/src/utils/logger.ts)
- [ ] T256 [P] Implement request logging (timestamp, path, status, response time) (backend/src/middleware/logging.ts)
- [ ] T257 [P] Add performance monitoring (track endpoint latencies, slow queries) (backend/src/middleware/performance.ts)
- [ ] T258 [P] Create health check endpoint (GET /health for monitoring) (backend/src/routes/health.ts)
- [ ] T259 [P] Set up Core Web Vitals dashboard (track LCP, FID, CLS over time) (analytics service)

### Measurement & Analytics Infrastructure

**Purpose**: Track success criteria (SC-003, SC-004, SC-006, SC-007, SC-009) for post-launch validation

- [ ] T259a Create advisor adoption analytics (SC-003: track 70%+ usage, impression → click ratio) (backend/src/services/Analytics.ts)
- [ ] T259b [P] Implement cart abandonment tracking (SC-004: identify added-to-cart but not purchased within 24h) (backend/src/models/Recommendation.ts, abandoned_at field)
- [ ] T259c [P] Track error rates by endpoint (SC-006: measure 90%+ first-attempt success, identify high-error flows) (backend/src/middleware/errorTracking.ts)
- [ ] T259d [P] Implement email delivery tracking (SC-007: measure confirmation emails arrive within 5s, webhook from SendGrid) (backend/src/routes/webhooks.ts)
- [ ] T259e [P] Create post-purchase survey system (SC-009: collect satisfaction scores >4.5/5, survey widget in confirmation email) (backend/views/survey.html, backend/src/services/Survey.ts)
- [ ] T259f [P] Add measurement dashboard (visualize all SC metrics over time, weekly reports) (admin/dashboard.html)

### Documentation

- [ ] T260 [P] Write API documentation (endpoint specs, request/response examples) (docs/api.md)
- [ ] T261 [P] Create database schema documentation (entity relationships, indexes) (docs/database.md)
- [ ] T262 [P] Document deployment process (env vars, database init, SSL setup) (docs/deployment.md)
- [ ] T263 [P] Create runbook for common issues (troubleshooting guide) (docs/runbook.md)
- [ ] T264 [P] Document Web Components (how to use, customize) (docs/web-components.md)

### CI/CD Pipeline

- [ ] T265 [P] Set up GitHub Actions for testing (lint, unit tests, E2E tests on PR) (.github/workflows/)
- [ ] T266 [P] Implement automated deployments (staging on PR merge, production on tag) (.github/workflows/)
- [ ] T267 [P] Add performance budgets to CI (fail if LCP >1s, FID >100ms, CLS >0.1) (.github/workflows/)

### Final Testing & QA

- [ ] T268 Comprehensive E2E test run (all browsers: Chrome, Safari, Firefox) (Playwright)
- [ ] T269 [P] Mobile device testing (iOS + Android real devices, not just emulation) (QA devices)
- [ ] T270 [P] Cross-browser testing (Windows, macOS, Linux) (BrowserStack or similar)
- [ ] T271 [P] Accessibility audit + remediation (full WCAG AA compliance) (axe-core + manual)
- [ ] T272 [P] Performance load testing (measure with 100+ concurrent users) (k6 or Artillery)
- [ ] T273 [P] Security penetration testing (check for common vulnerabilities) (OWASP checklist)

### Release & Deployment

- [ ] T274 Create release notes (features, bug fixes, breaking changes) (RELEASE-NOTES.md)
- [ ] T275 [P] Tag release (v1.0.0 in Git, following SemVer) (git tag)
- [ ] T276 [P] Deploy to production (promote from staging, smoke tests pass) (deployment checklist)
- [ ] T277 [P] Monitor production for 24 hours (check error rate, performance metrics) (dashboards)
- [ ] T278 [P] Post-launch communication (email users, announce feature) (marketing)

---

## Phase 9: Future Enhancements (Not in v1 MVP)

These are deferred to v1.1, v2.0, and beyond. Listed here for context.

- [ ] T279 DEFER: Wishlists (users bookmark products without buying)
- [ ] T280 DEFER: Loyalty points (repeat customers earn rewards)
- [ ] T281 DEFER: Promo codes (apply discounts at checkout)
- [ ] T282 DEFER: Gift cards (purchase + apply to orders)
- [ ] T283 DEFER: Subscription orders (auto-reorder every 30 days)
- [ ] T284 DEFER: Reviews with photos (user-uploaded review images)
- [ ] T285 DEFER: Admin dashboard (manage products, orders, customers)
- [ ] T286 DEFER: ID verification (upgrade from self-certification in v2)
- [ ] T287 DEFER: Real-time order tracking (WebSocket status updates)
- [ ] T288 DEFER: Multi-language support (i18n)

---

## Task Dependencies & Execution Strategy

### Dependency Graph

```
Phase 1 (Setup)
    ↓
Phase 2 (Foundation) — BLOCKING
    ↓
Phases 3-7 (User Stories 1-5) — CAN RUN IN PARALLEL AFTER FOUNDATION
    ↓
Phase 8 (Polish & QA) — Must complete story phases first
    ↓
Phase 9 (Release & Launch)
```

### Parallelization Opportunities

**After Phase 2 completes**, these can be worked on simultaneously:

- Task Group 1: Advisor chat (T052-T089)
- Task Group 2: Checkout flow (T090-T142)
- Task Group 3: Product details (T143-T178)
- Task Group 4: Browse fallback (T179-T202)
- Task Group 5: Order tracking (T203-T234)

**Example parallel execution** (if 5 developers):

```
Week 1: Phase 1 Setup (1 dev)
Week 2: Phase 2 Foundation (2 devs)
Week 3-4: Phases 3-5 in parallel (5 devs, one per user story)
Week 5: Phase 8 Polish + Phase 9 Release (5 devs)
```

### Independent MVP Validation

**Minimum Viable Product** (v1.0.0 for launch):

- Phase 1 ✅ Setup complete
- Phase 2 ✅ Foundation complete
- Phase 3 ✅ Advisor + checkout working
- Phase 4 ✅ Partial (checkout core only, payment recovery in 1.1)
- Phase 5 ✅ Order history basic
- Phase 6 ✅ Browse fallback working
- Phase 8 ✅ Core performance + accessibility only
- Phase 9 ✅ Deployment to production

**Post-Launch (v1.1)**:

- Advanced testing (load testing, penetration testing)
- Payment recovery enhancements
- Real-time tracking (WebSocket)
- Admin dashboard

---

## Success Metrics by Phase

| Phase                  | Task Count | Est. Effort | Success Criteria                                                    |
| ---------------------- | ---------- | ----------- | ------------------------------------------------------------------- |
| 1 Setup                | 9          | 1-2 days    | Project structure initialized, all dependencies installed           |
| 2 Foundation           | 50         | 3-5 days    | Database schema deployed, Express server running, 70% test coverage |
| 3 Advisor (P1)       | 38         | 4-6 days    | Advisor greeting, AI responses <3s, recommendations working       |
| 4 Checkout (P1)        | 53         | 5-7 days    | 3-step checkout, <90s completion, payment processing                |
| 5 Product Details (P2) | 36         | 3-4 days    | Product page <1s LCP, reviews loading, comparison working           |
| 6 Browse (P3)          | 24         | 2-3 days    | Category filtering, sorting, pagination working                     |
| 7 Order Tracking (P2)  | 28         | 2-3 days    | Confirmation email, dashboard, status updates                       |
| 8 Polish (QA)          | 44         | 3-4 days    | All performance targets met, WCAG AA passed, security hardened      |

**Total estimated effort**: ~65-90 developer-days (full-time, one developer)

---

## Task Format Summary

All tasks follow this checklist format for clarity:

```
- [ ] [ID] [P?] [Story?] Description with file path
```

Example:

```
- [ ] T065 Create POST /api/advisor endpoint (backend/src/routes/api/advisor.ts)
- [ ] T066 [P] Implement request validation (backend/src/routes/api/advisor.ts)
- [ ] T087 [US1] E2E tests: Full advisor flow (backend/tests/e2e/advisor-discovery.spec.ts)
```

**Legend**:

- T### = Task ID (sequential, in execution order)
- [P] = Parallelizable (can run independently after dependencies)
- [US#] = User Story label (only for user story phases)
- Description + file path = Clear action + location

---

## Next Steps

1. **Review tasks**: Scan this list, identify any gaps or unclear tasks
2. **Prioritize**: Confirm v1 MVP scope (typically Phase 1-4 + select items from 5-7)
3. **Assign**: Distribute tasks by expertise (backend, frontend, QA)
4. **Track**: Use GitHub Issues or Jira to track progress
5. **Execute**: Start Phase 1, unblock Phase 2, parallelize Phases 3-7

---

**Total Tasks**: 288 (including deferred)  
**Core MVP**: ~200 tasks  
**Estimated Duration**: 65-90 developer-days  
**Status**: Ready for implementation ✅
