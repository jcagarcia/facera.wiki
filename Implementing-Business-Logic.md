# Implementing Business Logic

Complete guide to implementing the actual business logic for your capabilities using adapters and inline blocks.

---

## Overview

Facera separates **interface definition** (cores) from **implementation** (adapters). This gives you:

- **Clean separation of concerns** - Interface vs implementation
- **Testability** - Test business logic independently
- **Flexibility** - Swap implementations easily
- **Multiple strategies** - Use adapters or inline blocks

---

## Implementation Strategies

### 1. Adapter Pattern (Recommended)

For complex business logic, create an adapter class:

```ruby
# adapters/payment_adapter.rb
class PaymentAdapter
  include Facera::Adapter

  def create_payment(params)
    Payment.create!(params)
  end

  def get_payment(params)
    Payment.find(params[:id])
  end

  def confirm_payment(params)
    payment = Payment.find(params[:id])
    payment.update!(status: :confirmed)
    PaymentMailer.confirmation(payment).deliver_later
    payment
  end
end
```

**When to use:**
- Complex business logic
- Multiple steps/operations
- External API calls
- Database operations
- Needs thorough testing

### 2. Inline Blocks

For simple logic, use execute blocks:

```ruby
capability :simple_action, type: :action do
  entity :counter
  requires :id

  execute do |params|
    {
      id: params[:id],
      value: 42,
      timestamp: Time.now
    }
  end
end
```

**When to use:**
- Simple calculations
- Formatting/transformation
- Quick prototyping
- No external dependencies

---

## Auto-Discovery

Facera automatically discovers and links adapters:

### Convention

```
your_app/
├── cores/
│   └── payment_core.rb       → defines :payment core
├── adapters/
│   └── payment_adapter.rb    → implements PaymentAdapter
└── facets/
    └── external_facet.rb
```

**Naming rules:**
- File: `{core_name}_adapter.rb`
- Class: `{CoreName}Adapter`
- Includes: `Facera::Adapter`

### Auto-Linking

When you start the server:

```
💎 Facera v0.1.0 - Auto-Mounting
================================================================================
📦 Loading cores...
  ✓ payment_core
🔌 Loading adapters...
  ✓ payment_adapter → linked to :payment core
🎭 Loading facets...
  ✓ external_facet
```

If adapter doesn't match a core:

```
🔌 Loading adapters...
  ⚠ orphan_adapter → no matching :orphan core found
```

---

## Adapter Methods

### Method Naming Convention

Adapter methods are called based on capability type and entity:

| Capability Type | Method Name | Example |
|----------------|-------------|---------|
| `:create` | `create_{entity}` | `create_payment(params)` |
| `:get` | `get_{entity}` | `get_payment(params)` |
| `:list` | `list_{entity}s` | `list_payments(params)` |
| `:update` | `update_{entity}` | `update_payment(params)` |
| `:delete` | `delete_{entity}` | `delete_payment(params)` |
| `:action` | `{capability_name}` | `confirm_payment(params)` |

### Complete Example

```ruby
class PaymentAdapter
  include Facera::Adapter

  # Create
  def create_payment(params)
    Payment.create!(
      amount: params[:amount],
      currency: params[:currency],
      status: :pending
    )
  end

  # Get
  def get_payment(params)
    Payment.find(params[:id])
  end

  # List
  def list_payments(params)
    query = Payment.all

    # Apply filters
    query = query.where(status: params[:status]) if params[:status]

    {
      data: query.limit(params[:limit] || 20).offset(params[:offset] || 0),
      meta: {
        total: query.count,
        limit: params[:limit] || 20,
        offset: params[:offset] || 0
      }
    }
  end

  # Update
  def update_payment(params)
    payment = Payment.find(params[:id])
    payment.update!(params.except(:id))
    payment
  end

  # Delete
  def delete_payment(params)
    Payment.find(params[:id]).destroy
    { success: true, id: params[:id] }
  end

  # Actions (use capability name)
  def confirm_payment(params)
    payment = Payment.find(params[:id])
    payment.update!(status: :confirmed, confirmed_at: Time.now)

    # Business logic
    PaymentMailer.confirmation(payment).deliver_later
    PaymentEvents.publish(:payment_confirmed, payment)

    payment
  end

  def cancel_payment(params)
    payment = Payment.find(params[:id])
    payment.update!(status: :cancelled)
    payment
  end
end
```

---

## Execution Priority

Facera executes implementations in this order:

1. **Inline execute block** (if defined)
2. **Registered adapter** (if exists)
3. **Mock implementation** (fallback for prototyping)

### Example with All Three

```ruby
# Core definition
Facera.define_core(:demo) do
  entity :item do
    attribute :id, :uuid
    attribute :name, :string
  end

  capability :create_item, type: :create do
    entity :item
    requires :name
    # No execute block, will use adapter
  end

  capability :simple_action, type: :action do
    entity :item
    # Has execute block, takes priority
    execute do |params|
      { result: "from block" }
    end
  end

  capability :no_implementation, type: :get do
    entity :item
    # No block, no adapter -> uses mock
  end
end

# Adapter
class DemoAdapter
  include Facera::Adapter

  def create_item(params)
    # This will be called (no execute block)
    { id: SecureRandom.uuid, name: params[:name] }
  end

  def simple_action(params)
    # This will NOT be called (execute block has priority)
    { result: "from adapter" }
  end

  # no_implementation not defined
  # Will use mock implementation
end
```

**Result:**
- `create_item` → Uses `DemoAdapter#create_item`
- `simple_action` → Uses execute block
- `no_implementation` → Uses mock (returns fake data)

---

## Working with ActiveRecord

### Basic Integration

```ruby
class PaymentAdapter
  include Facera::Adapter

  def create_payment(params)
    Payment.create!(params)
  end

  def get_payment(params)
    Payment.find(params[:id])
  end

  def list_payments(params)
    payments = Payment.all

    # Apply filters
    payments = payments.where(status: params[:status]) if params[:status]

    # Pagination
    payments.limit(params[:limit] || 20).offset(params[:offset] || 0)
  end
end
```

### With Associations

```ruby
class OrderAdapter
  include Facera::Adapter

  def create_order(params)
    Order.create!(params) do |order|
      params[:items].each do |item_params|
        order.items.create!(item_params)
      end
    end
  end

  def get_order(params)
    Order.includes(:items, :customer).find(params[:id])
  end
end
```

### With Validations

```ruby
def create_payment(params)
  payment = Payment.new(params)

  unless payment.valid?
    raise Facera::ValidationError.new(payment.errors.full_messages)
  end

  payment.save!
  payment
end
```

---

## Working with External APIs

```ruby
class PaymentAdapter
  include Facera::Adapter

  def confirm_payment(params)
    payment = Payment.find(params[:id])

    # Call payment gateway
    response = StripeClient.charge(
      amount: payment.amount,
      currency: payment.currency,
      source: payment.source_token
    )

    if response.success?
      payment.update!(
        status: :confirmed,
        gateway_transaction_id: response.id,
        confirmed_at: Time.now
      )
    else
      raise Facera::ExternalServiceError, response.error_message
    end

    payment
  end
end
```

---

## Error Handling

```ruby
class PaymentAdapter
  include Facera::Adapter

  def confirm_payment(params)
    payment = Payment.find(params[:id])

    # Facera already checks preconditions, but you can add custom validation
    unless payment.source_token.present?
      raise Facera::ValidationError, "Payment source required"
    end

    begin
      # Business logic
      process_payment(payment)
    rescue StripeError => e
      # Convert to Facera error
      raise Facera::ExternalServiceError, "Payment gateway error: #{e.message}"
    rescue => e
      # Log and re-raise
      Rails.logger.error "Payment confirmation failed: #{e.message}"
      raise
    end

    payment
  end
end
```

### Available Facera Errors

- `Facera::ValidationError` - Validation failures
- `Facera::PreconditionError` - Precondition not met
- `Facera::InvariantError` - Invariant violated
- `Facera::NotFoundError` - Resource not found
- `Facera::UnauthorizedError` - Not authorized
- `Facera::ExternalServiceError` - External service failed

---

## Testing Adapters

### RSpec Example

```ruby
# spec/adapters/payment_adapter_spec.rb
RSpec.describe PaymentAdapter do
  subject(:adapter) { described_class.new }

  describe '#create_payment' do
    let(:params) do
      {
        amount: 100.0,
        currency: 'USD',
        merchant_id: merchant.id
      }
    end

    it 'creates a payment' do
      payment = adapter.create_payment(params)

      expect(payment).to be_persisted
      expect(payment.amount).to eq(100.0)
      expect(payment.status).to eq(:pending)
    end

    it 'validates amount is positive' do
      params[:amount] = -100

      expect {
        adapter.create_payment(params)
      }.to raise_error(Facera::ValidationError)
    end
  end

  describe '#confirm_payment' do
    let(:payment) { create(:payment, status: :pending) }

    it 'confirms the payment' do
      result = adapter.confirm_payment(id: payment.id)

      expect(result.status).to eq(:confirmed)
      expect(result.confirmed_at).to be_present
    end

    it 'sends confirmation email' do
      expect {
        adapter.confirm_payment(id: payment.id)
      }.to have_enqueued_mail(PaymentMailer, :confirmation)
    end
  end
end
```

---

## Advanced Patterns

### Service Objects

```ruby
class PaymentAdapter
  include Facera::Adapter

  def confirm_payment(params)
    # Delegate to service object
    ConfirmPaymentService.new(params[:id]).call
  end
end

class ConfirmPaymentService
  def initialize(payment_id)
    @payment = Payment.find(payment_id)
  end

  def call
    ActiveRecord::Transaction.transaction do
      @payment.update!(status: :confirmed)
      send_confirmation
      update_accounting
      publish_event
    end

    @payment
  end

  private

  def send_confirmation
    PaymentMailer.confirmation(@payment).deliver_later
  end

  def update_accounting
    AccountingService.record_payment(@payment)
  end

  def publish_event
    PaymentEvents.publish(:confirmed, @payment)
  end
end
```

### Repository Pattern

```ruby
class PaymentAdapter
  include Facera::Adapter

  def initialize
    @repository = PaymentRepository.new
  end

  def create_payment(params)
    @repository.create(params)
  end

  def get_payment(params)
    @repository.find(params[:id])
  end

  def list_payments(params)
    @repository.where(params)
  end
end
```

---

## Best Practices

### 1. One Adapter Per Core

```ruby
# ✅ Good
class PaymentAdapter  # Handles :payment core
class UserAdapter     # Handles :user core

# ❌ Bad
class MasterAdapter   # Handles everything
```

### 2. Keep Adapters Focused

```ruby
# ✅ Good - focused on data operations
def create_payment(params)
  Payment.create!(params)
end

# ❌ Bad - doing too much
def create_payment(params)
  # Validation
  # Business rules
  # External API calls
  # Email sending
  # Event publishing
  # Logging
  # Metrics
end
```

### 3. Use Service Objects for Complex Logic

```ruby
# ✅ Good - delegate complexity
def confirm_payment(params)
  ConfirmPaymentService.call(params[:id])
end

# ❌ Bad - all logic in adapter
def confirm_payment(params)
  # 100 lines of complex logic
end
```

### 4. Return Consistent Data

```ruby
# ✅ Good - return entity hash/object
def get_payment(params)
  Payment.find(params[:id])
end

# ❌ Bad - return inconsistent types
def get_payment(params)
  params[:format] == :json ? payment.to_json : payment
end
```

---

## Next Steps

- [Examples](https://github.com/jcagarcia/facera/wiki/Examples) - See complete examples
- [Testing](https://github.com/jcagarcia/facera/wiki/Testing) - Test your adapters
- [Deployment](https://github.com/jcagarcia/facera/wiki/Deployment) - Deploy to production
