# API Contract: Advisor Service

**Version**: 1.0.0  
**Feature**: Agentic Product Advisor Shopping Experience  
**Integration**: OpenAI API (or Anthropic Claude)

## Overview

The Advisor API provides stateless, conversational AI guidance for users to discover products. This is a **server-side API** (not exposed to browser directly). Express.js calls this API, processes responses, and streams them to the client via WebSocket or Server-Sent Events.

---

## POST `/api/advisor`

**Purpose**: Send user message to AI product advisor, get product recommendations

**Request**:

```json
{
  "session_id": "sess_abc123",
  "user_message": "I want something bright and fruity for my pour-over",
  "conversation_history": [
    {
      "role": "assistant",
      "content": "Hi, I'm your coffee & tea advisor. What are you in the mood for today?"
    },
    { "role": "user", "content": "Just browsing for something new" }
  ],
  "known_products": [
    {
      "id": "prod_1",
      "name": "Sunrise Ethiopia Light Roast",
      "category": "coffee",
      "roast_level": "light",
      "caffeine_level": "high",
      "flavor": "Fruity/Floral",
      "brew_methods": ["pour-over", "drip"],
      "price": 18.5
    }
    // ... up to 25 products
  ]
}
```

**Response** (streaming):

```json
{
  "response": "Nice! I'd recommend trying our Sunrise Ethiopia Light Roast - it has bright blueberry and jasmine notes that really shine in a pour-over.",
  "recommended_products": [
    {
      "product_id": "prod_1",
      "relevance_score": 0.95
    },
    {
      "product_id": "prod_3",
      "relevance_score": 0.87
    }
  ],
  "next_question": "Do you take your coffee black, or with milk?",
  "conversation_end": false
}
```

**Status Codes**:

- `200 OK`: Response generated successfully
- `400 Bad Request`: Invalid user_message or conversation_history format
- `429 Too Many Requests`: Rate limited (max 100 requests/min per session)
- `500 Internal Server Error`: AI API failure (graceful fallback to category browse)

**Performance SLA**: Response start within 3 seconds (including network latency)

**Error Handling**:

```json
{
  "error": "AI service temporarily unavailable",
  "fallback": "browse_products",
  "message": "Let me show you our product categories instead"
}
```

---

## Streaming Strategy

**Client-side Implementation** (Web Component):

1. Client sends user message via fetch to Express `/api/advisor`
2. Express calls OpenAI API server-side
3. Express streams response back via Server-Sent Events (SSE)
4. Browser displays typing indicator immediately
5. Response streamed word-by-word as it arrives (streaming LLM completion)
6. Recommended products populated as response arrives

**Why Server-Side?**

- API keys never exposed to browser
- Latency amortized (server call + stream = faster perceived response)
- Fallback easier if AI unavailable
- Recommendation ranking done server-side

---

## Conversation Management

**Session Scope** (v1):

- Single browsing session = stateless
- Conversation history passed in each request (no server storage)
- Max 10 exchanges before conversation ends (prevent loops)
- Returning customers get personalized greeting but same discovery flow

**v2 Future**:

- Persist conversation history for logged-in users
- Cross-session context (if user returned 3 months later)
- Personalized advisor preferences learned from history

---

## Product Recommendation Algorithm (Server-Side, Real-Time)

**Approach**: AI-driven preference extraction + deterministic server-side ranking

```javascript
function recommend(user_message, conversation_history, all_products) {
  // Step 1: Parse user input for preference signals:
  const preferences = parseUserInput(user_message);
  // - brew method (espresso, pour-over, French press, cold brew, loose-leaf steep)
  // - flavor preference (fruity, floral, chocolatey, nutty, earthy, spiced)
  // - caffeine level (none/decaf, low, medium, high)
  // - budget constraint (if mentioned, e.g., "under $30")
  // - inventory requirement (must be in stock)

  // Step 2: Score products against preferences
  const scored_products = all_products
    .filter((p) => p.available && p.in_stock) // exclude out-of-stock
    .map((p) => ({
      product_id: p.id,
      brew_method_match: calculateBrewMethodMatch(
        p.brew_methods,
        preferences.brew_method,
      ),
      flavor_match: calculateFlavorMatch(p.flavor_profile, preferences.flavor),
      caffeine_match: calculateCaffeineMatch(p.caffeine_level, preferences.caffeine),
      budget_match: preferences.budget
        ? p.price <= preferences.budget
          ? 1.0
          : 0.5
        : 1.0,
      user_feedback_boost: getProductRating(p.id), // avg review score 0-1.0
      popularity_boost: getProductPopularity(p.id), // clicks/purchases trending
      // Final relevance = weighted average of all factors
      relevance_score:
        brew_method_match * 0.3 +
        flavor_match * 0.25 +
        caffeine_match * 0.2 +
        budget_match * 0.1 +
        user_feedback_boost * 0.1 +
        popularity_boost * 0.05,
    }))
    .sort((a, b) => b.relevance_score - a.relevance_score);

  // Step 3: Return top 2-3 products with scores
  return scored_products.slice(0, 3).map((p) => ({
    product_id: p.product_id,
    relevance_score: p.relevance_score,
  }));
}
```

**Scoring Factors**:

- **Brew Method Match** (30%): Product is recommended for the shopper's brew method, scaled 0-1.0
- **Flavor Match** (25%): Keyword match on flavor profile
- **Caffeine Match** (20%): Distance between product caffeine level and stated preference (none/low/medium/high)
- **Budget Match** (10%): 1.0 if within budget, 0.5 if over
- **User Feedback** (10%): Product rating (avg review score) boosts score
- **Popularity** (5%): Trending products (recent clicks/purchases) slight boost

**Real-Time Execution**: Algorithm runs server-side in ProductAdvisor service (T062) after AI extracts preferences. No pre-computation; stateless per session.

---

## Fallback Behavior

If AI service is unavailable:

1. Express returns `fallback: "browse_products"` in response
2. Client displays category/filter UI instead
3. User can browse normally without Advisor
4. No transaction lost (seamless UX)

Example fallback response:

```json
{
  "error": "The advisor is unavailable right now",
  "fallback": "browse_products",
  "fallback_ui": {
    "categories": [
      { "name": "Dark Roasts", "filter": "roast_level = 'dark'" },
      { "name": "Decaf & Caffeine-Free", "filter": "caffeine_level = 'none'" },
      { "name": "New Arrivals", "filter": "created_at > now() - 7 days" }
    ]
  }
}
```

---

## Rate Limiting & Cost Control

**Rate Limits**:

- 100 requests/minute per session_id (prevent abuse)
- 1000 requests/minute globally
- Burst limit: 10 requests in 1 second (allows rapid user clicks)

**Cost Optimization**:

- Cache product catalog in-memory (updated every 5 min)
- Reuse conversation context (don't re-process old exchanges)
- OpenAI API model: `gpt-4-turbo` or `gpt-3.5-turbo` (cheaper option, ~$0.002/request)
- Daily budget: ~$100 for 50k active sessions

---

## Monitoring & Observability

**Metrics to Track**:

- Average response latency (target <3s)
- AI API error rate (target <1%)
- Fallback engagement (% users who see category browse)
- Recommendation click-through rate (target >60%)
- Purchase conversion from recommendation (target >30%)

**Logging**:

```
[2026-05-07 14:32:15] advisor_request session_id=sess_abc user_message="fruity pour-over" response_time=2.1s products_recommended=3 fallback=false
[2026-05-07 14:32:18] advisor_click session_id=sess_abc product_id=prod_1
[2026-05-07 14:33:00] advisor_purchase session_id=sess_abc product_id=prod_1 order_id=ord_xyz
```

---

## Testing Strategy

**Unit Tests**:

- Parse user input correctly (brew method/flavor/caffeine detection)
- Ranking algorithm produces consistent results
- Fallback triggered on API failure

**Integration Tests**:

- End-to-end: user message → AI response → product recommendations → click product → add to cart
- Rate limiting enforced
- Session timeout after 1 hour inactivity

**E2E Tests (Playwright)**:

- Mobile: Advisor on 3G network (simulate latency)
- Desktop: Keyboard navigation (type message, Tab to products, click)
- Accessibility: Screen reader announces recommendations
