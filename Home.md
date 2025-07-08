# 📘 Welcome to Zentient.Endpoints

> 🎯 This landing page introduces Zentient.Endpoints, its core value, and provides a navigable roadmap to all documentation, including quick starts, conceptual guides, and API references.

-----

## 🔍 Overview

**Zentient.Endpoints** is the crucial bridging library that seamlessly integrates the robust, functional `Zentient.Results` pattern with various communication protocols and application layers in your .NET applications. It's meticulously designed to simplify how you handle operation outcomes, ensuring consistency, clarity, and maintainability across your system, whether you're building HTTP APIs, gRPC services, or message-driven architectures.

This library acts as the "last mile" for your business logic results, transforming them into transport-specific responses (e.g., HTTP status codes, headers, gRPC statuses, problem details) without polluting your core domain logic with transport concerns.

-----

## ⚙️ How It Works

At its core, Zentient.Endpoints provides:

  * **Unified Outcome Representation:** It introduces `IEndpointOutcome` and `IEndpointOutcome<TValue>` types that wrap your `Zentient.Results.IResult` instances, adding `TransportMetadata`—a flexible container for transport-specific details. This ensures a consistent object flows through your application's endpoint layer.
  * **Transport-Agnostic Metadata:** `TransportMetadata` allows you to attach any necessary information (like HTTP status codes, custom headers, or gRPC trailers) to your outcome, abstracting away the specifics of the underlying protocol from your business logic.
  * **Seamless Mapping:** It offers powerful extension methods (like `ToHttpResultAsync()`) that translate these `IEndpointOutcome` instances into framework-specific responses (e.g., ASP.NET Core `IResult` or `IActionResult`), handling success, failure, and error serialization automatically.

This design empowers developers to:

  * **Decouple Business Logic from Transport:** Your core application logic can simply return `IResult` (or `IResult<T>`), focusing solely on domain concerns.
  * **Enforce Consistency:** Every endpoint operation returns a predictable outcome type, making it easier to reason about, test, and maintain.
  * **Automate Response Generation:** Reduce boilerplate code by letting `Zentient.Endpoints` handle the complexities of HTTP status codes, error serialization (e.g., ProblemDetails), and header manipulation based on your `IEndpointOutcome`.

-----

## 🚀 Usage Example

While detailed usage is found in the [Quick Start: ASP.NET Core Integration](./get-started/quickstart-aspnetcore.md), here's a conceptual glimpse of how `Zentient.Endpoints` streamlines an operation:

**Before Zentient.Endpoints (Typical approach with exceptions):**

```csharp
public async Task<IResult> CreateUser(CreateUserRequest request)
{
    try
    {
        var user = await _userService.CreateUserAsync(request.Username, request.Email);
        return Results.CreatedAtRoute("GetUserById", new { id = user.Id }, user);
    }
    catch (ValidationException ex)
    {
        return Results.ValidationProblem(ex.Errors.ToDictionary(...));
    }
    catch (UnauthorizedAccessException)
    {
        return Results.Unauthorized();
    }
    catch (Exception ex)
    {
        // Log ex
        return Results.Problem("An unexpected error occurred.", statusCode: 500);
    }
}
```

**After Zentient.Endpoints (Structured, explicit outcomes):**

```csharp
public async Task<IResult> CreateUser(CreateUserRequest request)
{
    // Business logic returns Zentient.Results.IResult<User>
    var createUserResult = await _userService.CreateUserAsync(request.Username, request.Email);

    // EndpointOutcome<User> wraps the result and provides transport-level context.
    var endpointOutcome = EndpointOutcome<User>.From(createUserResult)
        .WithCreatedAtRoute("GetUserById", new { id = createUserResult.Value?.Id }); // Add HTTP-specific metadata

    // Maps the EndpointOutcome to an ASP.NET Core IResult
    return await endpointOutcome.ToHttpResultAsync();
}
```

The "After" example shows a cleaner, more readable endpoint that focuses on orchestrating the business operation and then declaratively specifying how the `EndpointOutcome` should translate to an HTTP response, leveraging built-in conventions for errors and status codes.

-----

## 🗂️ Documentation Structure

Use this roadmap to explore and organize Zentient.Endpoints documentation:

```plaintext
docs/
├── index.md
├── get-started/
│   ├── quickstart-aspnetcore.md
│   ├── installation.md
│   └── configuration-setup.md
├── core-concepts/
│   ├── endpoint-outcome.md
│   ├── transport-metadata.md
│   ├── unit-type.md
│   └── error-handling-problemdetails.md
├── integration-guides/
│   ├── aspnetcore-integration.md
│   ├── grpc-integration.md
│   └── other-transports.md
├── api-reference/
│   ├── endpoints/
│   │   ├── endpoint-outcome.md
│   │   ├── endpoint-outcome-t.md
│   │   ├── iendpoint-outcome.md
│   │   ├── iendpoint-outcome-t.md
│   │   ├── transport-metadata.md
│   │   └── unit.md
│   ├── builders/
│   │   ├── endpoint-outcome-builder.md
│   │   ├── endpoint-outcome-builder-t.md
│   │   └── transport-metadata-builder.md
│   ├── serialization/
│   │   └── unit-json-converter.md
│   └── constants/
│       └── metadata-keys.md
├── advanced/
│   ├── custom-result-mappers.md
│   ├── global-endpoint-handling.md
│   └── performance-considerations.md
└── contributing/
    ├── contribution-guide.md
    ├── architecture-overview.md
    └── troubleshooting-faq.md
```

-----

## 📚 See Also

  * 🔗 [Zentient.Results GitHub Repository](https://github.com/ulfbou/Zentient.Results) - The foundational library for functional results.
  * 🔗 [ASP.NET Core Documentation](https://learn.microsoft.com/en-us/aspnet/core/) - Microsoft's official documentation for ASP.NET Core.
  * 🔗 [RFC 7807: Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc9457) - Standard for error reporting in HTTP APIs.
  * 🛠️ [Zentient.Endpoints GitHub Repository](https://github.com/ulfbou/Zentient.Endpoints) - The source code for this library.

-----
