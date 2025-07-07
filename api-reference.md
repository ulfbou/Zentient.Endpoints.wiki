# 📘 IEndpointOutcome

> 🧾 Summary: Represents the non-generic outcome of an endpoint operation, providing success/failure status, error information, and transport-agnostic metadata.

---

### 🧩 Definition

- **Type**: `interface`
- **Namespace**: `Zentient.Endpoints`
- **Assembly**: `Zentient.Endpoints.dll`

#### 🧬 Implemented By
- [EndpointOutcome](https://github.com/ulfbou/Zentient.Endpoints/wiki/api-reference/EndpointOutcome)
- [EndpointOutcome&lt;TValue&gt;](https://github.com/ulfbou/Zentient.Endpoints/wiki/api-reference/EndpointOutcome-T)
- Result builders via `.Build()` from:
  - [EndpointOutcomeBuilder](https://github.com/ulfbou/Zentient.Endpoints/wiki/api-reference/EndpointOutcomeBuilder)
  - [EndpointOutcomeBuilder&lt;T&gt;](https://github.com/ulfbou/Zentient.Endpoints/wiki/api-reference/EndpointOutcomeBuilder-T)

#### 🧭 Extended By
- [IEndpointOutcome&lt;TValue&gt;](https://github.com/ulfbou/Zentient.Endpoints/wiki/api-reference/IEndpointOutcome-T)

#### 🚫 Not Intended For
- Direct implementation by consumers

---

### 🔍 Purpose

The `IEndpointOutcome` interface defines a transport-agnostic result contract used by Zentient.Endpoints to represent the outcome of an operation without requiring a specific return value.

It is designed for:
- ✅ **Decoupling** domain logic from HTTP, gRPC, or message transport details.
- ✅ **Inspectability** by filters, mappers, and middleware layers.
- ✅ **Structured error propagation** using [ErrorInfo](https://github.com/ulfbou/Zentient.Results/wiki/ErrorInfo).

This interface is the common base for all endpoint outcomes—generic or not—and is central to all Zentient transport adapters.

---

### 🔑 Key Members

| Member         | Type                           | Description                                                                 |
|----------------|--------------------------------|-----------------------------------------------------------------------------|
| `IsSuccess`    | `bool`                         | Indicates whether the operation was successful.                            |
| `IsFailure`    | `bool`                         | Indicates whether the operation failed.                                    |
| `Errors`       | `IReadOnlyList<ErrorInfo>`     | Domain-level error(s) associated with the operation.                       |
| `Messages`     | `IReadOnlyList<string>`        | Optional informational or warning messages.                                |
| `ErrorMessage` | `string?`                      | The first error message, or `null` if no errors occurred.                  |
| `Status`       | `IResultStatus`                | The semantic result status (e.g. Ok, BadRequest), independent of transport.|
| `Metadata`     | `TransportMetadata`            | Transport hints (e.g. status codes, headers, trailers, etc).               |

---

### 🚀 Usage Example

```csharp
public class MyService
{
    public IEndpointOutcome ValidateUser(string username)
    {
        if (string.IsNullOrWhiteSpace(username))
        {
            return EndpointOutcome.IsFailure()
                .WithErrors(ErrorInfo.Validation("EmptyUsername", "Username is required."))
                .WithStatus(ResultStatuses.BadRequest)
                .Build();
        }

        return EndpointOutcome.IsSuccess()
            .WithMessages("User validated.")
            .Build();
    }
}

public class Logger
{
    public void Log(IEndpointOutcome outcome)
    {
        if (outcome.IsSuccess)
        {
            Console.WriteLine("✅ Success:");
            foreach (var msg in outcome.Messages)
                Console.WriteLine($" - {msg}");
        }
        else
        {
            Console.WriteLine("❌ Failure:");
            Console.WriteLine($" - {outcome.ErrorMessage}");
            foreach (var error in outcome.Errors)
                Console.WriteLine($"   • Code: {error.Code}, Message: {error.Message}");
        }
    }
}


---

🧠 Notes

Not Instantiable: As an interface, IEndpointOutcome is used via concrete builders or return types.

Transport-Agnostic: Enables mapping to HTTP, gRPC, or other transports without binding your domain code.

Rich Metadata: All transport-specific details are passed via the Metadata property, preserving separation of concerns.



---

📚 See Also

[IEndpointOutcome<TValue>](https://github.com/ulfbou/Zentient.Endpoints/wiki/api-reference/IEndpointOutcome-T)

[EndpointOutcome](https://github.com/ulfbou/Zentient.Endpoints/wiki/api-reference/EndpointOutcome)

[TransportMetadata](https://github.com/ulfbou/Zentient.Endpoints/wiki/api-reference/TransportMetadata)

[ErrorInfo](https://github.com/ulfbou/Zentient.Results/wiki/ErrorInfo)

[IResultStatus](https://github.com/ulfbou/Zentient.Results/wiki/IResultStatus)