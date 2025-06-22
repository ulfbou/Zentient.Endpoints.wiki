# 🧭 Zentient.Endpoints Wiki

> **Unifying Results Across Transport Layers**

---

## 🏁 Overview

**Zentient.Endpoints** is a transport-agnostic boundary abstraction layer built on top of [Zentient.Results](https://github.com/ulfbou/Zentient.Results). It standardizes how operation outcomes are propagated and mapped at the edge of your application—across HTTP, gRPC, messaging, and other protocols.

The goal is to **decouple business results from transport semantics** without sacrificing observability, extensibility, or protocol fidelity.

---

## 📦 Repository Packages

| Package                       | Description                                                                                                                                                                  |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`Zentient.Endpoints`**      | Core abstractions and endpoint outcome types (e.g., `IEndpointOutcome`, `TransportMetadata`, `Unit`).                                                                        |
| **`Zentient.Endpoints.Http`** | ASP.NET Core integration layer with automatic result-to-`IActionResult` mapping, metadata application, and HTTP observability. *(Pluggable via minimal APIs or controllers)* |

---

## 🧱 Core Concepts

* **Endpoint Outcomes (`IEndpointOutcome`)**
  Wraps `IResult` or `IResult<T>` along with metadata for protocol adapters.

* **Transport Metadata**
  Enriches endpoint results with protocol hints (HTTP status codes, gRPC codes, error tags, etc.).

* **Protocol Adapters**
  Layer-specific adapters (e.g., HTTP) convert `IEndpointOutcome` into framework-native responses.

* **Fluent Composition**
  Endpoint outcomes are designed to be piped and chained, enabling filters and middleware to inspect and override transport behaviors as needed.

---

## 📚 Documentation Index

### 🔧 Core Library – `Zentient.Endpoints`

| 📄 Page                                                                     | 📌 Summary                                                                      |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [✅ IEndpointOutcome](./API-Reference--IEndpointOutcome)                     | Base interface for polymorphic endpoint results.                                |
| [✅ IEndpointOutcome\<T>](./API-Reference--IEndpointOutcome-T)               | Generic version for successful value-carrying results.                          |
| [✅ EndpointOutcome / EndpointOutcome\<T>](./API-Reference--EndpointOutcome) | Concrete sealed implementations used internally or exposed via factory methods. |
| [✅ TransportMetadata](./API-Reference--TransportMetadata)                   | Metadata container for HTTP/gRPC hints, error codes, and adapter tags.          |
| [✅ Unit](./API-Reference--Unit)                                             | A value type representing a void/empty result. Useful in generic contexts.      |
| [✅ UnitJsonConverter](./API-Reference--UnitJsonConverter)                   | A JSON converter for serializing `Unit` in APIs or messages.                    |

---

### 🌐 HTTP Integration – `Zentient.Endpoints.Http`

| 📄 Page                                                           | 📌 Summary                                                                                  |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| [🔌 Minimal API Integration](./Http--Minimal-API-Integration)     | Register `IEndpointOutcome` handling for ASP.NET Core Minimal APIs.                         |
| [🔌 Controller Integration](./Http--Controller-Integration)       | Use `IEndpointOutcome` in MVC controllers with `ProducesResponseType` support.              |
| [⚙️ IHttpEndpointMapper](./Http--IHttpEndpointMapper)             | Interface for converting endpoint outcomes into `IActionResult`.                            |
| [⚙️ DefaultHttpEndpointMapper](./Http--DefaultHttpEndpointMapper) | Default implementation with status mapping logic, error transformation, and fallback rules. |

---

## 📈 Roadmap

Zentient.Endpoints is versioned independently from Zentient.Results and follows its own semantic-release pipeline.

| Version  | Milestone                                                   |
| -------- | ----------------------------------------------------------- |
| `0.1.0`  | Initial core API surface with HTTP integration.             |
| `0.2.0`  | gRPC transport adapter and result mappers.                  |
| `0.3.0`  | Kafka/Azure Service Bus messaging outcome support.          |
| `0.4.0+` | Advanced observability integration and correlation tracing. |

---

## 🤝 Contributing

We welcome PRs, adapters for new protocols, feedback on metadata extensibility, and suggestions to improve DX (developer experience). Please see the [Contributing Guide](https://github.com/ulfbou/Zentient.Endpoints/blob/main/CONTRIBUTING.md).

---

## 🛠 Related Projects

| Project                                                        | Description                                                                                              |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [Zentient.Results](https://github.com/ulfbou/Zentient.Results) | Functional-style result abstraction used as the foundation for Zentient.Endpoints.                       |
| Zentient.Results.AspNetCore                                    | Companion package for exposing results as `IActionResult`. (Being folded into `Zentient.Endpoints.Http`) |
