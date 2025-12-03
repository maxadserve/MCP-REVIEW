# C# .NET 8 Backend Code Review Checklist

> **Version**: 2.0 | **Last Updated**: 2025-12-03 | **Target**: Enterprise-grade applications

---

## Review Workflow

### Pre-Review Checklist
- [ ] **Change scope** - PR description clearly outlines changes and business impact
- [ ] **No formatting-only commits** - Run formatters in separate commits if needed
- [ ] **No breaking changes without migration plan** - Document deprecation path for public APIs
- [ ] **Test coverage** - Automated tests added for new functionality (target: 80%+ coverage)
- [ ] **Documentation** - Architecture Decision Records (ADRs) updated for significant changes

---

## General .NET Standards

### Code Organization & Architecture
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Project structure** - Follow Clean Architecture or similar pattern (Domain, Application, Infrastructure, API layers) | 🔴 Critical | Roslyn analyzers |
| **Dependency direction** - Dependencies point inward (API → Application → Domain); validate with NDepend | 🔴 Critical | NDepend/Roslyn |
| **Interface segregation** - Interfaces are focused and cohesive; avoid "fat" interfaces | 🟡 High | SonarQube |
| **Separation of concerns** - Business logic separated from infrastructure concerns; domain models lean | 🟡 High | Manual |
| **Architectural consistency** - All services follow the chosen pattern (no mixed paradigms) | 🟡 High | Architecture tests |

### C# Language Features & Best Practices
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Nullable reference types** - Enabled and properly configured (`<Nullable>enable</Nullable>`); warnings treated as errors in CI | 🔴 Critical | Roslyn, C# compiler |
| **Pattern matching** - Use modern C# 12+ pattern matching for clarity; avoid nested if-else chains | 🟡 High | SonarQube |
| **Records vs Classes** - Use records for immutable DTOs and value objects; sealed for public records | 🟡 High | Manual |
| **Global usings** - Organized in `GlobalUsings.cs`; avoid excessive global namespaces | 🟢 Medium | StyleCop |
| **File-scoped namespaces** - Use consistently to reduce indentation depth | 🟢 Medium | StyleCop |
| **Primary constructors** - Use for dependency injection in simple classes; avoid in complex scenarios | 🟢 Medium | Manual |
| **Discard patterns** - Use `_` correctly; avoid ignoring important return values | 🟡 High | Roslyn analyzers

### Async/Await & Performance
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Async all the way** - No async-over-sync (`.Result`, `.Wait()`) or sync-over-async antipatterns; async void forbidden (except event handlers) | 🔴 Critical | AsyncFixer |
| **ConfigureAwait** - Used in library code (`ConfigureAwait(false)`); acceptable in UI/API layers | 🟡 High | AsyncFixer |
| **Cancellation tokens** - Passed through entire async chain; default value only at API boundary | 🔴 Critical | AsyncFixer |
| **Concurrent collections** - Used for thread-safe operations; not `Dictionary` in concurrent scenarios | 🔴 Critical | Manual |
| **ValueTask optimization** - Used only for hot paths with synchronous fast-path (measure before implementing) | 🟢 Medium | Manual code review |
| **IAsyncEnumerable** - Used for streaming scenarios; documented with expected memory behavior | 🟡 High | Manual |
| **Task.Run usage** - Only for compute-bound work; never for I/O-bound operations | 🔴 Critical | AsyncFixer

### Error Handling & Logging
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Global exception handling** - IExceptionHandler middleware configured; all exceptions logged before response | 🔴 Critical | Integration tests |
| **Custom exceptions** - Domain-specific exceptions inherit from base exception; no sensitive data in messages | 🟡 High | Manual code review |
| **Result pattern** - Used for expected failures (validation, business rules); exceptions for unexpected errors | 🟡 High | Manual |
| **Structured logging** - All logs use named parameters `{OrderId}` not string concatenation; no PII in logs | 🔴 Critical | SonarQube, logging analyzers |
| **Log levels** - Trace/Debug for detailed flow; Info for business events; Warn for recoverable issues; Error for failures | 🟡 High | Manual |
| **Correlation IDs** - Automatically injected; propagated across async calls and service boundaries | 🔴 Critical | Manual |
| **Sensitive data** - Passwords, tokens, PII never logged; use masking for secrets in logs | 🔴 Critical | Semantic logging analyzers |
| **Log retention policy** - Documented; high-volume logs filtered appropriately to prevent disk exhaustion | 🟡 High | Infrastructure review

## API Design & Web Standards

### ASP.NET Core Best Practices
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Minimal APIs or Controllers** - Consistent approach throughout codebase; no mixing without justification | 🟡 High | Architecture tests |
| **Model validation** - FluentValidation preferred for complex rules; custom validators for domain logic | 🔴 Critical | Manual |
| **API versioning** - Semantic versioning; deprecation policy documented (e.g., 12-month support window) | 🟡 High | Manual |
| **OpenAPI/Swagger** - Generated from code annotations; examples provided; deprecated endpoints marked | 🟡 High | Swagger validation |
| **Response caching** - Cache-Control headers set appropriately; ETag support for conditional requests | 🟡 High | Manual |
| **Rate limiting** - Implemented with sliding window algorithm; per-user/per-IP strategy documented | 🟡 High | Integration tests |
| **Middleware ordering** - Correct pipeline order (exception → logging → auth → rate limit → routing) | 🔴 Critical | Integration tests |
| **Request size limits** - Configured to prevent DoS; multipart upload size restrictions | 🟡 High | Configuration review

### RESTful Design
| Item | Risk Level | Automation |
|------|-----------|----------|
| **HTTP verbs** - Correct semantics: GET (safe, idempotent), POST (create), PUT (replace), PATCH (partial), DELETE (remove) | 🔴 Critical | API contract testing |
| **Status codes** - 2xx (success), 3xx (redirect), 4xx (client error), 5xx (server error); use 201 for creation, 204 for deletion | 🔴 Critical | API contract testing |
| **Resource naming** - Lowercase plural nouns (`/users`, `/orders`); kebab-case for multi-word resources; no verbs | 🟡 High | Linting |
| **Pagination** - Implemented with limit/offset or cursor-based; max page size enforced; default size reasonable | 🟡 High | Integration tests |
| **Filtering/Sorting** - OData conventions or GraphQL; documented sorting columns; validated to prevent expression injection | 🟡 High | Manual |
| **HATEOAS** - Included in responses if hypermedia discovery required; not always necessary for modern APIs | 🟢 Medium | Manual |
| **Error responses** - RFC 7807 Problem Details format; `application/problem+json` content type; includes trace ID | 🟡 High | API contract tests

### Security (OWASP Top 10 Focus)
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Authentication** - JWT (RS256/ES256 asymmetric preferred) or secure cookies (HttpOnly, Secure, SameSite flags); MFA for admin endpoints | 🔴 Critical | Integration tests, OWASP ZAP |
| **Authorization** - Policy-based access control; principle of least privilege; role hierarchy documented | 🔴 Critical | Unit/integration tests |
| **CORS** - Explicit origin allowlist (never `*`); credentials flag configured correctly; preflight properly handled | 🔴 Critical | Integration tests |
| **Input validation** - Whitelist validation; type checking; length limits; range validation for numbers | 🔴 Critical | Unit tests, SAST |
| **SQL injection** - Parameterized queries always; no string concatenation; validate ORM-generated queries | 🔴 Critical | SAST (SonarQube) |
| **Secrets management** - No hardcoded secrets; use Azure Key Vault/AWS Secrets Manager; rotate regularly; audit access | 🔴 Critical | Secret scanning tools |
| **HTTPS enforcement** - HSTS header set; TLS 1.2+ only; certificate pinning for mobile clients | 🔴 Critical | Security headers validation |
| **XSS prevention** - Output encoding; Content Security Policy headers; no `innerHTML` with user data | 🔴 Critical | SAST, browser security |
| **CSRF protection** - Anti-CSRF tokens for state-changing operations; SameSite cookie attribute | 🟡 High | Integration tests |
| **Encryption at rest** - Sensitive data encrypted in database; encryption keys rotated; backup encryption verified | 🔴 Critical | Infrastructure audit |
| **Rate limiting + Account lockout** - Progressive delays; IP-based and account-based limits; monitoring for brute force | 🟡 High | Integration tests |
| **Dependency vulnerabilities** - Snyk/Dependabot enabled; critical updates applied within SLA; security advisories reviewed | 🔴 Critical | Dependabot/Snyk |
| **API security headers** - X-Content-Type-Options, X-Frame-Options, X-XSS-Protection, Strict-Transport-Security | 🟡 High | Security headers validation

## Data Access & Entity Framework Core

### EF Core Best Practices
| Item | Risk Level | Automation |
|------|-----------|----------|
| **DbContext lifetime** - Scoped per request; never singleton; use dependency injection | 🔴 Critical | Integration tests |
| **Async queries** - Always use async methods (`ToListAsync`, `FirstOrDefaultAsync`, `AnyAsync`); avoid `.ToList().First()` | 🔴 Critical | AsyncFixer |
| **Tracking behavior** - Use `AsNoTracking()` for read-only queries; document when tracking needed | 🟡 High | Manual code review |
| **Projection to DTO** - Always project to DTOs instead of returning entities; reduces payload and prevents lazy loading surprises | 🟡 High | Manual |
| **Eager loading** - Use `.Include()` to prevent N+1 queries; profile query plans; consider split queries for large includes | 🟡 High | Integration performance tests |
| **Split queries** - Use `.AsSplitQuery()` for complex includes to prevent cartesian explosion | 🟡 High | Manual |
| **Raw SQL** - Use `ExecuteAsync`/`FromSqlInterpolated` only when LINQ insufficient; never string concatenation | 🔴 Critical | SAST |
| **Change tracking** - Understand DetectChanges behavior; use `ChangeTracker.Clear()` to reset state when needed | 🟡 High | Manual |
| **Transaction scope** - Explicit transactions for multi-operation workflows; SavepointName used appropriately | 🟡 High | Integration tests

### Database Design
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Migrations** - Code-first migrations tracked in source control; migration names semantic; idempotent scripts | 🔴 Critical | Version control rules |
| **Indexes** - Performance-critical queries have indexes; covering indexes for frequently scanned columns; statistics updated | 🟡 High | Query plan analysis |
| **Constraints** - Foreign keys enforce referential integrity; unique constraints prevent duplicates; check constraints for domain logic | 🟡 High | Schema review |
| **Naming conventions** - Singular table names (or plural, consistently); PascalCase columns; avoid reserved keywords | 🟢 Medium | Linting |
| **Optimistic concurrency** - Rowversion/timestamp columns for conflict detection; documented concurrency strategy | 🟡 High | Integration tests |
| **Soft deletes** - Used for audit trails; filtering logic correctly applied everywhere; consider timestamp-based retention | 🟡 High | Integration tests |
| **Partitioning strategy** - For large tables (100M+ rows), document partitioning approach; retention policy defined | 🟡 High | Infrastructure review |
| **Database backup** - Automated backups tested; recovery time objective (RTO) and recovery point objective (RPO) documented | 🔴 Critical | Infrastructure audit |
| **Query performance baseline** - Slow query logs monitored; query execution plans reviewed; indexes validated | 🟡 High | APM monitoring

## Dependency Injection & Configuration

### DI Container Usage
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Service lifetimes** - Correct use: Transient (stateless utilities), Scoped (DbContext, UoW), Singleton (caches, loggers); no scoped→singleton | 🔴 Critical | Unit tests |
| **Interface registration** - All dependencies registered explicitly; no circular dependencies; use Microsoft.Extensions.DependencyInjection | 🟡 High | Manual |
| **Factory pattern** - Used for complex object creation; registered with `AddTransient(typeof(T), factory)` pattern | 🟡 High | Manual |
| **Options pattern** - Strongly-typed configuration via `IOptions<T>` or `IOptionsMonitor<T>` for reloadable config | 🟡 High | Manual |
| **Service resolution** - No service locator anti-pattern; never resolve from `IServiceProvider` in domain code | 🟡 High | Manual code review |
| **Keyed services** - Used for multiple implementations of same interface (requires .NET 8+) | 🟢 Medium | Manual

### Configuration Management
| Item | Risk Level | Automation |
|------|-----------|----------|
| **appsettings.json** - Base settings; environment overrides in `appsettings.{Environment}.json`; source control excludes secrets | 🟡 High | Git hooks |
| **IOptions<T>** - Strongly-typed configuration classes; validation rules defined; FluentValidation for complex scenarios | 🟡 High | Manual |
| **Configuration validation** - Startup validation via `ValidateDataAnnotations()` or custom validators; fail fast | 🟡 High | Integration tests |
| **User secrets** - Used for local development; `.gitignore` includes user secrets; documented in README | 🟡 High | Git hooks |
| **Environment variables** - Used for sensitive production config; documented variable names; no defaults for secrets | 🔴 Critical | Infrastructure review |
| **Configuration inheritance** - Hierarchy respected: `appsettings.json` → environment-specific → environment variables | 🟡 High | Manual |
| **Feature flags** - Runtime feature toggling via configuration; documented flags; gradual rollout support | 🟡 High | Feature flag service tests

## Testing & Quality

### Unit Testing
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Test coverage** - Critical business logic 80%+ covered; domain models 100%; use coverage tools (Coverlet) | 🟡 High | Coverage.io/SonarQube |
| **Arrange-Act-Assert** - Clear AAA structure; single assertion per test (or logical group); descriptive failure messages | 🟡 High | Manual |
| **Mocking** - Interfaces mocked with Moq; verify critical interactions; avoid mocking concrete classes | 🟡 High | Manual code review |
| **Test data builders** - Use builders (Builder pattern) for complex objects; TestData factories for seeding | 🟡 High | Manual |
| **Parameterized tests** - Use `[Theory]` with `[InlineData]` or `[MemberData]` for multiple scenarios | 🟢 Medium | Manual |
| **Test naming** - `Should_ReturnExpectedValue_When_Condition()` or `Given_Condition_When_Action_Then_Assertion()` | 🟢 Medium | StyleCop |
| **Edge cases** - Null inputs, empty collections, boundary values tested; exception throwing validated | 🟡 High | Manual |
| **Test isolation** - No test interdependencies; database per test via in-memory or containerized instances | 🟡 High | Integration tests |
| **Fast unit tests** - Pure unit tests complete in <100ms; use in-memory implementations for external dependencies | 🟡 High | CI/CD timing

### Integration Testing
| Item | Risk Level | Automation |
|------|-----------|----------|
| **WebApplicationFactory** - Used for API integration tests; custom WebApplicationFactory for dependency overrides | 🟡 High | Integration test suite |
| **Test database** - Isolated per test; use Testcontainers for real database (SQL Server/PostgreSQL) or in-memory | 🟡 High | Integration tests |
| **Test fixtures** - IAsyncLifetime for async setup/cleanup; shared fixtures via XUnit collection definitions | 🟡 High | Manual |
| **Authentication testing** - JWT token generation in tests; role-based access scenarios; token expiration tested | 🟡 High | Integration tests |
| **External services** - Wiremock/Moq for HTTP calls; documented mock behavior; timeouts configured | 🟡 High | Integration tests |
| **End-to-end scenarios** - Critical user journeys tested; data consistency verified across operations | 🟡 High | E2E test suite |
| **Performance benchmarking** - API response times baseline established; degradation alerts configured | 🟢 Medium | BenchmarkDotNet/APM |
| **Rollback testing** - Migration rollbacks tested; downtime windows validated | 🟡 High | Integration tests

## Performance & Optimization

### Caching Strategies
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Memory cache** - IMemoryCache for application-specific data; absolute/sliding expiration configured; monitoring for memory bloat | 🟡 High | Memory profiler |
| **Distributed cache** - Redis for multi-instance deployments; cache-aside pattern; TTL strategy documented | 🟡 High | Redis monitoring |
| **Response caching** - HTTP Cache-Control headers set correctly; Vary header used for conditional caching | 🟡 High | HTTP cache validation |
| **Cache invalidation** - Strategy documented (TTL, event-driven, manual); stale data tolerance defined | 🟡 High | Integration tests |
| **Cache stampede prevention** - Lock mechanisms to prevent thundering herd; probabilistic early expiration | 🟡 High | Load testing

### Performance Considerations
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Database queries** - N+1 problems identified and fixed; query plans profiled; query timeouts set | 🔴 Critical | Query analysis tools |
| **Bulk operations** - `ExecuteUpdateAsync`/`ExecuteDeleteAsync` for batch operations; `BulkInsert` for large imports | 🟡 High | Integration performance tests |
| **Background tasks** - Hosted services with graceful shutdown; resilience patterns (retry, circuit breaker) implemented | 🟡 High | Integration tests |
| **Connection pooling** - Database connection pool configured; min/max pool size tuned for workload; monitor pool exhaustion | 🟡 High | APM monitoring |
| **Memory allocations** - Avoid large object heap (LOH) allocations in hot paths; use `stackalloc` for small arrays | 🟢 Medium | Memory profiler |
| **GC pressure** - Minimize allocations in request paths; use object pooling for reusable buffers (ArrayPool) | 🟡 High | Memory profiler |
| **SLA compliance** - P95/P99 response time SLAs defined; alerts configured for breaches; capacity planning data collected | 🔴 Critical | APM monitoring |
| **Load testing** - Baseline performance under expected load; spike behavior validated; graceful degradation tested | 🟡 High | Load test suite

## Common .NET Antipatterns to Avoid

### Code Smells & Antipatterns
| Item | Risk Level | Automation |
|------|-----------|----------|
| **God classes** - Classes >500 LOC with multiple responsibilities; refactor into single-responsibility classes | 🟡 High | SonarQube |
| **Anemic domain model** - Domain objects with only properties; business logic belongs in domain, not services | 🟡 High | Manual code review |
| **Service locator** - Never use `IServiceProvider` as locator; use constructor injection exclusively | 🟡 High | Roslyn analyzers |
| **Tight coupling** - Depend on abstractions (interfaces), not concretions; use dependency injection | 🟡 High | NDepend |
| **Premature optimization** - Profile before optimizing; document performance decisions with justification | 🟢 Medium | Manual |
| **Dead code** - Unused methods, properties, fields removed; no commented-out code | 🟡 High | SonarQube |
| **Magic numbers** - Constants extracted to named constants with clear intent | 🟢 Medium | StyleCop |
| **Swallowing exceptions** - Empty catch blocks forbidden; log before rethrowing or use Result pattern | 🔴 Critical | SonarQube

### Async Antipatterns
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Async void** - Forbidden except for event handlers; use `async Task` for trackable operations | 🔴 Critical | AsyncFixer |
| **Task.Run in async** - Only for CPU-bound work; never for I/O operations (database, HTTP, file I/O) | 🔴 Critical | AsyncFixer |
| **Blocking async (.Result/.Wait)** - Never use; causes deadlocks in synchronous contexts; always await | 🔴 Critical | AsyncFixer |
| **Missing ConfigureAwait** - Use in library/shared code to prevent SynchronizationContext issues | 🟡 High | AsyncFixer |
| **Fire and forget tasks** - Never fire and forget; use BackgroundService or properly handle exceptions | 🔴 Critical | AsyncFixer |
| **Async over sync over async** - No `.Result` calls to wrap async as sync; design API as async from start | 🔴 Critical | AsyncFixer

### EF Core Pitfalls
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Lazy loading** - Disabled by default; use explicit `.Include()` instead; never depend on implicit lazy loads | 🔴 Critical | Configuration review |
| **Multiple contexts** - One DbContext per request; multiple contexts cause tracking conflicts; use explicit AsNoTracking | 🟡 High | Integration tests |
| **Raw SQL injection** - Use `FromSqlInterpolated` with parameterized strings; never use string concatenation | 🔴 Critical | SAST |
| **Over-fetching** - Project to DTOs; select only required columns; benchmark query impact | 🟡 High | Query analysis |
| **Sync over async** - Never use `.Result`/`.Wait()` on EF queries; async all the way | 🔴 Critical | AsyncFixer |
| **Cartesian explosion** - Be cautious with multiple `.Include()` on collections; use `.AsSplitQuery()` or separate queries | 🟡 High | Manual code review |
| **ChangeTracker leaks** - Clear change tracker after bulk operations; document intentional tracking scenarios | 🟡 High | Manual |
| **Shadow properties** - Document all shadow properties; avoid hidden state changes | 🟡 High | Manual

## Modern .NET 8 Features

### Performance Improvements
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Native AOT** - Consider for microservices to reduce startup time and memory; requires testing for reflection issues | 🟢 Medium | AOT compilation test |
| **Frozen collections** - Use for read-only reference data (e.g., lookup tables) to enable AOT and optimize GC | 🟢 Medium | Manual |
| **SearchValues** - Use `System.Text.SearchValues` for efficient string/character searching in hot paths | 🟢 Medium | Microbenchmarking |
| **Time abstraction** - Inject `TimeProvider` instead of `DateTime.UtcNow` for testability and consistency | 🟡 High | Unit tests |
| **SIMD operations** - Use `Vector<T>` for vectorized operations on large datasets | 🟢 Medium | Microbenchmarking |

### New Language Features
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Primary constructors** - Use for simple dependency injection scenarios; avoid in complex classes | 🟢 Medium | Manual |
| **Collection expressions** - Use `[.. collection]` syntax for collection initialization and spreading | 🟢 Medium | Manual |
| **Alias any type** - Use `using MyAlias = SomeNamespace.ComplexGenericType<string, int>;` for clarity | 🟢 Medium | Manual |
| **Interceptors** - Consider for logging/caching AOP; document interceptor behavior clearly | 🟢 Medium | Manual |
| **Required keyword** - Mark required properties; constructor validation at compile-time | 🟡 High | Roslyn analyzers |

### API Improvements
| Item | Risk Level | Automation |
|------|-----------|----------|
| **Identity API endpoints** - Use built-in endpoints if suitable; customization possible for complex scenarios | 🟡 High | Integration tests |
| **Keyed services** - Use for multiple implementations of same interface; DI container support built-in | 🟡 High | Unit tests |
| **IExceptionHandler** - Central exception handling middleware; preferred over custom middleware | 🟡 High | Integration tests |
| **Built-in resilience** - Polly integration for retry/circuit breaker patterns; document resilience strategy | 🟡 High | Integration tests |
| **JSON serialization improvements** - Use source-generated serializers for performance and AOT compatibility | 🟡 High | Benchmarking

## Example Patterns

### Clean Architecture Service
```csharp
public interface IOrderService
{
    Task<Result<OrderDto>> CreateOrderAsync(CreateOrderCommand command, CancellationToken cancellationToken);
}

public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly IUnitOfWork _unitOfWork;
    private readonly ILogger<OrderService> _logger;

    public OrderService(
        IOrderRepository orderRepository,
        IUnitOfWork unitOfWork,
        ILogger<OrderService> logger)
    {
        _orderRepository = orderRepository;
        _unitOfWork = unitOfWork;
        _logger = logger;
    }

    public async Task<Result<OrderDto>> CreateOrderAsync(
        CreateOrderCommand command, 
        CancellationToken cancellationToken)
    {
        try
        {
            var order = Order.Create(command.CustomerId, command.Items);
            
            await _orderRepository.AddAsync(order, cancellationToken);
            await _unitOfWork.SaveChangesAsync(cancellationToken);
            
            _logger.LogInformation("Order {OrderId} created for customer {CustomerId}", 
                order.Id, command.CustomerId);
            
            return Result<OrderDto>.Success(order.ToDto());
        }
        catch (DomainException ex)
        {
            _logger.LogWarning(ex, "Domain validation failed");
            return Result<OrderDto>.Failure(ex.Message);
        }
    }
}
```

### Minimal API Endpoint
```csharp
app.MapPost("/api/orders", async (
    CreateOrderRequest request,
    IOrderService orderService,
    IValidator<CreateOrderRequest> validator,
    CancellationToken cancellationToken) =>
{
    var validationResult = await validator.ValidateAsync(request, cancellationToken);
    if (!validationResult.IsValid)
        return Results.ValidationProblem(validationResult.ToDictionary());

    var command = request.ToCommand();
    var result = await orderService.CreateOrderAsync(command, cancellationToken);

    return result.IsSuccess
        ? Results.Created($"/api/orders/{result.Value.Id}", result.Value)
        : Results.BadRequest(result.Error);
})
.RequireAuthorization()
.WithName("CreateOrder")
.WithOpenApi()
.Produces<OrderDto>(StatusCodes.Status201Created)
.Produces<ValidationProblemDetails>(StatusCodes.Status400BadRequest);
```

### Global Exception Handler
```csharp
public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;

    public GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    {
        _logger = logger;
    }

    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        _logger.LogError(exception, "Exception occurred: {Message}", exception.Message);

        var problemDetails = new ProblemDetails
        {
            Status = StatusCodes.Status500InternalServerError,
            Title = "Server error",
            Type = "https://datatracker.ietf.org/doc/html/rfc7231#section-6.6.1"
        };

        httpContext.Response.StatusCode = problemDetails.Status.Value;

        await httpContext.Response.WriteAsJsonAsync(problemDetails, cancellationToken);

        return true;
    }
}
```

### Domain Event Pattern
```csharp
// Publish domain events to decouple aggregates
public abstract class Entity
{
    private readonly List<DomainEvent> _domainEvents = new();
    public IReadOnlyCollection<DomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    protected void RaiseDomainEvent(DomainEvent domainEvent)
    {
        _domainEvents.Add(domainEvent);
    }

    public void ClearDomainEvents()
    {
        _domainEvents.Clear();
    }
}

// Dispatch in Unit of Work
public async Task SaveChangesAsync(CancellationToken cancellationToken)
{
    var domainEvents = ChangeTracker
        .Entries<Entity>()
        .SelectMany(x => x.Entity.DomainEvents)
        .ToList();

    await base.SaveChangesAsync(cancellationToken);

    foreach (var domainEvent in domainEvents)
    {
        await _domainEventDispatcher.PublishAsync(domainEvent, cancellationToken);
    }
}
```

### Result Pattern with Error Handling
```csharp
public abstract record Result
{
    public sealed record Success : Result;
    public sealed record Failure(string Error) : Result;
}

public abstract record Result<T>
{
    public sealed record Success(T Value) : Result<T>;
    public sealed record Failure(string Error) : Result<T>;
}

// Usage eliminates exceptions for expected failures
var result = await orderService.CreateOrderAsync(command, ct);
var response = result switch
{
    Result<OrderDto>.Success success => Results.Created($"/orders/{success.Value.Id}", success.Value),
    Result<OrderDto>.Failure failure => Results.BadRequest(new { error = failure.Error }),
    _ => throw new UnreachableException()
};
```

### Specification Pattern with EF Core
```csharp
public abstract class Specification<T> where T : Entity
{
    public Expression<Func<T, bool>>? Criteria { get; protected set; }
    public List<Expression<Func<T, object>>> Includes { get; } = [];
    public int? Take { get; protected set; }
    public int? Skip { get; protected set; }

    public Expression<Func<T, object>>? OrderBy { get; protected set; }
    public Expression<Func<T, object>>? OrderByDescending { get; protected set; }
}

// EF Core extension
public static IQueryable<T> ApplySpecification<T>(
    this IQueryable<T> query,
    Specification<T> spec) where T : Entity
{
    var queryable = query;

    if (spec.Criteria != null)
        queryable = queryable.Where(spec.Criteria);

    queryable = spec.Includes.Aggregate(queryable, (current, include) => current.Include(include));

    if (spec.OrderBy != null)
        queryable = queryable.OrderBy(spec.OrderBy);

    if (spec.OrderByDescending != null)
        queryable = queryable.OrderByDescending(spec.OrderByDescending);

    if (spec.Skip.HasValue)
        queryable = queryable.Skip(spec.Skip.Value);

    if (spec.Take.HasValue)
        queryable = queryable.Take(spec.Take.Value);

    return queryable;
}
```

---

## Code Review Process

### Review Workflow
- [ ] **Automated checks first** - Static analysis, tests, and lint checks pass before manual review
- [ ] **Scope validation** - Changes align with PR description; no scope creep
- [ ] **Architecture review** - Adherence to Clean Architecture and design patterns
- [ ] **Security scan** - SAST tools reviewed; no secrets committed; sensitive operations validated
- [ ] **Performance baseline** - Benchmarks run; regression tests confirm no degradation
- [ ] **Test quality** - Coverage maintained; tests meaningful and focused
- [ ] **Documentation** - Code comments explain "why" not "what"; API docs updated
- [ ] **Backward compatibility** - No breaking changes without migration plan

### Manual Review Priority (OWASP-based)
1. 🔴 **Critical** - Must not proceed without approval (security, data loss risk)
2. 🟡 **High** - Should not proceed without resolution (performance, reliability)
3. 🟢 **Medium** - Nice to have (code quality, maintainability)

### Common Review Comments Template
```markdown
## Issue: [Category]
**Severity**: 🔴 Critical | 🟡 High | 🟢 Medium

**Finding**: [Specific problem with context]

**Why it matters**: [Impact explanation]

**Suggestion**:
\`\`\`csharp
// Recommended change
\`\`\`

**Reference**: [Link to docs/OWASP/pattern guide]
```

---

## Tooling & Automation

### Recommended Static Analysis Tools
| Tool | Purpose | Configuration |
|------|---------|---|
| **SonarQube** | Code quality, security, coverage | `.sonarproject.properties` |
| **SonarQube Security Rules** | OWASP Top 10 detection | Enable in quality gate |
| **Roslyn Analyzers** | Compile-time rules (async/null safety) | `.editorconfig` |
| **StyleCop.Analyzers** | Consistency and style | `stylecop.json` |
| **AsyncFixer** | Async/await antipatterns | NuGet package |
| **NDepend** | Architecture visualization | License required |
| **Snyk/Dependabot** | Dependency vulnerabilities | GitHub Actions integration |

### CI/CD Checklist
- [ ] **Unit tests** - Run on every commit; fail gate if coverage drops
- [ ] **Integration tests** - Run on PR; database seeded consistently
- [ ] **Static analysis** - SonarQube quality gate enforced
- [ ] **Security scanning** - SAST enabled; secrets scanning active
- [ ] **Dependency check** - Snyk/Dependabot alerts reviewed
- [ ] **Performance tests** - Baseline benchmarks compared; regression detected
- [ ] **Build validation** - Solution builds successfully; no warnings treated as errors
- [ ] **Merge requirements** - Minimum reviewers, all checks passing, branch up-to-date

### Local Development Setup
```bash
# Install code analyzers
dotnet add package SonarAnalyzer.CSharp --version latest
dotnet add package AsyncFixer --version latest
dotnet add package StyleCop.Analyzers --version latest

# Run analysis locally
dotnet build /p:EnforceCodeStyleInBuild=true /p:TreatWarningsAsErrors=true

# Format code
dotnet format --include-generated --verify-no-changes

# Run tests with coverage
dotnet test /p:CollectCoverage=true /p:CoverageFormat=cobertura
```

---

## Compliance & Governance

### Regulatory Considerations
- [ ] **GDPR** - Data processing agreements; right to deletion implemented; data retention policies documented
- [ ] **PCI-DSS** (if handling payments) - Encryption requirements; access logs; incident response plan
- [ ] **SOC 2** - Audit logging; change management; access controls documented
- [ ] **Industry standards** - HIPAA, PCI, ISO 27001 requirements met if applicable

### Audit Trail Requirements
- [ ] **Change logs** - All data modifications logged with user, timestamp, old/new values
- [ ] **Access logs** - Authentication/authorization events logged
- [ ] **API audit logs** - Request/response logging for sensitive operations
- [ ] **Retention policy** - Documented log retention period (typically 7 years for compliance)

### Change Management
- [ ] **Migration scripts** - Tested backward and forward; rollback procedure documented
- [ ] **Feature flags** - Critical features behind toggles for safe rollout
- [ ] **Deployment checklist** - Manual steps documented; automated where possible
- [ ] **Rollback plan** - Time to rollback defined; tested before production

### Documentation Requirements (Architecture Decision Records)
```markdown
# ADR-001: Use Clean Architecture Pattern

## Status
Accepted

## Context
Large monolithic API with mixed concerns required reorganization.

## Decision
Adopted Clean Architecture (Domain, Application, Infrastructure, API layers).

## Consequences
- **Positive**: Testability improved, separation of concerns clear
- **Negative**: Additional project complexity, mapping overhead
- **Neutral**: Requires developer training

## Alternatives Considered
1. Vertical slicing: Similar benefits but harder to scale shared logic
2. Layered architecture: Simpler but encourages tight coupling

## References
- [Clean Architecture by Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
```

---

## Additional Resources

### References
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Microsoft .NET Best Practices](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/)
- [Entity Framework Core Best Practices](https://learn.microsoft.com/en-us/ef/core/performance/)
- [Clean Code by Robert C. Martin](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [Domain-Driven Design by Eric Evans](https://www.domainlanguage.com/ddd/)

### Definition of Done
Code review is complete when:
1. ✅ All automated checks passing (SonarQube, tests, linters)
2. ✅ Security review passed (SAST, secrets scanning)
3. ✅ Performance baseline maintained or improved
4. ✅ All critical and high-level findings resolved
5. ✅ Minimum 1 approval from senior reviewer
6. ✅ Documentation/ADRs updated for significant changes
7. ✅ Ready for staging/production deployment