# API Contract: Product Service

**Version**: 1.0.0  
**Feature**: Agentic Product Advisor Shopping Experience  
**Responsibility**: Product catalog, filtering, detail views

---

## GET `/api/products`

**Purpose**: Fetch product catalog with optional filtering

**Query Parameters**:

```
?category=coffee    -- Filter by category (coffee, tea)
&roast=light,medium -- Filter by roast level (comma-separated; coffee only)
&caffeine=none,low  -- Filter by caffeine level (comma-separated)
&flavor=fruity      -- Filter by flavor category
&sort=price-asc     -- Sort by: price-asc, price-desc, name, newest
&limit=20           -- Max results (default 25)
&offset=0           -- Pagination offset
```

**Response**:

```json
{
  "products": [
    {
      "id": "prod_1",
      "sku": "COF-ETH-LR-12",
      "name": "Sunrise Ethiopia Light Roast",
      "description": "Washed Ethiopian coffee with blueberry and jasmine notes...",
      "category": "coffee",
      "origin": "Ethiopia",
      "roast_level": "light",
      "caffeine_level": "high",
      "brew_methods": ["pour-over", "drip"],
      "flavor_profile": "Fruity/Floral",
      "price": 18.5,
      "inventory_count": 42,
      "images": [
        "https://cdn.example.com/products/eth-light-1.jpg",
        "https://cdn.example.com/products/eth-light-2.jpg"
      ],
      "rating": 4.7,
      "review_count": 18
    }
    // ... more products
  ],
  "total_count": 156,
  "limit": 20,
  "offset": 0,
  "filters_available": {
    "category": ["coffee", "tea"],
    "roast_level": ["light", "medium", "dark"],
    "caffeine_level": ["none", "low", "medium", "high"],
    "flavor_profile": ["Fruity", "Floral", "Chocolatey", "Nutty", "Earthy", "Spiced"]
  }
}
```

**Status Codes**:

- `200 OK`: Products returned
- `400 Bad Request`: Invalid filter/sort parameter
- `500 Internal Server Error`: Database error

**Performance**: Response <500ms (cached product list)

---

## GET `/api/products/:product_id`

**Purpose**: Fetch detailed product information with reviews

**Response**:

```json
{
  "id": "prod_1",
  "sku": "COF-ETH-LR-12",
  "name": "Sunrise Ethiopia Light Roast",
  "description": "Our bestselling single-origin light roast...",
  "category": "coffee",
  "origin": "Ethiopia",
  "roast_level": "light",
  "caffeine_level": "high",
  "brew_methods": ["pour-over", "drip"],
  "flavor_profile": "Fruity/Floral",
  "price": 18.5,
  "inventory_count": 42,
  "images": [
    "https://cdn.example.com/products/eth-light-1.jpg",
    "https://cdn.example.com/products/eth-light-2.jpg",
    "https://cdn.example.com/products/eth-light-3.jpg"
  ],
  "rating": 4.7,
  "review_count": 18,
  "reviews": [
    {
      "id": "rev_1",
      "author": "user@example.com",
      "rating": 5,
      "title": "Perfect flavor!",
      "text": "This is exactly what I was looking for...",
      "helpful_count": 12,
      "created_at": "2026-04-15T10:30:00Z"
    }
    // ... more reviews (paginated)
  ],
  "related_products": [
    {
      "id": "prod_3",
      "name": "Kenya AA Medium Roast",
      "price": 18.5,
      "image": "https://cdn.example.com/products/kenya-med.jpg"
    }
  ]
}
```

**Status Codes**:

- `200 OK`: Product details returned
- `404 Not Found`: Product ID doesn't exist
- `500 Internal Server Error`: Database error

**Performance**: Response <300ms

---

## GET `/api/products/:product_id/reviews`

**Purpose**: Fetch paginated reviews for a product (optional, for detail page)

**Query Parameters**:

```
?sort=helpful       -- Sort by: helpful, recent, rating-high, rating-low
&limit=10           -- Reviews per page
&page=1             -- Page number
```

**Response**:

```json
{
  "reviews": [
    {
      "id": "rev_1",
      "author": "anon_user",
      "rating": 5,
      "title": "Perfect flavor!",
      "text": "This is exactly what I was looking for. Bright, fruity and great as a pour-over.",
      "helpful_count": 12,
      "created_at": "2026-04-15T10:30:00Z"
    }
  ],
  "total_count": 18,
  "page": 1,
  "limit": 10,
  "pages": 2
}
```

**Performance**: Response <300ms (reviews indexed by product_id + rating)

---

## POST `/api/products/:product_id/reviews` (v2 Future)

**Purpose**: Submit product review (post-purchase only in v2)

**Request**:

```json
{
  "user_id": "user_123",
  "rating": 5,
  "title": "Perfect flavor!",
  "text": "This product exceeded my expectations..."
}
```

**Validation**:

- User must have purchased product (verified server-side)
- Rating 1-5 only
- Title max 255 chars
- Text max 500 chars
- One review per user per product

**Response**:

```json
{
  "id": "rev_new",
  "status": "pending_moderation",
  "message": "Thank you for your review! It will appear once approved."
}
```

---

## Inventory Management

**Low Stock Alert** (for admin dashboard, v2):

- If product inventory < 5, mark as "Low Stock" in response
- If inventory = 0, return `available: false`

Example:

```json
{
  "id": "prod_1",
  "name": "Sunrise Ethiopia Light Roast",
  "available": true,
  "inventory_count": 2,
  "inventory_status": "low_stock",
  "estimated_restock": "2026-05-15"
}
```

---

## Performance & Caching

**Cache Strategy**:

- Product catalog cached in-memory (Redis or Node.js Map)
- Cache invalidated on product update (via admin UI, v2)
- Cache refreshed every 5 minutes (or on-demand update)
- Product images served from CDN (CloudFront or similar)

**Query Optimization**:

- Products table indexed by: sku, category, caffeine_level, flavor_profile, created_at
- Reviews aggregated (COUNT, AVG rating) at product fetch time
- N+1 query prevention: fetch product + reviews + related in single query

---

## Filtering & Search (v2 Future)

**Full-Text Search** (not in v1, but architecture ready):

```
GET /api/products/search?q=ethiopia
```

Returns products matching "ethiopia" in name + description (full-text index on PostgreSQL)

---

## Error Handling

**Invalid Product ID**:

```json
{
  "error": "not_found",
  "message": "Product not found",
  "product_id": "prod_invalid",
  "status": 404
}
```

**Inventory Out of Stock** (graceful):

```json
{
  "id": "prod_2",
  "available": false,
  "message": "This product is currently out of stock",
  "estimated_restock": "2026-05-20",
  "similar_products": [{ "id": "prod_1", "name": "Similar Product" }]
}
```

---

## Testing Strategy

**Unit Tests**:

- Filter by category/roast/caffeine returns correct products
- Sorting (price, name, date) produces expected order
- Pagination offset/limit respected

**Integration Tests**:

- Product detail loads with reviews + related products
- Out-of-stock products marked correctly
- Cache invalidation working

**E2E Tests (Playwright)**:

- Browse products by category
- Click product detail
- See reviews + related products
- Add to cart
