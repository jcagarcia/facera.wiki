# Examples

Complete working examples to get you started.

---

## Quick Examples

Located in `examples/` directory.

### 01_core_dsl.rb

Basic core definition with entities and capabilities:

```ruby
require_relative '../lib/facera'

# Define a simple payment core
Facera.define_core(:payment) do
  entity :payment do
    attribute :id, :uuid, immutable: true
    attribute :amount, :money, required: true
    attribute :currency, :string, required: true
    attribute :status, :enum, values: [:pending, :confirmed, :cancelled]
  end

  capability :create_payment, type: :create do
    entity :payment
    requires :amount, :currency
    validates { amount > 0 }
  end

  capability :confirm_payment, type: :action do
    entity :payment
    requires :id
    precondition { status == :pending }
    transitions_to :confirmed
  end

  invariant :positive_amount do
    amount > 0
  end
end

# Inspect what we defined
core = Facera::Registry.cores[:payment]
puts "Core: #{core.name}"
puts "Entities: #{core.entities.keys}"
puts "Capabilities: #{core.capabilities.keys}"
```

**Run:**
```bash
ruby examples/01_core_dsl.rb
```

### 02_facet_system.rb

Multiple facets from one core:

```ruby
require_relative '../lib/facera'
require_relative '01_core_dsl'

# External facet (public API)
Facera.define_facet(:external, core: :payment) do
  description "Public API for external clients"

  expose :payment do
    fields :id, :amount, :currency, :status
  end

  allow_capabilities :create_payment, :get_payment
  error_verbosity :minimal
end

# Internal facet (service API)
Facera.define_facet(:internal, core: :payment) do
  description "Service-to-service API"

  expose :payment do
    fields :all
    computed :processing_time do |payment|
      Time.now - payment.created_at
    end
  end

  allow_capabilities :all
  error_verbosity :detailed
end

# Operator facet (admin API)
Facera.define_facet(:operator, core: :payment) do
  description "Admin API for operators"

  expose :payment do
    fields :all
    computed :audit_trail do |payment|
      "Audit data for #{payment.id}"
    end
  end

  allow_capabilities :all
  error_verbosity :structured
  audit_all_operations user: :admin_user
end

# Inspect facets
Facera::Registry.facets.each do |name, facet|
  puts "\nFacet: #{name}"
  puts "  Core: #{facet.core_name}"
  puts "  Capabilities: #{facet.allowed_capabilities.count}"
  puts "  Fields: #{facet.field_visibilities.values.first.visible_fields.count}"
end
```

**Run:**
```bash
ruby examples/02_facet_system.rb
```

### 03_api_generation.rb

Auto-generated REST APIs:

```ruby
require_relative '../lib/facera'
require_relative '../cores/payment_core'
require_relative '../facets/external_facet'

# Generate API for facet
api = Facera::Grape::APIGenerator.for_facet(:external)

puts "Generated API:"
puts "  Routes: #{api.routes.count}"

api.routes.each do |route|
  puts "  #{route.request_method} #{route.path}"
end

# Generate OpenAPI spec
openapi = Facera::OpenAPIGenerator.for_facet(:external)

puts "\nOpenAPI Spec:"
puts "  Title: #{openapi[:info][:title]}"
puts "  Paths: #{openapi[:paths].keys.join(', ')}"
```

**Run:**
```bash
ruby examples/03_api_generation.rb
```

### 04_auto_mounting.rb

Zero-config auto-mounting:

```ruby
require_relative '../lib/facera'

# Configure
Facera.configure do |config|
  config.base_path = '/api'
  config.version = 'v1'
end

# Auto-mount (discovers cores/ and facets/ automatically)
app = Rack::Builder.new do
  Facera.auto_mount!(self)
end

# Show what was mounted
puts "\nMounted facets:"
Facera::Registry.facets.each do |name, facet|
  path = Facera.configuration.path_for_facet(name)
  puts "  #{name.to_s.ljust(15)} -> #{path}"
end
```

**Run:**
```bash
ruby examples/04_auto_mounting.rb
```

### 05_adapters.rb

Implementing business logic with adapters and execute blocks:

```ruby
require_relative '../lib/facera'

# Example 1: Inline execution blocks (simple logic)
Facera.define_core(:counter) do
  entity :counter do
    attribute :id, :uuid
    attribute :count, :integer
  end

  capability :increment, type: :action do
    entity :counter
    requires :id

    execute do |params|
      { id: params[:id], count: 42, incremented_at: Time.now }
    end
  end
end

# Example 2: Adapter pattern (complex logic)
Facera.define_core(:blog) do
  entity :post do
    attribute :id, :uuid
    attribute :title, :string
    attribute :status, :enum, values: [:draft, :published]
  end

  capability :create_post, type: :create do
    entity :post
    requires :title
  end

  capability :publish_post, type: :action do
    entity :post
    requires :id
    precondition { status == :draft }
    transitions_to :published
  end
end

class BlogAdapter
  include Facera::Adapter

  def create_post(params)
    { id: SecureRandom.uuid, title: params[:title], status: :draft }
  end

  def publish_post(params)
    post = { id: params[:id], status: :published, published_at: Time.now }
    puts "Published: #{post[:title]}"
    post
  end
end

Facera::AdapterRegistry.register(:blog, BlogAdapter)
```

**Run:**
```bash
ruby examples/05_adapters.rb
```

---

## Runnable Server

Complete working server in `examples/server/` demonstrating two cores (payment and refund) with three audiences each.

### File Structure

```
examples/server/
├── cores/
│   ├── payment_core.rb
│   └── refund_core.rb
├── adapters/
│   ├── payment_adapter.rb
│   └── refund_adapter.rb
├── facets/
│   ├── payment_facets.rb     # public, internal, ops  (core: :payment)
│   └── refund_facets.rb      # public, internal, ops   (core: :refund)
├── config/
│   └── facera.rb
├── application.rb
└── config.ru
```

### cores/payment_core.rb

```ruby
Facera.define_core(:payment) do
  entity :payment do
    attribute :id, :uuid, immutable: true
    attribute :amount, :money, required: true
    attribute :currency, :string, required: true
    attribute :status, :enum,
      values: [:pending, :confirmed, :cancelled],
      required: true
    attribute :merchant_id, :uuid, required: true
    attribute :customer_id, :uuid, required: true
    attribute :created_at, :datetime
    attribute :confirmed_at, :datetime
    attribute :cancelled_at, :datetime
  end

  capability :create_payment, type: :create do
    entity :payment
    requires :amount, :currency, :merchant_id, :customer_id
    validates { amount > 0 }
    sets created_at: -> { Time.now }
    sets status: :pending
  end

  capability :get_payment, type: :get do
    entity :payment
    requires :id
  end

  capability :list_payments, type: :list do
    entity :payment
    filterable :merchant_id, :customer_id, :status
  end

  capability :confirm_payment, type: :action do
    entity :payment
    requires :id
    precondition { status == :pending }
    transitions_to :confirmed
    sets confirmed_at: -> { Time.now }
  end

  invariant :positive_amount do
    amount > 0
  end
end
```

### cores/refund_core.rb

```ruby
Facera.define_core(:refund) do
  entity :refund do
    attribute :id, :uuid, immutable: true
    attribute :payment_id, :uuid, required: true
    attribute :customer_id, :uuid, required: true
    attribute :amount, :money, required: true
    attribute :currency, :string, required: true
    attribute :status, :enum,
      values: [:pending, :approved, :rejected, :processed],
      required: true
    attribute :reason, :string
    attribute :created_at, :datetime
    attribute :approved_at, :datetime
    attribute :rejected_at, :datetime
    attribute :processed_at, :datetime
  end

  capability :create_refund, type: :create do
    entity :refund
    requires :payment_id, :customer_id, :amount, :currency
    validates { amount > 0 }
    sets status: :pending
    sets created_at: -> { Time.now }
  end

  capability :get_refund,    type: :get,    entity: :refund
  capability :list_refunds,  type: :list,   entity: :refund
  capability :approve_refund, type: :action do
    entity :refund
    requires :id
    precondition { status == :pending }
    transitions_to :approved
    sets approved_at: -> { Time.now }
  end

  capability :reject_refund, type: :action do
    entity :refund
    requires :id
    precondition { status == :pending }
    transitions_to :rejected
    sets rejected_at: -> { Time.now }
  end

  capability :process_refund, type: :action do
    entity :refund
    requires :id
    precondition { status == :approved }
    transitions_to :processed
    sets processed_at: -> { Time.now }
  end
end
```

### facets/payment_facets.rb

```ruby
# Groups with public (refund) -> /public/v1 with /payments + /refunds
Facera.define_facet(:public, core: :payment) do
  description "Public API for external clients"

  expose :payment do
    fields :id, :amount, :currency, :status, :created_at
    alias_field :created_at, as: :createdAt
  end

  allow_capabilities :create_payment, :get_payment, :list_payments
  deny_capabilities :confirm_payment, :cancel_payment
  error_verbosity :minimal
  rate_limit requests: 1000, per: :hour
end

# Groups with internal (refund) -> /internal/v1 with /payments + /refunds
Facera.define_facet(:internal, core: :payment) do
  description "Internal service-to-service API"

  expose :payment do
    fields :all
    computed :age_in_seconds do
      created_at ? (Time.now - created_at).to_i : 0
    end
  end

  allow_capabilities :all
  error_verbosity :detailed
  audit_all_operations user: :system
end

# Support audience — payment only -> /ops/v1 with /payments
Facera.define_facet(:ops, core: :payment) do
  description "Support operator and admin tools API"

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
  error_verbosity :detailed
  audit_all_operations user: :current_operator
end
```

### facets/refund_facets.rb

```ruby
# Merges with public (payment) -> /public/v1 adds /refunds resource
Facera.define_facet(:public, core: :refund) do
  description "Public API — refund requests and tracking"

  expose :refund do
    fields :id, :payment_id, :amount, :currency, :status, :reason, :created_at
    hide :customer_id, :notes, :rejection_reason
    alias_field :created_at, as: :createdAt
  end

  allow_capabilities :create_refund, :get_refund, :list_refunds
  deny_capabilities :approve_refund, :reject_refund, :process_refund
  error_verbosity :minimal
end

# Merges with internal (payment) -> /internal/v1 adds /refunds resource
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
  audit_all_operations user: :system
end

# Ops audience — merges with ops (payment) under /ops/v1
Facera.define_facet(:ops, core: :refund) do
  description "Support operator tools"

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

### config/facera.rb

No path configuration required — paths are auto-derived:

```ruby
Facera.configure do |config|
  config.base_path = '/api'
  config.version = 'v1'
  # Paths are auto-derived from audience names:
  #   public   -> /api/public/v1    (serves /payments + /refunds)
  #   internal -> /api/internal/v1  (serves /payments + /refunds)
  #   ops      -> /api/ops/v1       (serves /payments + /refunds)
  

  config.introspection = true
  config.dashboard = true
  config.generate_docs = true
end
```

### application.rb

```ruby
module PaymentAPI
  class Application
    def self.build
      Rack::Builder.new do
        use Rack::Reloader, 0 if ENV['RACK_ENV'] == 'development'
        use Rack::CommonLogger

        Facera.auto_mount!(self)
      end
    end
  end
end
```

### config.ru

```ruby
require_relative '../../lib/facera'
require_relative 'config/facera'
require_relative 'application'

run PaymentAPI::Application.build
```

### Run the Server

```bash
cd examples/server
rackup -p 9292
```

You'll see:
```
================================================================================
💎 Facera v0.1.0 - Auto-Mounting
================================================================================
📦 Loading cores...
  ✓ payment_core
  ✓ refund_core
🔌 Loading adapters...
  ✓ payment_adapter -> linked to :payment core
  ✓ refund_adapter  -> linked to :refund core
🎭 Loading facets...
  ✓ payment_facets
  ✓ refund_facets

📊 Found:
  Cores: 2
  Adapters: 2
  Facets: 6 (4 audiences)

🚀 Mounting facets:
  ✓ public      → /api/public/v1               (6 endpoints, cores: payment, refund)
  ✓ internal    → /api/internal/v1             (11 endpoints, cores: payment, refund)
  ✓ ops         → /api/ops/v1                  (10 endpoints, cores: payment, refund)
  

📚 Introspection API:
  ✓ Mounted at /api/facera

🎨 Dashboard:
  ✓ Mounted at /facera

================================================================================
✨ Facera ready! 4 audiences mounted
================================================================================
```

### Test the APIs

**Health checks:**
```bash
curl http://localhost:9292/api/public/v1/health
curl http://localhost:9292/api/internal/v1/health
curl http://localhost:9292/api/ops/v1/health
```

**Create payment (public API — customer-facing):**
```bash
curl -X POST http://localhost:9292/api/public/v1/payments \
  -H 'Content-Type: application/json' \
  -d '{
    "amount": 100.0,
    "currency": "USD",
    "merchant_id": "550e8400-e29b-41d4-a716-446655440000",
    "customer_id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
  }'
```

**Response (limited fields for public consumers):**
```json
{
  "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "amount": 100.0,
  "currency": "USD",
  "status": "pending",
  "createdAt": "2026-03-09T10:30:00Z"
}
```

**Get payment (internal API — shows all fields + computed):**
```bash
curl http://localhost:9292/api/internal/v1/payments/7c9e6679-7425-40de-944b-e07fc1f90ae7
```

**Confirm payment (internal only):**
```bash
curl -X POST http://localhost:9292/api/internal/v1/payments/7c9e6679-7425-40de-944b-e07fc1f90ae7/confirm
```

**Request a refund (public API — customer-facing):**
```bash
curl -X POST http://localhost:9292/api/public/v1/refunds \
  -H 'Content-Type: application/json' \
  -d '{
    "payment_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "customer_id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    "amount": 100.0,
    "currency": "USD",
    "reason": "Item not received"
  }'
```

**Approve refund (claims team only):**
```bash
curl -X POST http://localhost:9292/api/ops/v1/refunds/REFUND_ID/approve
```

**Dashboard:**
```bash
open http://localhost:9292/facera
```

**Introspection:**
```bash
curl http://localhost:9292/api/facera/introspect | jq .
curl http://localhost:9292/api/facera/cores | jq .
curl http://localhost:9292/api/facera/facets | jq .
curl http://localhost:9292/api/facera/openapi/public | jq .
```

---

## Testing Examples

### RSpec Tests

```ruby
# spec/facets/external_spec.rb
require 'spec_helper'

RSpec.describe "Public Facet" do
  include Rack::Test::Methods

  def app
    PaymentAPI::Application.build
  end

  describe "POST /api/public/v1/payments" do
    it "creates a payment" do
      post '/api/public/v1/payments', {
        amount: 100.0,
        currency: 'USD',
        merchant_id: '550e8400-e29b-41d4-a716-446655440000',
        customer_id: '6ba7b810-9dad-11d1-80b4-00c04fd430c8'
      }.to_json, { 'CONTENT_TYPE' => 'application/json' }

      expect(last_response.status).to eq(201)
      json = JSON.parse(last_response.body)
      expect(json).to include('id', 'amount', 'currency', 'status')
      expect(json['amount']).to eq(100.0)
    end

    it "validates amount is positive" do
      post '/api/public/v1/payments', {
        amount: -100.0,
        currency: 'USD',
        merchant_id: '550e8400-e29b-41d4-a716-446655440000',
        customer_id: '6ba7b810-9dad-11d1-80b4-00c04fd430c8'
      }.to_json, { 'CONTENT_TYPE' => 'application/json' }

      expect(last_response.status).to eq(400)
    end
  end

  describe "GET /api/public/v1/payments/:id" do
    it "returns payment with limited fields" do
      # Create payment first
      post '/api/public/v1/payments', {...}.to_json

      id = JSON.parse(last_response.body)['id']

      get "/api/public/v1/payments/#{id}"

      expect(last_response.status).to eq(200)
      json = JSON.parse(last_response.body)
      expect(json).to include('id', 'amount', 'currency', 'status')
      expect(json).not_to include('merchant_id')  # Hidden in public facet
    end
  end

  describe "POST /api/public/v1/payments/:id/confirm" do
    it "is not available in public facet" do
      post '/api/public/v1/payments', {...}.to_json
      id = JSON.parse(last_response.body)['id']

      post "/api/public/v1/payments/#{id}/confirm"

      expect(last_response.status).to eq(404)
    end
  end
end
```

---

## Next Steps

- [Deployment](https://github.com/jcagarcia/facera/wiki/Deployment) - Deploy to production
- [Architecture](https://github.com/jcagarcia/facera/wiki/Architecture) - Understand how it works
- [Contributing](https://github.com/jcagarcia/facera/wiki/Contributing) - Contribute to Facera
