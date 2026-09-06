# Awesome Software Architecture [![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists)

[![DOI](https://zenodo.org/badge/1194986697.svg)](https://doi.org/10.5281/zenodo.19681631) <br />
[![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) 
[![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) 
[![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) 
[![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) 
[![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ) <br />
[![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) 
[![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists)

📌 This repository is archived with Zenodo and can be cited using the DOI above.

> A curated list of architectural patterns, frameworks, tools, and resources for designing scalable, maintainable, resilient, and understandable software systems.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Contents

- [Architectural Patterns](#architectural-patterns)
- [System Design & Modeling](#system-design--modeling)
- [Monoliths, Modular Systems & Microservices](#monoliths-modular-systems--microservices)
- [Event-Driven & Distributed Systems](#event-driven--distributed-systems)
- [Domain-Driven Design](#domain-driven-design)
- [API & Integration Architecture](#api--integration-architecture)
- [Cloud & Infrastructure Architecture](#cloud--infrastructure-architecture)
- [Observability, Reliability & Resilience](#observability-reliability--resilience)
- [Security Architecture](#security-architecture)
- [Architecture Decision Records & Documentation](#architecture-decision-records--documentation)
- [Reference Implementations](#reference-implementations)
- [Learning & Resources](#learning--resources)

## Architectural Patterns

Foundational patterns and approaches for structuring software systems.

- Layered architecture — Separation of presentation, business, and data access concerns.
- Hexagonal architecture — Ports and adapters pattern for isolating core business logic from external systems.
- Clean Architecture — Layered approach emphasizing independence of frameworks, UI, and databases.
- Onion Architecture — Domain-centered architecture with dependencies flowing inward.
- Client-server architecture — Separation of clients and centralized service backends.
- Service-oriented architecture (SOA) — Systems organized around interoperable services.
- Microservices architecture — Independently deployable services organized around business capabilities.
- Event-driven architecture — Systems reacting to and communicating through events.
- CQRS — Separation of command and query responsibilities for scalability and clarity.
- Serverless architecture — Event-driven systems built around managed functions and services.

## System Design & Modeling

Tools and methods for planning, visualizing, and communicating software architecture.

- [C4 Model](https://c4model.com/) — Lightweight approach for visualizing software architecture at multiple levels of abstraction.
- [Structurizr](https://structurizr.com/) — Tooling for creating C4 architecture diagrams as code.
- [PlantUML](https://plantuml.com/) — Text-based diagramming tool for architecture and design models.
- [Mermaid](https://mermaid.js.org/) — Markdown-friendly diagramming and flowchart tool.
- [Draw.io](https://www.drawio.com/) — Diagramming tool for architecture and system design.
- [Excalidraw](https://excalidraw.com/) — Collaborative sketch-style diagramming tool.
- [Archi](https://www.archimatetool.com/) — Open-source ArchiMate modeling tool for enterprise architecture.

## Monoliths, Modular Systems & Microservices

Approaches for organizing applications as cohesive or distributed systems.

- Modular monolith — Monolithic deployment with strong internal module boundaries.
- [Backstage](https://backstage.io/) — Developer portal for managing service ecosystems and software catalogs.
- [Spring Modulith](https://spring.io/projects/spring-modulith) — Framework for building well-structured modular monoliths in Spring.
- [Istio](https://istio.io/) — Service mesh for managing microservice communication, security, and observability.
- [Linkerd](https://linkerd.io/) — Lightweight service mesh for Kubernetes.
- [Consul](https://www.consul.io/) — Service discovery and service networking platform.
- Bounded contexts — Domain-driven technique for defining clear service or module boundaries.

## Event-Driven & Distributed Systems

Patterns and platforms for building asynchronous and distributed architectures.

- [Apache Kafka](https://kafka.apache.org/) — Distributed event streaming platform for high-throughput messaging and pipelines.
- [RabbitMQ](https://www.rabbitmq.com/) — Message broker for asynchronous communication between services.
- [NATS](https://nats.io/) — Lightweight messaging system for cloud-native and distributed systems.
- [Apache Pulsar](https://pulsar.apache.org/) — Distributed messaging and streaming platform.
- [Temporal](https://temporal.io/) — Durable execution platform for orchestrating distributed workflows.
- [EventStoreDB](https://www.eventstore.com/) — Database optimized for event sourcing and event-driven systems.
- Event sourcing — Pattern for persisting state changes as an immutable sequence of events.
- Saga pattern — Managing distributed transactions through coordinated local actions.

## Domain-Driven Design

Resources and tools for modeling software around business domains and concepts.

- [DDD Community](https://dddcommunity.org/) — Articles, resources, and discussions on domain-driven design.
- [Context Mapper](https://contextmapper.org/) — Modeling tool for bounded contexts and strategic DDD design.
- [EventStorming](https://www.eventstorming.com/) — Collaborative modeling method for exploring domains and processes.
- Ubiquitous language — Shared vocabulary connecting domain experts and software teams.
- Aggregates — Consistency boundaries for domain models.
- Domain services — Application services encapsulating domain-specific operations.

## API & Integration Architecture

Tools and practices for designing APIs and integrating systems.

- [OpenAPI Specification](https://www.openapis.org/) — Standard for describing REST APIs.
- [Swagger](https://swagger.io/) — Tooling ecosystem for API documentation and design.
- [AsyncAPI](https://www.asyncapi.com/) — Specification for event-driven and asynchronous APIs.
- [GraphQL](https://graphql.org/) — Query language and runtime for flexible APIs.
- [gRPC](https://grpc.io/) — High-performance RPC framework for distributed systems.
- [Apache Camel](https://camel.apache.org/) — Integration framework for connecting systems and services.
- [MuleSoft](https://www.mulesoft.com/) — Integration platform for APIs and enterprise systems.

## Cloud & Infrastructure Architecture

Platforms and tools shaping modern deployment and infrastructure design.

- [Kubernetes](https://kubernetes.io/) — Container orchestration platform for managing distributed applications.
- [Docker](https://www.docker.com/) — Container platform for packaging and running software consistently.
- [Terraform](https://www.terraform.io/) — Infrastructure as code tool for provisioning cloud resources.
- [Pulumi](https://www.pulumi.com/) — Infrastructure as code platform using general-purpose languages.
- [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) — Framework for evaluating and improving cloud architectures.
- [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/) — Guidance, patterns, and reference architectures for Azure.
- [Google Cloud Architecture Center](https://cloud.google.com/architecture) — Reference architectures and best practices for GCP.

## Observability, Reliability & Resilience

Tools and patterns for understanding system behavior and improving robustness.

- [OpenTelemetry](https://opentelemetry.io/) — Standard for collecting traces, metrics, and logs.
- [Prometheus](https://prometheus.io/) — Monitoring and alerting toolkit for metrics-based observability.
- [Grafana](https://grafana.com/) — Visualization platform for metrics, logs, and traces.
- [Jaeger](https://www.jaegertracing.io/) — Distributed tracing system.
- [Resilience4j](https://resilience4j.readme.io/) — Fault tolerance library implementing resilience patterns.
- Circuit breaker pattern — Preventing repeated calls to failing dependencies.
- Bulkhead pattern — Isolating failures to protect overall system stability.
- Retry and backoff strategies — Handling transient failures safely in distributed systems.

## Security Architecture

Principles and tools for designing secure software systems.

- Zero trust architecture — Security model based on continuous verification and least privilege.
- Defense in depth — Layering controls to reduce the impact of failures or breaches.
- [OWASP](https://owasp.org/) — Resources, projects, and standards for secure software design.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — Framework for managing cybersecurity risk.
- Threat modeling — Structured analysis of potential threats and mitigations.
- [Keycloak](https://www.keycloak.org/) — Open-source identity and access management platform.
- [OPA](https://www.openpolicyagent.org/) — Policy engine for authorization and decision-making.

## Architecture Decision Records & Documentation

Practices and tools for documenting technical decisions and architecture.

- [adr/madr](https://adr.github.io/madr/) — Markdown template for Architecture Decision Records.
- [Log4brains](https://github.com/thomvaill/log4brains) — Tool for managing and publishing ADRs.
- [MkDocs](https://www.mkdocs.org/) — Static site generator well suited for engineering documentation.
- [Docusaurus](https://docusaurus.io/) — Documentation platform for developer portals and architecture docs.
- [Docs as Code](https://www.writethedocs.org/guide/docs-as-code/) — Documentation practice integrating docs into engineering workflows.
- Decision logs — Ongoing record of architectural choices, context, and tradeoffs.

## Reference Implementations

Projects and examples demonstrating architecture patterns in practice.

- [eShopOnContainers](https://github.com/dotnet-architecture/eShopOnContainers) — Reference microservices application for .NET and container-based architecture.
- [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo) — Cloud-native microservices demo application.
- [Spring Petclinic](https://github.com/spring-projects/spring-petclinic) — Classic reference application for layered Spring architecture.
- [Eventuate Examples](https://github.com/eventuate-examples) — Examples for event sourcing, sagas, and microservices.
- [Netflix Technology Blog](https://netflixtechblog.com/) — Real-world engineering and architecture case studies.

## Learning & Resources

Books, articles, communities, and references for software architecture.

- [Martin Fowler](https://martinfowler.com/) — Essays and reference material on software architecture and design.
- [InfoQ Architecture & Design](https://www.infoq.com/architecture-design/) — News, articles, and case studies on architecture topics.
- [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar) — Trends, tools, and techniques in software architecture and engineering.
- [Software Architecture for Developers](https://softwarearchitecturefordevelopers.com/) — Resources focused on practical architecture skills.
- [Fundamentals of Software Architecture](https://www.oreilly.com/library/view/fundamentals-of-software/9781492043447/) — Book covering architecture principles, characteristics, and tradeoffs.
- [Clean Architecture by Robert C. Martin](https://www.oreilly.com/library/view/clean-architecture-a/9780134494272/) — Foundational book on architectural boundaries and maintainability.
- [Building Evolutionary Architectures](https://www.oreilly.com/library/view/building-evolutionary-architectures/9781491986356/) — Book on fitness functions and adaptable architecture.
- [DDD Europe](https://dddeurope.com/) — Conference and community focused on domain-driven design and architecture.

## Related Awesome Lists

- [Awesome Mobile App Architecture](https://github.com/brandonhimpfen/awesome-mobile-app-architecture) — Patterns and tools for mobile application architecture.
- [Awesome DevOps](https://github.com/brandonhimpfen/awesome-devops) — Tools and practices for operating software systems.
- [Awesome Cloud](https://github.com/brandonhimpfen/awesome-cloud) — Cloud platforms, services, and resources.
- [Awesome APIs](https://github.com/brandonhimpfen/awesome-apis) — API tooling, standards, and resources.
- [Awesome Testing](https://github.com/brandonhimpfen/awesome-testing) — Testing tools and practices for software quality.
  
## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by-sa.svg)](http://creativecommons.org/licenses/by-sa/4.0/)

Automated checks: link checking (PR + weekly), duplicate URL detection, and a lightweight Awesome List lint.
