# API Contract: Checkout Service

**Version**: 1.0.0  
**Feature**: Agentic Product Advisor Shopping Experience  
**Responsibility**: 3-step checkout flow (Billing → Shipping → Payment)

---

## POST `/api/checkout/validate`

**Purpose**: Validate checkout data (first step - billing address)

**Request**:

```json
{
  "billing_address": {
    "street_line1": "123 Main St",
    "street_line2": "",
    "city": "Denver",
    "state_province": "CO",
    "postal_code": "80202",
    "country": "US"
  },
  "user_email": "customer@example.com"
}
```

**Response** (Success):

```json
{
  "valid": true,
  "checkout_session_id": "chk_session_abc123",
  "message": "Address validated. Ready for shipping method.",
  "next_step": "shipping_method"
}
```

**Response** (Validation Error):

```json
{
  "valid": false,
  "errors": {
    "state_province": "Invalid state code",
    "postal_code": "Postal code format invalid for CO"
  },
  "message": "Please correct the errors below"
}
```

**Service Area**:

- v1 ships to US addresses only
- If the address is outside the service area, return:

```json
{
  "valid": false,
  "error": "outside_service_area",
  "message": "We currently ship to US addresses only"
}
```

**Status Codes**:

- `200 OK`: Validation complete (success or errors returned in response)
- `400 Bad Request`: Missing required fields
- `429 Too Many Requests`: Rate limited (max 10 validates/min per email)

---

## POST `/api/checkout/shipping`

**Purpose**: Select shipping method (second step)

**Request**:

```json
{
  "checkout_session_id": "chk_session_abc123",
  "shipping_method": "standard",
  "shipping_address_same_as_billing": true
}
```

Shipping methods:

- `standard`: 5-7 business days (free or $5)
- `express`: 2-3 business days (+$10)
- `overnight`: Next business day (+$25)

**Response** (Success):

```json
{
  "valid": true,
  "checkout_session_id": "chk_session_abc123",
  "shipping_cost": 0,
  "estimated_delivery": "2026-05-15",
  "order_total_cents": 1999,
  "order_summary": {
    "subtotal_cents": 1999,
    "shipping_cents": 0,
    "tax_cents": 0,
    "total_cents": 1999,
    "items": [
      {
        "product_name": "Sunrise Ethiopia Light Roast",
        "qty": 1,
        "price_cents": 1999
      }
    ]
  },
  "next_step": "payment"
}
```

**Status Codes**:

- `200 OK`: Shipping method accepted
- `400 Bad Request`: Invalid shipping method
- `422 Unprocessable Entity`: Shipping unavailable for address (outside service area)

---

## POST `/api/checkout/confirm`

**Purpose**: Confirm order and process payment (third step)

**Request**:

```json
{
  "checkout_session_id": "chk_session_abc123",
  "payment_method_id": "pm_stripe_token",
  "user_email": "customer@example.com",
  "guest_checkout": true
}
```

**Response** (Success):

```json
{
  "order_id": "ord_1",
  "order_number": "ORD-20260507-001",
  "status": "paid",
  "order_created_at": "2026-05-07T15:30:00Z",
  "total_cents": 1999,
  "items": [{ "product_name": "Sunrise Ethiopia Light Roast", "qty": 1 }],
  "message": "Order confirmed! Check your email for details.",
  "tracking_placeholder": "Tracking number will be emailed when shipped",
  "next_action": "account_creation_optional"
}
```

**Response** (Payment Failure - Decline):

```json
{
  "success": false,
  "error": "payment_declined",
  "message": "Your card was declined. Please check details and try again.",
  "retry_available": true,
  "cart_saved": true,
  "action": "retry_payment"
}
```

**Response** (Payment Failure - Network Error):

```json
{
  "success": false,
  "error": "payment_processing_error",
  "message": "We're having trouble processing your payment. Please try again.",
  "retry_available": true,
  "cart_saved": true,
  "action": "retry_payment"
}
```

**Status Codes**:

- `200 OK`: Payment successful, order created
- `202 Accepted`: Payment processing (async, webhook will confirm)
- `400 Bad Request`: Invalid payment data
- `402 Payment Required`: Payment declined or failed
- `422 Unprocessable Entity`: Item no longer in stock, or address outside service area

---

## Stripe Integration

**Server-Side Payment Flow**:

1. Client sends payment_method_id (from Stripe.js on frontend)
2. Server creates Stripe PaymentIntent
3. Server charges payment (confirms intent)
4. If successful: create Order record, send confirmation email
5. If failed: return error + allow retry (cart saved)

**Environment Variables**:

```
STRIPE_SECRET_KEY=sk_live_...
STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

**Webhook Handler** (Stripe events):

- `payment_intent.succeeded`: Confirm order, send email
- `payment_intent.payment_failed`: Mark order as failed, notify user

---

## Order Confirmation Email

**Sent Automatically After `POST /checkout/confirm` Success**:

Subject: "Your order ORD-20260507-001 has been confirmed!"

Body includes:

- Order number + link to tracking
- Items ordered + total
- Estimated delivery date
- Return policy link
- Customer support email

---

## Form Validation (Client-Side + Server-Side)

**Client-Side** (Web Component, instant feedback):

- Email format (RFC 5322)
- US state code (2-letter)
- ZIP code format (5 digits)
- Address required fields non-empty

**Server-Side** (Express middleware):

- Repeat all validations
- Confirm every cart item is still in stock at the quoted price
- Verify checkout_session_id matches request user
- Stripe card validation before charging

---

## Cart Recovery (Payment Failure Fallback)

**On Payment Decline/Error**:

1. Cart items saved to session/database
2. User shown error message + retry button
3. Checkout data pre-filled for retry
4. Email sent: "We couldn't process your payment - click here to try again"

**Cart Timeout**: Saved carts expire after 24 hours

---

## Stock & Service-Area Checks

**At Checkout Confirmation**:

1. Re-check inventory for every cart item (stock may have changed since add-to-cart)
2. Confirm the shipping address is inside the service area (US only in v1)
3. If either check fails: `422 Unprocessable Entity` with a specific message and, for stock, a suggested alternative
4. Otherwise: proceed with payment

**Why at confirm time**: inventory is batch-synced daily in v1, so the last check before charging the card is the one that prevents overselling.

---

## Performance & Reliability

**Target SLA**:

- Validation <500ms
- Shipping calculation <300ms
- Payment confirmation <2s (Stripe latency + order creation)

**Retry Logic**:

- Payment declined? Allow 3 retry attempts
- Network timeout? Queue for async retry (webhook-based)
- Session timeout? Allow resume within 24 hours

**Logging**:

```
[2026-05-07 15:30:00] checkout_validate billing_address=valid email=customer@example.com
[2026-05-07 15:30:15] checkout_shipping shipping_method=standard cost=$0
[2026-05-07 15:30:30] checkout_payment stripe_intent_id=pi_xxx result=succeeded order_id=ord_1
[2026-05-07 15:30:31] order_confirmation email_sent to=customer@example.com order_number=ORD-20260507-001
```

---

## Testing Strategy

**Unit Tests**:

- Address validation (valid/invalid postal codes, states)
- Shipping cost calculation
- Order total calculation (subtotal + shipping + tax)

**Integration Tests**:

- Full checkout flow (validate → shipping → payment)
- Payment failure recovery (decline, retry)
- Order creation after payment success

**E2E Tests (Playwright)**:

- Mobile checkout <90s (measure time from cart → confirmation)
- Keyboard navigation (Tab through form fields, submit)
- Error message display (highlight invalid fields)
- Post-payment account creation offer

---

## Future Enhancements (v2)

- **Promo Codes**: POST `/api/checkout/apply-promo` (discount calculation)
- **Gift Cards**: Accept gift card as payment method
- **Saved Payment Methods**: Returning customers reuse saved card
- **Installment Plans**: Affirm/Klarna integration
