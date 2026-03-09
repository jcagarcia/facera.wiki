# Facera Wiki

Welcome to the Facera documentation! This wiki provides comprehensive guides for building multi-facet APIs from a single semantic core.

---

## What is Facera?

Facera is a Ruby framework that lets you:
- **Define once** - Single semantic core for your domain
- **Project many** - Multiple API facets for different consumers
- **Zero duplication** - Auto-generated REST APIs
- **Guaranteed consistency** - All facets share core logic

---

## Getting Started

New to Facera? Start here:

1. **[Quick Start](https://github.com/jcagarcia/facera#quick-start)** - Get up and running in 5 minutes
2. **[Core Concepts](https://github.com/jcagarcia/facera/wiki/Core-Concepts)** - Understand cores and facets
3. **[Examples](https://github.com/jcagarcia/facera/wiki/Examples)** - See complete working examples

---

## Documentation

### Fundamentals

Learn the core concepts and how to use them:

- **[Core Concepts](https://github.com/jcagarcia/facera/wiki/Core-Concepts)** - Understanding the facet model
  - What are cores and facets?
  - Why this architecture?
  - Design principles

- **[Defining Cores](https://github.com/jcagarcia/facera/wiki/Defining-Cores)** - Define your domain model
  - Entities and attributes
  - Capabilities (create, get, list, actions)
  - Invariants and business rules
  - Complete examples

- **[Defining Facets](https://github.com/jcagarcia/facera/wiki/Defining-Facets)** - Create consumer-specific views
  - Field visibility control
  - Capability access control
  - Computed fields
  - Error handling
  - Complete examples

- **[Implementing Business Logic](https://github.com/jcagarcia/facera/wiki/Implementing-Business-Logic)** - Implement capabilities
  - Adapter pattern (recommended)
  - Inline execute blocks
  - Auto-discovery
  - Testing adapters
  - Working with ActiveRecord

### Features

Explore Facera's powerful features:

- **[API Generation](https://github.com/jcagarcia/facera/wiki/API-Generation)** - Auto-generated REST APIs
  - Generated endpoints
  - Request/response formats
  - HTTP status codes
  - Query parameters

- **[Auto-Mounting](https://github.com/jcagarcia/facera/wiki/Auto-Mounting)** - Zero-config discovery
  - Convention over configuration
  - Directory structure
  - Framework integration (Rails, Sinatra, Rack)
  - Startup process

- **[Configuration](https://github.com/jcagarcia/facera/wiki/Configuration)** - Customize your setup
  - Path configuration
  - Authentication strategies
  - Conditional facets
  - Feature flags
  - Environment-specific config

- **[Introspection](https://github.com/jcagarcia/facera/wiki/Introspection)** - Explore APIs at runtime
  - Introspection API endpoints
  - OpenAPI generation
  - Programmatic access
  - Use cases

### Advanced

Take your knowledge further:

- **[Examples](https://github.com/jcagarcia/facera/wiki/Examples)** - Complete working examples
  - Phase examples (01-04)
  - Runnable server
  - Testing examples
  - Real-world scenarios

- **[Deployment](https://github.com/jcagarcia/facera/wiki/Deployment)** - Production deployment
  - Web servers (Puma, Unicorn)
  - Docker & Docker Compose
  - Kubernetes
  - AWS, Heroku
  - Monitoring & security

- **[Architecture](https://github.com/jcagarcia/facera/wiki/Architecture)** - Internal design
  - Design principles
  - System architecture
  - Core components
  - Request flow
  - Extension points

### Contributing

Help make Facera better:

- **[Contributing](https://github.com/jcagarcia/facera/wiki/Contributing)** - Contribution guidelines
  - Development workflow
  - Code style
  - Testing requirements
  - Pull request process

---

## Quick Reference

### Common Tasks

**Define a core:**
```ruby
Facera.define_core(:payment) do
  entity :payment do
    attribute :amount, :money, required: true
  end

  capability :create_payment, type: :create do
    entity :payment
    requires :amount
  end
end
```

**Define a facet:**
```ruby
Facera.define_facet(:external, core: :payment) do
  expose :payment do
    fields :id, :amount, :status
  end
  allow_capabilities :create_payment
end
```

**Mount everything:**
```ruby
Rack::Builder.new do
  Facera.auto_mount!(self)
end
```

---

## Resources

### Links

- [GitHub Repository](https://github.com/jcagarcia/facera)
- [RubyGems Page](https://rubygems.org/gems/facera)
- [Issue Tracker](https://github.com/jcagarcia/facera/issues)
- [Discussions](https://github.com/jcagarcia/facera/discussions)

### External Documentation

- [Grape Framework](https://github.com/ruby-grape/grape) - API framework used by Facera
- [Rack](https://github.com/rack/rack) - Ruby web server interface
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)

---

## Navigation by Topic

### I want to...

**Learn the basics:**
- [Understand what Facera is](https://github.com/jcagarcia/facera/wiki/Core-Concepts)
- [See working examples](https://github.com/jcagarcia/facera/wiki/Examples)
- [Get started quickly](https://github.com/jcagarcia/facera#quick-start)

**Define my domain:**
- [Create entities and capabilities](https://github.com/jcagarcia/facera/wiki/Defining-Cores)
- [Add business rules and invariants](https://github.com/jcagarcia/facera/wiki/Defining-Cores#invariants)
- [Define state transitions](https://github.com/jcagarcia/facera/wiki/Defining-Cores#action-state-transitions)
- [Implement business logic](https://github.com/jcagarcia/facera/wiki/Implementing-Business-Logic)

**Create APIs:**
- [Define facets for different consumers](https://github.com/jcagarcia/facera/wiki/Defining-Facets)
- [Control field visibility](https://github.com/jcagarcia/facera/wiki/Defining-Facets#field-visibility)
- [Control capability access](https://github.com/jcagarcia/facera/wiki/Defining-Facets#capability-access-control)
- [Add computed fields](https://github.com/jcagarcia/facera/wiki/Defining-Facets#computed-fields)

**Configure my app:**
- [Set up authentication](https://github.com/jcagarcia/facera/wiki/Configuration#authentication)
- [Configure paths](https://github.com/jcagarcia/facera/wiki/Configuration#path-configuration)
- [Enable/disable features](https://github.com/jcagarcia/facera/wiki/Configuration#feature-flags)
- [Environment-specific config](https://github.com/jcagarcia/facera/wiki/Configuration#environment-specific-configuration)

**Deploy to production:**
- [Run with Puma/Unicorn](https://github.com/jcagarcia/facera/wiki/Deployment#web-servers)
- [Deploy with Docker](https://github.com/jcagarcia/facera/wiki/Deployment#docker)
- [Deploy to Kubernetes](https://github.com/jcagarcia/facera/wiki/Deployment#kubernetes)
- [Deploy to AWS/Heroku](https://github.com/jcagarcia/facera/wiki/Deployment#aws)

**Explore my APIs:**
- [Use introspection endpoints](https://github.com/jcagarcia/facera/wiki/Introspection#introspection-api)
- [Generate OpenAPI specs](https://github.com/jcagarcia/facera/wiki/Introspection#openapi-generation)
- [Inspect programmatically](https://github.com/jcagarcia/facera/wiki/Introspection#programmatic-introspection)

**Contribute:**
- [Set up development environment](https://github.com/jcagarcia/facera/wiki/Contributing#development-setup)
- [Submit a pull request](https://github.com/jcagarcia/facera/wiki/Contributing#pull-request-guidelines)
- [Report a bug](https://github.com/jcagarcia/facera/wiki/Contributing#areas-to-contribute)

---

## Support

Need help?

- 📚 Read the [documentation](#documentation)
- 💬 Ask in [Discussions](https://github.com/jcagarcia/facera/discussions)
- 🐛 Report bugs in [Issues](https://github.com/jcagarcia/facera/issues)

---

## License

Facera is released under the [MIT License](https://github.com/jcagarcia/facera/blob/main/LICENSE).

---

**One semantic core. Multiple API facets. Zero duplication.**

Happy building! 💎
