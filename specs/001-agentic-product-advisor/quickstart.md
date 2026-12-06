# Quick Start: Agentic Product Advisor Development

**Feature**: Agentic Product Advisor Shopping Experience  
**Plan**: [plan.md](plan.md)  
**Data Model**: [data-model.md](data-model.md)

---

## Project Overview

This is a server-side rendered (SSR) e-commerce storefront for specialty coffee & tea with an AI product advisor conversational interface. Built with Node.js + Express + PostgreSQL + native Web Components.

**Tech Stack**:

- Backend: Express.js (server-side rendering)
- Database: PostgreSQL 14+
- Frontend: Native Web Components (no frameworks)
- AI: OpenAI/Anthropic API integration
- Payment: Stripe
- Testing: Vitest (unit), Playwright (E2E)

**Architecture Principles**:

- ✅ Server renders all HTML (progressive enhancement)
- ✅ Forms work without JavaScript (graceful degradation)
- ✅ Native Web Components for interactivity (no React/Vue/Angular)
- ✅ Mobile-first, <1s LCP target
- ✅ 3-step checkout, <90s target

---

## Development Environment Setup

### 1. Prerequisites

```bash
# Required versions
node --version        # 18.x or higher
npm --version        # 8.x or higher
psql --version       # 14.x or higher

# Optional but recommended
nvm use 18            # Use Node Version Manager
```

### 2. Clone & Install

```bash
cd /path/to/storefront
npm install

# Verify all dependencies installed
npm list | head -20
```

### 3. Environment Configuration

**Create `.env` file** (copy from `.env.example`):

```env
# Server
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/storefront
DATABASE_POOL_SIZE=10

# AI Product Advisor
OPENAI_API_KEY=sk_test_...
OPENAI_MODEL=gpt-4-turbo  # or gpt-3.5-turbo for cost savings

# Stripe Payment
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_test_...

# Email
SENDGRID_API_KEY=SG...  # for order confirmation emails
SENDGRID_FROM_EMAIL=orders@example-storefront.com

# Analytics
GOOGLE_ANALYTICS_ID=G-...
```

### 4. Database Setup

**Initialize PostgreSQL**:

```bash
# Create database
createdb storefront

# Create tables
psql storefront < backend/migrations/001-init.sql

# Verify tables
psql storefront -c "\\dt"
# Should show: users, products, orders, order_items, reviews, recommendations, addresses
```

**Seed sample products** (optional):

```bash
node backend/scripts/seed-products.js
# Inserts 15 sample SKUs into products table
```

### 5. Start Development Server

```bash
npm run dev
# Expected output:
# ✓ Server running at http://localhost:3000
# ✓ Database connected (storefront)
# ✓ Stripe test keys configured
```

**Test it**:

```bash
curl http://localhost:3000/
# Should return HTML with advisor interface
```

---

## First Feature Walkthrough: Advisor Chat

### Goal

User lands on homepage → sees AI product advisor greeting → answers 2-3 questions → receives product recommendations → clicks product → views detail → adds to cart

### Files Involved

```
backend/src/
├── routes/index.ts              # GET / (homepage + advisor interface)
├── api/advisor.ts             # POST /api/advisor (AI conversation)
└── services/ProductAdvisor.ts      # OpenAI integration

backend/views/
└── home.html                    # Homepage with advisor Web Component

backend/public/js/web-components/
└── advisor-chat.js            # <advisor-chat> component
```

### Step-by-Step

**1. Start server**:

```bash
npm run dev
```

**2. Open browser**: http://localhost:3000

You should see:

- Homepage with "Welcome to [Store Name]" heading
- `<advisor-chat>` component showing greeting
- "Hi, I'm your coffee & tea advisor. What are you in the mood for today?" message
- Text input field + Send button

**3. Send message from browser**:

```
User: "I want something bright for my pour-over"
```

Advisor responds (after ~2-3 second delay):

```
Assistant: "Great choice of brewer. A couple of quick follow-ups:
do you lean fruity and floral, or chocolatey and nutty?"
```

**4. Follow-up questions**:

```
User: "Fruity, definitely"
Assistant: "Perfect! Here are my top 3 picks for you..."
```

Displays:

- 3 product cards with images, name, roast/caffeine level, price
- "Tell me more →" link on each

**5. Click product**:
Clicking "Tell me more" navigates to product detail page:

- Full product description
- Reviews section
- "Add to Cart" button

**6. Add to cart**:
Clicking "Add to Cart":

- Shows confirmation toast: "✓ Added to cart"
- Updates cart badge (top right): "(1)"
- Offers: "View Cart →" or "Keep Shopping →"

### Code Review

**`advisor-chat.js`** (Web Component):

```javascript
class AdvisorChat extends HTMLElement {
  connectedCallback() {
    this.render();
    this.setupEventListeners();
  }

  async sendMessage() {
    const userMessage = this.input.value;
    this.input.value = "";

    // Show typing indicator
    this.showTyping();

    // Call server API
    const response = await fetch("/api/advisor", {
      method: "POST",
      body: JSON.stringify({
        session_id: this.sessionId,
        user_message: userMessage,
        conversation_history: this.history,
      }),
    });

    const data = await response.json();

    // Append to conversation
    this.appendMessage("assistant", data.response);

    // Display recommended products
    if (data.recommended_products) {
      this.displayRecommendations(data.recommended_products);
    }
  }
}

customElements.define("advisor-chat", AdvisorChat);
```

**`backend/api/advisor.ts`** (Server):

```typescript
router.post("/api/advisor", async (req, res) => {
  const { session_id, user_message, conversation_history } = req.body;

  try {
    // Call OpenAI with conversation history
    const aiResponse = await openai.chat.completions.create({
      model: "gpt-4-turbo",
      messages: [
        {
          role: "system",
          content: "You are a friendly specialty coffee & tea advisor. Recommend only products from the catalog provided...",
        },
        ...conversation_history,
        { role: "user", content: user_message },
      ],
    });

    // Extract recommendation products from response
    const recommendations = parseRecommendations(aiResponse);

    // Return to client
    res.json({
      response: aiResponse.choices[0].message.content,
      recommended_products: recommendations,
      conversation_end: false,
    });
  } catch (error) {
    res.status(500).json({
      error: "AI service unavailable",
      fallback: "browse_products",
    });
  }
});
```

---

## Running Tests Locally

### Unit Tests

```bash
# Run all unit tests
npm run test:unit

# Watch mode (re-run on file change)
npm run test:unit -- --watch

# Coverage report
npm run test:unit -- --coverage
```

Example unit test:

```typescript
describe("recommendationRanking", () => {
  it("should rank Sunrise Ethiopia highest for fruity + pour-over", () => {
    const prefs = { flavor: "fruity", brew_method: "pour-over" };
    const scored = rankProducts(allProducts, prefs);

    expect(scored[0].name).toBe("Sunrise Ethiopia Light Roast");
    expect(scored[0].score).toBeGreaterThan(0.9);
  });
});
```

### Integration Tests

```bash
# Test API endpoints
npm run test:integration

# Specific endpoint
npm run test:integration -- advisor-api.test.ts
```

### E2E Tests (Playwright)

```bash
# Install browser dependencies (one-time)
npx playwright install

# Run E2E tests
npm run test:e2e

# Watch mode (useful for debugging)
npm run test:e2e -- --watch

# Specific test
npm run test:e2e -- user-journey.spec.ts

# Debug mode (interactive)
npm run test:e2e -- --debug
```

Example E2E test:

```typescript
test("Full user journey: discovery → checkout", async ({ page }) => {
  // 1. Navigate to homepage
  await page.goto("http://localhost:3000");

  // 2. See advisor greeting
  const greeting = await page.locator("advisor-chat").textContent();
  expect(greeting).toContain("Hi, I'm your coffee & tea advisor");

  // 3. Send message
  await page.fill('input[type="text"]', "fruity pour-over");
  await page.click('button:has-text("Send")');

  // 4. Wait for recommendations
  await page.waitForSelector("product-card");
  const cards = await page.locator("product-card").count();
  expect(cards).toBeGreaterThanOrEqual(2);

  // 5. Click first product
  await page.click('product-card:nth-child(1) >> "Tell me more"');

  // 6. Verify product detail page
  await expect(page).toHaveURL(/\/products\/\w+/);

  // 7. Add to cart
  await page.click('button:has-text("Add to Cart")');

  // 8. Proceed to checkout
  await page.click('a:has-text("Proceed to Checkout")');

  // 9. Fill billing form (3-step checkout)
  await page.fill('input[name="street_line1"]', "123 Main St");
  await page.fill('input[name="city"]', "Denver");
  // ... etc

  // 10. Measure checkout time
  const checkoutTime = Date.now() - startTime; // should be < 90s
  expect(checkoutTime).toBeLessThan(90000);
});
```

---

## Deployment Checklist

Before deploying to production:

- [ ] **Database**: Run migrations on production

  ```bash
  psql $DATABASE_URL < backend/migrations/001-init.sql
  ```

- [ ] **Environment**: Set all env vars (Stripe keys, OpenAI key, etc.)

  ```bash
  heroku config:set STRIPE_SECRET_KEY=sk_live_...
  ```

- [ ] **Tests**: 100% pass rate

  ```bash
  npm run test
  ```

- [ ] **Performance**: Validate Core Web Vitals

  ```bash
  npm run build  # Build for production
  npm run start  # Start server
  # Lighthouse audit: LCP <1s, FID <100ms, CLS <0.1
  ```

- [ ] **Security**: HTTPS enabled, CSRF tokens active

  ```bash
  # Check SSL certificate
  curl -I https://example-storefront.com
  # Should show: Strict-Transport-Security header
  ```

- [ ] **Accessibility**: WCAG AA passed

  ```bash
  npm run audit:a11y
  # axe-core scan should show 0 violations
  ```

- [ ] **Monitoring**: Sentry + Web Vitals tracking enabled

  ```bash
  # Check Sentry connection
  curl https://example-storefront.com/health
  # Should respond 200 OK
  ```

- [ ] **Load Testing**: 100+ concurrent users (optional)
  ```bash
  npm run load-test  # Artillery script
  # Should show: p95 <2s, error rate <1%
  ```

---

## Key Files Reference

| File                                                 | Purpose                               |
| ---------------------------------------------------- | ------------------------------------- |
| `backend/src/app.ts`                                 | Express entry point, middleware setup |
| `backend/src/routes/index.ts`                        | Homepage + advisor interface        |
| `backend/src/api/advisor.ts`                       | AI conversation endpoint              |
| `backend/public/js/web-components/advisor-chat.js` | Chat UI component                     |
| `backend/views/home.html`                            | Homepage template                     |
| `backend/migrations/001-init.sql`                    | Database schema                       |
| `backend/services/ProductAdvisor.ts`                    | OpenAI integration                    |
| `backend/services/StripePayment.ts`                  | Stripe integration                    |
| `tests/e2e/user-journey.spec.ts`                     | E2E checkout test                     |

---

## Troubleshooting

**Q: "Cannot connect to database"**

```
A: Check DATABASE_URL in .env
  psql $DATABASE_URL -c "SELECT 1"
  Should return: (1 row)
```

**Q: "OpenAI API key invalid"**

```
A: Verify OPENAI_API_KEY in .env
  echo $OPENAI_API_KEY | wc -c
  Should be ~50 characters (sk_test_... format)
```

**Q: "Advisor not responding (3+ second delay)"**

```
A: Check network latency to OpenAI
  curl -I https://api.openai.com
  If slow, consider using gpt-3.5-turbo (faster, cheaper)
```

**Q: "Tests failing locally but not in CI"**

```
A: Environment mismatch
  npm ci  # Install exact versions from package-lock.json
  NODE_ENV=test npm run test
```

---

## Performance Validation

**Before Each Deploy**, run:

```bash
npm run perf-check
# Should output:
# ✓ LCP: 0.8s (target <1s)
# ✓ FID: 45ms (target <100ms)
# ✓ CLS: 0.05 (target <0.1)
# ✓ Checkout time: 72s (target <90s)
# ✓ Advisor response: 2.1s (target <3s)
```

If any metric fails, investigate + fix before deploy.

---

## Next Steps

1. **Run locally**: `npm run dev` → http://localhost:3000
2. **Try advisor**: Send a message, see recommendations
3. **Explore code**: Open `backend/src/api/advisor.ts`, understand AI integration
4. **Run tests**: `npm run test:e2e` → full checkout flow test
5. **Read data model**: [data-model.md](data-model.md) → understand database schema
6. **Read API contracts**: `/contracts/` → understand endpoint specs

---

## Support & Questions

- **Code questions**: See inline comments in `backend/src/`
- **Architecture questions**: See [plan.md](plan.md)
- **Data questions**: See [data-model.md](data-model.md)
- **API questions**: See `/contracts/*.md`
