# Auto-Mounting

Convention-based auto-discovery and mounting of cores and facets.

---

## Overview

Facera automatically discovers and mounts all cores and facets with **zero configuration**:

1. Discovers `.rb` files in conventional directories
2. Loads them in the correct order (cores first, then facets)
3. Generates REST APIs
4. Mounts them at configured paths

---

## Convention Over Configuration

### Standard Structure

One facets file per core, each file containing all audience variants for that core:

```
your_app/
├── cores/
│   ├── payment_core.rb
│   └── refund_core.rb
├── adapters/
│   ├── payment_adapter.rb
│   └── refund_adapter.rb
└── facets/
    ├── payment_facets.rb    # defines public, internal, ops  (core: :payment)
    └── refund_facets.rb     # defines public, internal, ops   (core: :refund)
```

Facets sharing the same audience name across cores are automatically grouped into one mounted API:
- `public (payment)` + `public (refund)` → `/public/v1` with `/payments` and `/refunds` resources

### Rails Structure

```
your_app/
├── app/
│   ├── cores/
│   │   ├── payment_core.rb
│   │   └── refund_core.rb
│   ├── adapters/
│   │   ├── payment_adapter.rb
│   │   └── refund_adapter.rb
│   └── facets/
│       ├── payment_facets.rb
│       └── refund_facets.rb
```

### Lib Structure

```
your_app/
├── lib/
│   ├── cores/
│   │   └── payment_core.rb
│   ├── adapters/
│   │   └── payment_adapter.rb
│   └── facets/
│       └── payment_facets.rb
```

---

## Basic Usage

### Rack Application

```ruby
# config.ru
require 'facera'

Rack::Builder.new do
  use Rack::CommonLogger

  # Auto-discovers and mounts everything
  Facera.auto_mount!(self)
end
```

### With Middleware

```ruby
Rack::Builder.new do
  use Rack::Reloader, 0 if ENV['RACK_ENV'] == 'development'
  use Rack::CommonLogger
  use Rack::Cors do
    allow do
      origins '*'
      resource '*', headers: :any, methods: [:get, :post, :put, :delete]
    end
  end

  Facera.auto_mount!(self)
end
```

### Rails Integration

```ruby
# config/application.rb
require 'facera'

# Facera automatically integrates via Railtie
# Cores and facets in app/cores/ and app/facets/ are auto-loaded
```

### Sinatra Integration

```ruby
require 'sinatra'
require 'facera'

Facera.auto_mount!(Sinatra::Application)

run Sinatra::Application
```

---

## Startup Logs

When `auto_mount!` runs, you'll see:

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
  Facets: 6

🚀 Mounting facets:
  ✓ public      → /api/public/v1               (6 endpoints, cores: payment, refund)
  ✓ internal    → /api/internal/v1             (11 endpoints, cores: payment, refund)
  ✓ ops         → /api/ops/v1                  (10 endpoints, cores: payment, refund)
  

📚 Introspection API:
  ✓ Mounted at /api/facera
  • /api/facera/introspect - Full introspection
  • /api/facera/cores - All cores
  • /api/facera/facets - All facets
  • /api/facera/openapi - OpenAPI specs

================================================================================
✨ Facera ready! 6 facets mounted
================================================================================
```

---

## Discovery Process

### 1. Detect Load Paths

Facera looks for:
- Current directory (`Dir.pwd`)
- Parent directory
- `app/` subdirectory (Rails-style)
- `lib/` subdirectory

### 2. Find Core Files

Searches for `**/*.rb` in:
- `{base}/cores/`
- `{base}/app/cores/`
- `{base}/lib/cores/`

### 3. Find Facet Files

Searches for `**/*.rb` in:
- `{base}/facets/`
- `{base}/app/facets/`
- `{base}/lib/facets/`

### 4. Load in Order

1. Cores first (sorted alphabetically)
2. Facets second (sorted alphabetically)

### 5. Generate APIs

For each facet:
- Creates Grape::API class
- Generates endpoints based on capabilities
- Applies field visibility rules

### 6. Mount at Paths

Paths are derived from the audience name. Facets sharing an audience name are grouped into one API:
- `public` (payment + refund) → `/api/public/v1` — serves `/payments` and `/refunds`
- `internal` (payment + refund) → `/api/internal/v1`   — serves `/payments` and `/refunds`
- `ops`     (payment + refund)     → `/api/ops/v1`  — serves `/payments`
- 
- Introspection                 → `/api/facera`
- Dashboard                     → `/facera` (if `config.dashboard = true`)

---

## Configuration

### Basic Configuration

```ruby
Facera.configure do |config|
  config.base_path = '/api'
  config.version = 'v1'
end
```

### Custom Paths (Optional)

By default, paths are auto-derived from the facet name. Override only when needed:

```ruby
Facera.configure do |config|
  # Override specific facets — all others keep their auto-derived paths
  config.facet_path :checkout, '/v2/checkout'
  config.facet_path :ledger, '/internal/v1'
end
```

### Disable Facets

```ruby
Facera.configure do |config|
  # Disable operator API in production
  config.disable_facet :operator unless ENV['ENABLE_OPERATOR_API']
end
```

---

## Manual Loading

If you need more control:

```ruby
# Load everything
Facera.load_all!

# Or load separately
Facera.load_cores!
Facera.load_facets!

# Custom load paths
Facera.load_all!(load_paths: ['/custom/path'])

# Then mount manually
Facera.auto_mount!(app)
```

---

## Framework Integration

### Pure Rack

```ruby
require 'facera'

run Rack::Builder.new {
  Facera.auto_mount!(self)
}
```

### Rails

```ruby
# Gemfile
gem 'facera'

# config/application.rb
require 'facera'

# That's it! Auto-loaded via Railtie
```

### Sinatra

```ruby
require 'sinatra'
require 'facera'

Facera.auto_mount!(Sinatra::Application)

run Sinatra::Application
```

### Custom Rack::Builder

```ruby
app = Rack::Builder.new do
  use SomeMiddleware

  # Auto-mount at root
  Facera.auto_mount!(self)

  # Or map to specific path
  map '/api' do
    Facera.auto_mount!(self)
  end
end

run app
```

---

## Example Application

### File Structure

```
payment_api/
├── cores/
│   └── payment_core.rb
├── adapters/
│   └── payment_adapter.rb
├── facets/
│   └── payment_facets.rb         # defines checkout, ledger  (core: :payment)
├── config/
│   └── facera.rb
├── config.ru
└── Gemfile
```

### config/facera.rb

Paths are optional — Facera derives them automatically:

```ruby
Facera.configure do |config|
  config.base_path = '/api'
  config.version = 'v1'
  # No facet_path config needed — derived from audience names:
  #   checkout -> /api/public/v1  (with /payments resource)
  #   ledger   -> /api/internal/v1    (with /payments resource)
end
```

### config.ru

```ruby
require 'facera'
require_relative 'config/facera'

app = Rack::Builder.new do
  use Rack::Reloader, 0 if ENV['RACK_ENV'] == 'development'
  use Rack::CommonLogger

  Facera.auto_mount!(self)
end

run app
```

### Run

```bash
rackup -p 9292
```

### Result

```
GET  /api/public/v1/health
POST /api/public/v1/payments
GET  /api/public/v1/payments/:id
GET  /api/public/v1/payments

GET  /api/internal/v1/health
POST /api/internal/v1/payments
GET  /api/internal/v1/payments/:id
GET  /api/internal/v1/payments
POST /api/internal/v1/payments/:id/confirm

GET  /api/facera/introspect
GET  /api/facera/cores
GET  /api/facera/facets
GET  /api/facera/openapi
```

---

## Best Practices

### 1. Use Conventional Structure

```
✅ cores/ and facets/ at root
✅ app/cores/ and app/facets/ for Rails
❌ random_folder/cores/
```

### 2. One Facets File Per Core

```ruby
# ✅ facets/payment_facets.rb — all payment audiences in one file
Facera.define_facet(:public,   core: :payment) { }
Facera.define_facet(:internal, core: :payment) { }
Facera.define_facet(:ops,      core: :payment) { }

# ✅ facets/refund_facets.rb — same audience names, different core
Facera.define_facet(:public,   core: :refund) { }  # merges with payment's checkout
Facera.define_facet(:internal, core: :refund) { }  # merges with payment's ledger
Facera.define_facet(:ops,      core: :refund) { }
```

### 3. Name Files and Facets Consistently

```
✅ payment_core.rb     -> define_core(:payment)
✅ payment_facets.rb   -> define_facet(:public, core: :payment)
                          define_facet(:internal, core: :payment)
✅ refund_facets.rb    -> define_facet(:public, core: :refund)
                          define_facet(:ops, core: :refund)
```

### 4. Configure Before Mounting

```ruby
# ✅ Good order
require 'facera'
require_relative 'config/facera'  # Configure
Facera.auto_mount!(self)          # Then mount

# ❌ Bad order
require 'facera'
Facera.auto_mount!(self)          # Mount
require_relative 'config/facera'  # Too late!
```

---

## Next Steps

- [Configuration](https://github.com/jcagarcia/facera/wiki/Configuration) - Authentication, paths, feature flags
- [Introspection](https://github.com/jcagarcia/facera/wiki/Introspection) - Explore mounted APIs at runtime
- [Examples](https://github.com/jcagarcia/facera/wiki/Examples) - Complete working examples
