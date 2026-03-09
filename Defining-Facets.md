# Defining Facets

Complete guide to defining consumer-specific API projections.

---

## File Structure Convention

Each core has one facets file containing all audience variants. The file is named after the core:

```
facets/
├── payment_facets.rb    # Payment audiences: public, internal, ops
├── refund_facets.rb     # Refund audiences:  public, internal, ops
└── user_facets.rb       # e.g. public, internal, ops
```

Facet names are **audience names only** — the core is declared separately via `core:`. Facets sharing the same audience name across cores are automatically grouped into one API, served at `/{audience}/{version}` with each core's resources available as sub-routes.

---

## Basic Structure

```ruby
# facets/payment_facets.rb

Facera.define_facet(:public, core: :payment) do
  description "Customer-facing payments API"

  expose :payment do
    # field visibility
  end

  allow_capabilities :create_payment, :get_payment

  # additional options
end

Facera.define_facet(:internal, core: :payment) do
  description "Service-to-service API"
  # ...
end

Facera.define_facet(:ops, core: :payment) do
  description "Admin API for operators"
  # ...
end
```

---

## Field Visibility

Control which entity fields are exposed to consumers.

### Explicit Field List

```ruby
expose :payment do
  fields :id, :amount, :currency, :status
end
```

### Expose All Fields

```ruby
expose :payment do
  fields :all
end
```

### Hide Specific Fields

```ruby
expose :payment do
  fields :all
  hide :merchant_internal_id, :processing_fee
end
```

### Field Aliases

```ruby
expose :payment do
  fields :id, :amount, :currency
  alias_field :amount, as: :total
  alias_field :currency, as: :currency_code
end
```

### Computed Fields

Add derived data not in the core:

```ruby
expose :payment do
  fields :all

  computed :display_amount do |payment|
    "#{payment.currency} #{payment.amount}"
  end

  computed :processing_time do |payment|
    Time.now - payment.created_at
  end

  computed :is_high_value do |payment|
    payment.amount > 10000
  end
end
```

---

## Capability Access Control

Control which capabilities are available in this facet.

### Allow Specific Capabilities

```ruby
# Only allow certain actions
allow_capabilities :create_payment, :get_payment, :list_payments
```

### Allow All Capabilities

```ruby
# Allow everything from the core
allow_capabilities :all
```

### Deny Specific Capabilities

```ruby
# Allow all except specific ones
allow_capabilities :all
deny_capabilities :delete_payment, :refund_payment
```

### By Type

```ruby
# Allow all reads but no writes
allow_capabilities :get_payment, :list_payments

# Allow all actions
allow_capabilities :confirm_payment, :cancel_payment, :refund_payment
```

---

## Capability Scoping

Add automatic filtering to capabilities.

### Filter Lists

```ruby
Facera.define_facet(:merchant, core: :payment) do
  # Automatically filter by current merchant
  scope :list_payments do |query|
    query.where(merchant_id: current_merchant.id)
  end
end
```

### Filter Individual Retrievals

```ruby
scope :get_payment do |payment|
  # Only return if belongs to merchant
  payment if payment.merchant_id == current_merchant.id
end
```

### Add Conditions to Actions

```ruby
scope :confirm_payment do |payment|
  # Only allow if merchant owns payment
  raise Facera::UnauthorizedError unless payment.merchant_id == current_merchant.id
  payment
end
```

---

## Error Handling

Control error verbosity for different consumers.

### Minimal (Customer-facing)

```ruby
error_verbosity :minimal
```

Returns:
```json
{
  "error": "Validation failed"
}
```

### Detailed (Internal APIs)

```ruby
error_verbosity :detailed
```

Returns:
```json
{
  "error": "Validation failed",
  "message": "Amount must be positive",
  "field": "amount",
  "stacktrace": [...]
}
```

### Structured (Operators)

```ruby
error_verbosity :structured
```

Returns:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Amount must be positive",
    "field": "amount",
    "value": -100,
    "constraint": "amount > 0",
    "timestamp": "2026-03-09T10:30:00Z",
    "request_id": "abc123"
  }
}
```

---

## Additional Options

### Description

```ruby
description "Customer-facing payments API"
```

### Format

```ruby
format :json  # or :xml, :msgpack
```

### Rate Limiting

```ruby
rate_limit requests: 1000, per: :hour
rate_limit requests: 100, per: :minute
```

### Audit Logging

```ruby
# Log all operations
audit_all_operations user: :current_user

# Log with additional context
audit_all_operations user: :current_user, ip: :remote_ip, session: :session_id

# Log specific capabilities
audit_capabilities :confirm_payment, :refund_payment
```

### Authentication

```ruby
require_authentication method: :bearer_token
require_authentication method: :api_key, header: 'X-API-Key'
```

---

## Complete Examples

### payment_facets.rb — Complete Example

```ruby
# facets/payment_facets.rb

# Public — customer-facing, limited fields
# Groups with public (refund) -> /public/v1 serves /payments + /refunds
Facera.define_facet(:public, core: :payment) do
  description "Customer-facing payments API"

  expose :payment do
    fields :id, :amount, :currency, :status

    computed :display_amount do
      "#{currency} #{amount}"
    end
  end

  allow_capabilities :create_payment, :get_payment, :list_payments

  error_verbosity :minimal
  rate_limit requests: 1000, per: :hour
end

# Internal — service-to-service, full access
# Groups with internal (refund) -> /internal/v1 serves /payments + /refunds
Facera.define_facet(:internal, core: :payment) do
  description "Service-to-service API"

  expose :payment do
    fields :all

    computed :processing_time do
      Time.now - created_at
    end

    computed :days_since_creation do
      ((Time.now - created_at) / 1.day).to_i
    end
  end

  allow_capabilities :all

  error_verbosity :detailed
  audit_all_operations user: :system
end

# Ops — admin, full visibility with audit
# /ops/v1 serves /payments + /refunds (both ops facets merge here)
Facera.define_facet(:ops, core: :payment) do
  description "Admin API for operators"

  expose :payment do
    fields :all

    computed :customer_name do
      "Customer #{customer_id[0..7]}"
    end

    computed :time_in_current_state do
      created_at ? (Time.now - created_at).to_i : 0
    end
  end

  allow_capabilities :all

  error_verbosity :structured
  audit_all_operations user: :current_operator
end
```

### refund_facets.rb — Another Core

```ruby
# facets/refund_facets.rb

# Public audience — merges with public (payment) under /public/v1
Facera.define_facet(:public, core: :refund) do
  description "Public API — refund requests and tracking"

  expose :refund do
    fields :id, :payment_id, :amount, :currency, :status, :reason, :created_at
    hide :customer_id, :notes, :rejection_reason
  end

  allow_capabilities :create_refund, :get_refund, :list_refunds
  deny_capabilities :approve_refund, :reject_refund, :process_refund

  error_verbosity :minimal
end

# Internal audience — merges with internal (payment) under /internal/v1
Facera.define_facet(:internal, core: :refund) do
  description "Internal service-to-service API"

  expose :refund do
    fields :all

    computed :days_pending do
      status == :pending ? ((Time.now - created_at) / 86400.0).round(1) : 0
    end
  end

  allow_capabilities :all
  error_verbosity :detailed
end

# Ops audience — merges with ops (payment) under /ops/v1
Facera.define_facet(:ops, core: :refund) do
  description "Operator and support agent refunds API"

  expose :refund do
    fields :all

    computed :linked_payment do
      "Payment #{payment_id[0..7]}"
    end
  end

  allow_capabilities :all
  deny_capabilities :create_refund

  error_verbosity :detailed
  audit_all_operations user: :current_operator
end
```

---

## Best Practices

### 1. Name Facets as Audience Names Only

```ruby
# ✅ Good - audience name only; core is declared via core: argument
Facera.define_facet(:public, core: :payment)
Facera.define_facet(:public, core: :refund)   # merges into same /public/v1 API
Facera.define_facet(:internal,   core: :payment)
Facera.define_facet(:ops,   core: :refund)

# ❌ Bad - redundant core prefix; the core: argument already provides that
Facera.define_facet(:payment_checkout, core: :payment)
```

### 2. Start Restrictive

```ruby
# ✅ Good - start minimal
fields :id, :amount, :status
allow_capabilities :create_payment, :get_payment

# ❌ Bad - expose everything
fields :all
allow_capabilities :all
```

### 3. Use Computed Fields for Presentation

```ruby
# ✅ Good - presentation in facet
computed :display_amount do |payment|
  "#{payment.currency} #{payment.amount}"
end

# ❌ Bad - presentation in core
attribute :display_amount, :string
```

### 4. Scope by Default

```ruby
# ✅ Good - automatic scoping
scope :list_payments do |query|
  query.where(merchant_id: current_merchant.id)
end

# ❌ Bad - manual filtering required
# Relies on consumer to filter correctly
```

---

## Next Steps

- [API Generation](https://github.com/jcagarcia/facera/wiki/API-Generation) - See how endpoints are generated
- [Configuration](https://github.com/jcagarcia/facera/wiki/Configuration) - Authentication and paths
- [Examples](https://github.com/jcagarcia/facera/wiki/Examples) - Complete working examples
