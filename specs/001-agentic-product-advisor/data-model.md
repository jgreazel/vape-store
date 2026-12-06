# Data Model: Agentic Product Advisor Storefront

**Feature**: Agentic Product Advisor Shopping Experience  
**Plan**: [plan.md](plan.md)  
**Schema Version**: 1.0.0

## Entity Overview

```
User (1) ──── (*) Order
User (1) ──── (*) Review
User (1) ──── (*) Recommendation (history)
Product (1) ──── (*) Review
Product (1) ──── (*) OrderItem
Product (1) ──── (*) Recommendation
Order (1) ──── (*) OrderItem
```

---

## User

**Purpose**: Store user profile, authentication state, preferences, order history

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  last_login TIMESTAMP,
  guest BOOLEAN DEFAULT true
);

CREATE INDEX idx_users_email ON users(email);
```

**Attributes**:

- `id`: Unique identifier (UUID)
- `email`: User email (required; unique for account lookups)
- `password_hash`: Hashed password (if creating account post-purchase; nullable for guests)
- `created_at`: Account creation timestamp
- `updated_at`: Last profile update timestamp
- `last_login`: Last successful login (for returning customer detection)
- `guest`: Boolean (true = guest checkout, false = registered account)

**Validation Rules**:

- Email must be valid format (RFC 5322)
- Password (if set) must be 12+ chars, include upper/lower/digit/symbol

---

## Product

**Purpose**: Store product catalog (15-25 SKUs), specs, pricing

```sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  sku VARCHAR(50) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  description TEXT NOT NULL,
  category VARCHAR(20) NOT NULL, -- 'coffee' | 'tea'
  origin VARCHAR(100), -- e.g. 'Ethiopia', 'Colombia', 'Darjeeling'
  roast_level VARCHAR(20), -- 'light' | 'medium' | 'dark' (coffee only; NULL for tea)
  caffeine_level VARCHAR(20) NOT NULL, -- 'none' | 'low' | 'medium' | 'high'
  flavor_profile VARCHAR(255) NOT NULL,
  brew_methods JSON DEFAULT '[]', -- e.g. ["pour-over", "espresso"]
  price_cents INT NOT NULL, -- stored as cents to avoid floating point
  inventory_count INT DEFAULT 0,
  images JSON DEFAULT '[]', -- array of image URLs
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  discontinued BOOLEAN DEFAULT false
);

CREATE INDEX idx_products_sku ON products(sku);
CREATE INDEX idx_products_category ON products(category);
CREATE INDEX idx_products_caffeine ON products(caffeine_level);
CREATE INDEX idx_products_flavor ON products(flavor_profile);
```

**Attributes**:

- `id`: Product UUID
- `sku`: Stock keeping unit (e.g., COF-ETH-LR-12 = coffee, Ethiopia, light roast, 12 oz)
- `name`: Product name (e.g., "Sunrise Ethiopia Light Roast")
- `description`: Honest product description (no unsubstantiated health or wellness claims)
- `category`: Product category (coffee or tea)
- `origin`: Growing region or country of origin
- `roast_level`: Roast (light, medium, dark); NULL for tea
- `caffeine_level`: Caffeine (none, low, medium, high); decaf coffee and herbal tea are `none`
- `flavor_profile`: Flavor category (Fruity, Floral, Chocolatey, Nutty, Earthy, Spiced)
- `brew_methods`: JSON array of recommended brew methods (espresso, pour-over, French press, cold brew, loose-leaf steep)
- `price_cents`: Price in cents (e.g., 1999 = $19.99)
- `inventory_count`: Current stock
- `images`: JSON array of high-res image URLs
- `created_at`: Product added to catalog
- `updated_at`: Last price/description update
- `discontinued`: Soft delete flag

**Validation Rules**:

- SKU must be unique and alphanumeric
- Price must be > 0
- Category must be 'coffee' or 'tea'
- roast_level required when category = 'coffee', NULL when category = 'tea'
- caffeine_level must be one of none/low/medium/high
- Description must not contain unsubstantiated health claims
- Inventory count must be ≥ 0

---

## Order

**Purpose**: Customer order tracking, fulfillment state machine

```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_number VARCHAR(50) UNIQUE NOT NULL, -- human-readable (ORD-20260507-001)
  user_id UUID REFERENCES users(id),
  user_email VARCHAR(255), -- denormalized for tracking emails
  status VARCHAR(50) DEFAULT 'pending', -- pending, paid, shipped, delivered, returned, failed
  total_cents INT NOT NULL,
  billing_address_id UUID REFERENCES addresses(id),
  shipping_address_id UUID REFERENCES addresses(id),
  shipping_method VARCHAR(50) DEFAULT 'standard', -- standard, express, overnight
  tracking_number VARCHAR(100),
  payment_intent_id VARCHAR(255), -- Stripe payment intent ID
  created_at TIMESTAMP DEFAULT now(),
  paid_at TIMESTAMP,
  shipped_at TIMESTAMP,
  delivered_at TIMESTAMP,
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_email ON orders(user_email);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created ON orders(created_at);
```

**Attributes**:

- `id`: Order UUID
- `order_number`: Human-readable order ID (e.g., ORD-20260507-001)
- `user_id`: Link to user (nullable for guest orders; use email instead)
- `user_email`: Email for transactional emails (denormalized for reliability)
- `status`: Order state (see state machine below)
- `total_cents`: Order total in cents (sum of items + shipping - discounts)
- `billing_address_id`: FK to addresses table
- `shipping_address_id`: FK to addresses table
- `shipping_method`: Delivery option (standard, express, overnight)
- `tracking_number`: Carrier tracking number (once shipped)
- `payment_intent_id`: Stripe payment intent (for reconciliation)
- `created_at`, `paid_at`, `shipped_at`, `delivered_at`: Timestamps for each stage
- `updated_at`: Last status change

**State Machine**:

```
pending → paid → shipped → delivered
  ↓        ↓                    ↓
 failed  failed              returned
```

**Validation Rules**:

- Total must equal sum of items + shipping - discounts
- Status transitions follow state machine above only
- Once paid_at is set, status cannot return to pending
- Tracking number required before status=shipped

---

## OrderItem

**Purpose**: Line items in an order (product + quantity)

```sql
CREATE TABLE order_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id UUID NOT NULL REFERENCES products(id),
  quantity INT NOT NULL DEFAULT 1,
  price_cents INT NOT NULL, -- snapshot of product price at time of purchase
  created_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_order_items_order_id ON order_items(order_id);
```

**Attributes**:

- `id`: Line item UUID
- `order_id`: FK to orders (cascade delete)
- `product_id`: FK to products
- `quantity`: Quantity ordered (usually 1 per Advisor → product flow)
- `price_cents`: Price at time of purchase (historical record)
- `created_at`: Item creation timestamp

**Validation Rules**:

- Quantity must be ≥ 1
- Price must match product price at time of order creation

---

## Review

**Purpose**: Customer reviews and ratings (post-purchase)

```sql
CREATE TABLE reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id),
  user_id UUID REFERENCES users(id),
  user_email VARCHAR(255), -- if guest
  rating INT NOT NULL, -- 1-5 stars
  title VARCHAR(255),
  text TEXT,
  helpful_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now(),
  moderated BOOLEAN DEFAULT false,
  moderation_notes TEXT
);

CREATE INDEX idx_reviews_product_id ON reviews(product_id);
CREATE INDEX idx_reviews_rating ON reviews(rating);
```

**Attributes**:

- `id`: Review UUID
- `product_id`: FK to products
- `user_id`: FK to users (nullable for guest reviews)
- `user_email`: Guest review email (denormalized)
- `rating`: 1-5 star rating
- `title`: Review headline (e.g., "Perfect flavor!")
- `text`: Review body (max 500 chars)
- `helpful_count`: Vote count (users can mark "helpful")
- `created_at`: Review timestamp
- `updated_at`: Edit timestamp
- `moderated`: Boolean (false = pending review, true = approved)
- `moderation_notes`: Admin notes on moderation decision

**Validation Rules**:

- Rating must be 1-5
- Title max 255 chars
- Text max 500 chars
- Review can only be created once user purchases product (enforce in app)

---

## Recommendation

**Purpose**: AI product advisor recommendation history and conversion tracking (impression → click → cart → purchase); enables cart abandonment tracking and advisor effectiveness measurement

```sql
CREATE TABLE recommendations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id VARCHAR(100) NOT NULL, -- session cookie/ID
  user_id UUID REFERENCES users(id),
  user_email VARCHAR(255), -- denormalized for analytics
  user_inputs JSON NOT NULL, -- advisor Q&A responses (e.g., {"brew_method": "pour-over", "caffeine": "high"})
  recommended_products JSON NOT NULL, -- array of {product_id, relevance_score} ranked by relevance
  impressed_at TIMESTAMP DEFAULT now(), -- when recommendation shown to user
  clicked_product_id UUID REFERENCES products(id),
  clicked_at TIMESTAMP,
  added_to_cart_at TIMESTAMP,
  purchased_product_id UUID REFERENCES products(id),
  purchased_at TIMESTAMP,
  abandoned_at TIMESTAMP, -- if added to cart but not purchased within 24h
  created_at TIMESTAMP DEFAULT now(),
  updated_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_recommendations_user_id ON recommendations(user_id);
CREATE INDEX idx_recommendations_session_id ON recommendations(session_id);
CREATE INDEX idx_recommendations_email ON recommendations(user_email);
CREATE INDEX idx_recommendations_status ON recommendations(clicked_at, purchased_at, abandoned_at);
```

**Attributes**:

- `id`: Recommendation record UUID
- `session_id`: Browser session identifier (for analytics)
- `user_id`: FK to users (if logged in; nullable for guests)
- `user_inputs`: JSON of advisor conversation (what user said/selected)
- `recommended_products`: Ranked list of product IDs suggested by AI
- `clicked_product_id`: If user clicked a recommendation
- `purchased_product_id`: If user purchased from a recommendation (success metric)
- `created_at`: Recommendation timestamp

**Validation Rules**:

- user_inputs must be valid JSON
- recommended_products must be array of valid product IDs
- At least 2 products recommended (per spec: 2-3)

---

## Address

**Purpose**: Billing/shipping addresses for checkout

```sql
CREATE TABLE addresses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  type VARCHAR(50), -- 'billing' or 'shipping'
  street_line1 VARCHAR(255) NOT NULL,
  street_line2 VARCHAR(255),
  city VARCHAR(100) NOT NULL,
  state_province VARCHAR(100) NOT NULL,
  postal_code VARCHAR(20) NOT NULL,
  country VARCHAR(100) DEFAULT 'US',
  is_default BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_addresses_user_id ON addresses(user_id);
```

**Attributes**:

- `id`: Address UUID
- `user_id`: FK to users (for saved addresses)
- `type`: 'billing' or 'shipping'
- `street_line1`, `street_line2`: Address lines
- `city`, `state_province`, `postal_code`, `country`: Address components
- `is_default`: Pre-fill flag for returning customers
- `created_at`: When address was saved

**Validation Rules**:

- street_line1 required
- city, state_province, postal_code required
- Valid US state/province code (if applicable)
- Postal code format validation

---

## Database Indexing Strategy

**Performance Targets**: <100ms median query time

| Table           | Index                       | Reason                                             |
| --------------- | --------------------------- | -------------------------------------------------- |
| users           | email, last_login           | Fast lookup by email; identify returning customers |
| products        | sku, category, caffeine, flavor | Advisor filtering; category browsing         |
| orders          | user_id, status, created_at | User order history; order status dashboard         |
| order_items     | order_id                    | Join to fetch order items                          |
| reviews         | product_id, rating          | Product detail page review loading                 |
| recommendations | user_id, session_id         | Analytics; conversion tracking                     |

---

## Query Optimization Notes

### Critical Queries (Targeted for <50ms)

1. **Advisor discovery**: Fetch 2-3 products by category + caffeine + flavor → `SELECT * FROM products WHERE category = ? AND caffeine_level = ? AND flavor_profile = ? AND inventory_count > 0 LIMIT 3`
2. **Checkout load**: Fetch user's last address + order total → `SELECT a.* FROM addresses a WHERE a.user_id = ? AND a.is_default = true LIMIT 1`
3. **Product detail**: Fetch product + reviews → `SELECT p.*, COUNT(r.id) as review_count FROM products p LEFT JOIN reviews r ON p.id = r.product_id WHERE p.id = ?`
4. **Order tracking**: Fetch order + items → `SELECT o.*, json_agg(json_build_object('product_id', oi.product_id, 'qty', oi.quantity)) as items FROM orders o LEFT JOIN order_items oi ON o.id = oi.order_id WHERE o.id = ?`

All queries use indexes; N+1 queries avoided via JOINs or aggregation.

---

## Schema Versioning

**Version 1.0.0**: Initial MVP schema (2026-05-07)

- 7 tables: users, products, orders, order_items, reviews, recommendations, addresses
- No soft deletes except products.discontinued
- Migration: `001-init.sql` in `/backend/migrations/`

**Future (v2.0.0)**:

- Wishlists table (user-to-product bookmarks)
- Loyalty points table (repeat customer rewards)
- Inventory audit log (track restocks)
- AI conversation history (persist chat logs for analytics)
