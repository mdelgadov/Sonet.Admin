<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.1.0 (MINOR: endpoint specification and clarifications)
- Modified principles: None renamed
- Added sections: Endpoint specification for get Subscriber
- Removed sections: None
- Templates requiring updates: ⚠ pending review of plan-template.md, spec-template.md, tasks-template.md for endpoint alignment
- Follow-up TODOs: TODO(RATIFICATION_DATE): original adoption date needed
-->

# Sonet.AdminConstitution

## Constitution Version: 1.0.0
## Constitution Ratification Date: 11/12/2025

## Core Principles

This template establishes the foundational principles for building robust, maintainable, and scalable .NET web applications.

### 1. Code Quality First
- **Maintainability**: Write code that is easy to understand, modify, and extend
- **Readability**: Prioritize clear, self-documenting code over clever solutions
- **Testability**: Design with testing in mind from the start
- **Simplicity**: Follow KISS (Keep It Simple, Stupid) principle

### 2. Performance & Scalability
- Design for horizontal scalability
- Optimize database queries and API calls
- Implement caching strategies appropriately
- Monitor and measure performance metrics

### 3. Security by Design
- Never trust user input - validate and sanitize everything
- Implement proper authentication and authorization
- Follow OWASP Top 10 security guidelines
- Keep dependencies up to date
- Use secrets management (never commit secrets)

### 4. Modern Development Practices
- Follow Domain-Driven Design (DDD) principles
- Apply SOLID principles consistently
- Use dependency injection throughout
- Implement proper error handling and logging
- Version all APIs

### 5. Team Collaboration
- Write comprehensive documentation
- Conduct thorough code reviews
- Follow consistent naming conventions
- Maintain backward compatibility when possible
- Communicate changes effectively

### 6. Continuous Improvement
- Refactor continuously
- Update dependencies regularly
- Monitor and act on metrics
- Learn from production issues
- Stay current with .NET ecosystem

## Technology Stack Preferences

### Backend
- **.NET 10**: Latest LTS version
- **ASP.NET Core**: Web framework
- **Entity Framework Core**: ORM
- **MediatR**: CQRS pattern implementation
- **FluentValidation**: Input validation

### Database
- **PostgreSQL** or **SQL Server**: Primary database
- **Redis**: Caching and session storage

### DevOps
- **Docker**: Containerization
- **Azure Pipelines**: CI/CD
- **Azure**: Cloud hosting

## Project Structure Philosophy

Every project should follow a clean architecture pattern:

1. **Presentation Layer**: Controllers, Views, API endpoints
2. **Application Layer**: Business logic, use cases, DTOs
3. **Domain Layer**: Entities, value objects, domain events
4. **Infrastructure Layer**: Data access, external services, file system

## Quality Gates

All code must pass these gates before merging:

1. ✅ All unit tests pass
2. ✅ Code coverage > 80%
3. ✅ No critical security vulnerabilities
4. ✅ Linting and formatting checks pass
5. ✅ Peer review approval
6. ✅ Integration tests pass
7. ✅ Performance benchmarks met

## Change Management


## Related Standards and Supporting Documents

To ensure consistency and quality across all .NET projects, the following documents are considered authoritative and must be followed in addition to this constitution:

- [Development Rules](./specifications/rules.md): Detailed code review, workflow, testing, security, and deployment requirements.
- [Naming Conventions](./specifications/naming-conventions.md): Standards for naming code elements, files, APIs, and database objects.
- [Best Practices](./specifications/best-practices.md): Recommended patterns, modern C# features, error handling, logging, and architecture guidance.


## Specifications

Also, use the following documents to align to the styles and options in your code.

- [Architecture](./specifications/architecture.md): Detailed samples of common patterns.
- [Performance](./specifications/preformance.md): Performance indicators criteria and detailed sample of performance optimized common patterns.
- [Security](./specifications/security.md): Detailed sample of JWT creation.
- [Testing](./specifications/testing.md): Test coverage criteria and detailed sample of testing optimized common patterns.

All contributors and reviewers must consult these documents during development, code review, and onboarding. Automated tools and CI/CD pipelines should enforce compliance with these standards.
