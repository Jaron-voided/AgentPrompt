---
mode: documentation
language: csharp
description: "C# coding standards and best practices focused on readability, maintainability, and consistent engineering style."
---

# C# Coding Standards & Best Practices

This document defines coding conventions for all C# development. The primary goal is **clean, readable, and maintainable code**.

---

## 1. Core Principles

- Prioritize **readability over cleverness**
- Write code for humans first, compilers second
- Keep logic simple and explicit
- Avoid unnecessary abstraction
- Prefer clarity over brevity when they conflict

---

## 2. Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Classes | PascalCase | `OrderService` |
| Methods | PascalCase | `CalculateTotal()` |
| Properties | PascalCase | `UserName` |
| Private fields | _camelCase | `_logger` |
| Local variables | camelCase | `orderTotal` |
| Parameters | camelCase | `customerId` |

- Use descriptive names — avoid abbreviations (`usr` → `user`)
- Boolean names should read naturally: `isActive`, `hasAccess`, `canExecute`

---

## 3. Code Structure

- One class per file
- Organize members in this order: fields → constructor → public methods → private methods
- Keep related logic grouped together
- Avoid "god classes" — single responsibility per class

---

## 4. Method Design

- Methods should do **one thing only**
- Keep methods short (ideally under 30–40 lines)
- Use early returns instead of deep nesting:

```csharp
public bool IsValid(User user)
{
    if (user == null) return false;
    if (!user.IsActive) return false;

    return true;
}
```

---

## 5. Constants & Magic Values

Never hardcode magic numbers or strings — use constants or enums:

```csharp
private const int MaxRetryAttempts = 3;

public enum OrderStatus { Pending, Processing, Completed, Cancelled }
```

---

## 6. Null Safety

Validate inputs early in public methods; use null-conditional operators for optional access:

```csharp
public void Process(Order order)
{
    if (order == null) throw new ArgumentNullException(nameof(order));

    var label = order?.ShippingLabel;
}
```

---

## 7. Async & Performance

- Use `async`/`await` for all I/O operations
- Never block async code with `.Result` or `.Wait()`
- Accept `CancellationToken` on long-running operations
- Avoid `async void` except for event handlers

```csharp
public async Task SaveAsync(User user, CancellationToken cancellationToken)
{
    await _repository.SaveAsync(user, cancellationToken);
}
```

---

## 8. Dependency Injection

- Inject all dependencies via constructor
- Depend on interfaces, not concrete types
- Never use `new` inside business logic for services

```csharp
public class OrderService
{
    private readonly IOrderRepository _repository;
    private readonly ILogger<OrderService> _logger;

    public OrderService(IOrderRepository repository, ILogger<OrderService> logger)
    {
        _repository = repository;
        _logger = logger;
    }
}
```

---

## 9. Error Handling

- Catch specific exceptions only — never catch bare `Exception` unless re-throwing
- Never swallow exceptions silently
- Always log with meaningful context before handling:

```csharp
try
{
    await ProcessOrderAsync(order);
}
catch (InvalidOperationException ex)
{
    _logger.LogError(ex, "Failed to process order {OrderId}", order.Id);
    throw;
}
```

---

## 10. Logging

- Use structured logging via `ILogger<T>` — never `Console.WriteLine` in production
- Include relevant IDs and operation names as structured properties:

```csharp
_logger.LogInformation("Processing order {OrderId} for customer {CustomerId}", order.Id, order.CustomerId);
```

---

## 11. LINQ

Use LINQ to express intent clearly; break long chains across lines:

```csharp
var activeUsers = users
    .Where(u => u.IsActive)
    .OrderBy(u => u.LastName)
    .ToList();
```

Avoid LINQ when a simple loop is clearer. Never use LINQ inside tight loops for performance-critical paths.

---

## 12. `var` Usage

Use `var` when the type is obvious from the right-hand side; use explicit types when the type adds clarity:

```csharp
var orders = GetOrders();                         // type is clear from method name
List<decimal> totals = new List<decimal>();       // explicit adds clarity here
```

---

## 13. Testing Standards

- Follow Arrange / Act / Assert pattern
- Name tests: `MethodName_Scenario_ExpectedBehavior`
- Test edge cases and failure paths, not just the happy path

```csharp
[Fact]
public void CalculateTotal_ReturnsZero_WhenNoItems()
{
    // Arrange
    var items = new List<decimal>();

    // Act
    var result = _calculator.CalculateTotal(items);

    // Assert
    Assert.Equal(0, result);
}
```

---

## 14. Security Rules

- Never hardcode secrets, API keys, or connection strings — use environment variables or secret managers
- Validate and sanitize all external input before use
- Do not expose internal exception details or stack traces to API consumers
- Treat all data from external sources (HTTP, DB, files) as untrusted

---

## 15. Maintainability

- Prefer simple solutions over complex ones
- Apply DRY — eliminate duplication, but only when the abstraction is genuinely shared
- Refactor when code becomes unclear — don't leave `// TODO: fix this` comments as permanent residents
- Write code that is easy to extend and straightforward to debug
