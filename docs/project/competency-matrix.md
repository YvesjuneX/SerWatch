# Engineering Competency Matrix

## 1. Purpose

This document defines the technical competencies that SerWatch aims to develop and demonstrate throughout its software development lifecycle.

The competency matrix guides functional scope definition, technology selection, architectural decisions, implementation priorities and technical learning activities.

Each competency must eventually be supported by verifiable evidence, such as source code, automated tests, technical documentation, architectural decisions or reproducible demonstrations.

The inclusion of a competency in this document represents a learning objective, not a claim of existing proficiency or completed implementation.

## 2. Priority Classification

| Priority | Classification | Description |
|---|---|---|
| P1 | Essential | Fundamental competencies required for the initial Java backend portfolio. |
| P2 | Complementary | Competencies that provide additional technical depth and professional value. |
| P3 | Optional | Advanced competencies to be evaluated after completing the core application. |

## 3. Competency Assessment Levels

| Level | Classification | Description |
|---|---|---|
| L0 | Not acquired | No significant practical or theoretical knowledge. |
| L1 | Theoretical knowledge | Understands the fundamental concepts and terminology. |
| L2 | Practical application | Can apply the competency with documentation or assistance. |
| L3 | Independent understanding | Can explain, justify, implement and independently modify its application. |
| L4 | Advanced understanding | Can evaluate alternatives, troubleshoot complex problems and optimise implementations. |

The initial learning objective is to achieve L3 for essential competencies, L2–L3 for complementary competencies and L1–L2 for selected optional competencies.

## 4. Java Core

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| JAVA-01 | Object-oriented programming | P1 | Domain entities, interfaces, encapsulation and composition. |
| JAVA-02 | Collections Framework | P1 | Management, grouping and processing of services and incidents. |
| JAVA-03 | Generics | P1 | Type-safe reusable components and interfaces. |
| JAVA-04 | Exception handling | P1 | Business exceptions, failure handling and error propagation. |
| JAVA-05 | Streams and lambda expressions | P1 | Filtering, transformation and aggregation of application data. |
| JAVA-06 | Java concurrency | P1 | Concurrent service monitoring and thread-safe operations. |
| JAVA-07 | Date and Time API | P1 | Monitoring timestamps, incident history and scheduled operations. |
| JAVA-08 | HTTP networking | P1 | Communication with monitored HTTP and HTTPS services. |
| JAVA-09 | Asynchronous programming | P2 | Asynchronous notifications and background operations. |
| JAVA-10 | JVM and memory management | P2 | Application resource analysis and performance investigation. |
| JAVA-11 | File processing | P2 | CSV import and export or operational reporting. |

## 5. Spring Ecosystem and Backend Development

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| BACK-01 | Spring Boot | P1 | Application configuration, execution and framework integration. |
| BACK-02 | Dependency injection and IoC | P1 | Dependency management between application components. |
| BACK-03 | Spring MVC | P1 | HTTP request processing and REST controllers. |
| BACK-04 | REST API development | P1 | Resource management endpoints and HTTP semantics. |
| BACK-05 | DTOs and object mapping | P1 | Separation between API contracts and internal domain models. |
| BACK-06 | Bean Validation | P1 | Request validation and data integrity verification. |
| BACK-07 | Global exception handling | P1 | Consistent API error responses. |
| BACK-08 | Spring Scheduling | P1 | Periodic service availability checks. |
| BACK-09 | Application configuration and profiles | P1 | Environment-specific settings and external configuration. |
| BACK-10 | Spring Data JPA | P1 | Repository-based data access and persistence. |
| BACK-11 | Spring Security | P1 | Authentication, authorisation and endpoint protection. |
| BACK-12 | Domain events | P2 | Communication between monitoring and incident management modules. |
| BACK-13 | Spring Mail | P2 | Operational email notifications. |
| BACK-14 | Spring Boot Actuator | P2 | Application health checks and operational metrics. |

## 6. Database Engineering

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| DB-01 | Relational database modelling | P1 | Entity relationships and documented database design. |
| DB-02 | SQL | P1 | Data retrieval, joins, filtering and aggregation. |
| DB-03 | PostgreSQL | P1 | Persistent storage of application and operational data. |
| DB-04 | JPA and Hibernate | P1 | Entity mapping, relationships and persistence lifecycle. |
| DB-05 | Database normalisation | P1 | Consistent relational schemas and reduced unnecessary redundancy. |
| DB-06 | Transactions and ACID principles | P1 | Consistent incident creation and business operations. |
| DB-07 | Database constraints | P1 | Referential integrity, uniqueness and business invariants. |
| DB-08 | Database migrations | P1 | Version-controlled database schema evolution. |
| DB-09 | Indexing and query optimisation | P2 | Efficient retrieval of historical monitoring data. |
| DB-10 | JPQL | P2 | Domain-oriented persistence queries. |
| DB-11 | Locking and isolation levels | P2 | Prevention of conflicting concurrent operations. |
| DB-12 | Data retention | P2 | Management of historical operational records. |

## 7. Software Architecture and Design

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| ARCH-01 | SOLID principles | P1 | Maintainable classes and explicit responsibilities. |
| ARCH-02 | Clean code | P1 | Readable, consistent and understandable implementations. |
| ARCH-03 | Separation of concerns | P1 | Separation of domain, API and infrastructure responsibilities. |
| ARCH-04 | Modular architecture | P1 | Explicit business modules and dependency boundaries. |
| ARCH-05 | Domain modelling | P1 | Business entities, rules and relationships. |
| ARCH-06 | Design patterns | P1 | Justified application of patterns to actual engineering problems. |
| ARCH-07 | Coupling and cohesion | P1 | Independent responsibilities and controlled dependencies. |
| ARCH-08 | Architectural decision-making | P1 | Architecture Decision Records and evaluation of alternatives. |
| ARCH-09 | Refactoring | P1 | Controlled improvement of existing implementations. |
| ARCH-10 | Domain-Driven Design fundamentals | P2 | Domain terminology, business invariants and domain boundaries. |
| ARCH-11 | Hexagonal architecture principles | P2 | Evaluation of ports, adapters and infrastructure independence. |
| ARCH-12 | Event-driven architecture | P2 | Decoupled communication between relevant components. |

## 8. API Design and Integration

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| API-01 | HTTP methods and status codes | P1 | Consistent REST endpoint behaviour. |
| API-02 | OpenAPI and Swagger | P1 | Documented and verifiable API contracts. |
| API-03 | API validation | P1 | Validated request schemas and predictable error responses. |
| API-04 | Pagination, filtering and sorting | P1 | Efficient retrieval of services, incidents and historical records. |
| API-05 | JSON serialisation | P1 | Structured API requests and responses. |
| API-06 | API integration | P1 | Communication with external or simulated monitored services. |
| API-07 | API versioning | P2 | Controlled evolution of API contracts. |
| API-08 | Idempotency | P2 | Prevention of unintended duplicate operations. |
| API-09 | Webhooks | P3 | Integration with external notification systems. |
| API-10 | WebSockets | P3 | Real-time delivery of monitoring updates. |

## 9. Application Security

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| SEC-01 | Authentication | P1 | Secure user identity verification. |
| SEC-02 | Authorisation | P1 | Enforcement of operation-level access permissions. |
| SEC-03 | Role-Based Access Control | P1 | Administrator, technician and restricted user permissions. |
| SEC-04 | Password hashing | P1 | Secure storage of user credentials. |
| SEC-05 | Token-based authentication and JWT | P1 | Evaluation and secure implementation where appropriate. |
| SEC-06 | Secrets management | P1 | External configuration of sensitive credentials. |
| SEC-07 | OWASP security principles | P1 | Identification and mitigation of relevant application vulnerabilities. |
| SEC-08 | Server-Side Request Forgery prevention | P1 | Validation and restriction of monitoring destinations. |
| SEC-09 | Security testing | P1 | Verification of authentication and authorisation rules. |
| SEC-10 | Threat modelling | P2 | Documented analysis of security risks and mitigations. |
| SEC-11 | Audit logging | P2 | Traceability of sensitive operations. |
| SEC-12 | OAuth 2.0 and OpenID Connect | P3 | Evaluation of standardised identity integration. |

## 10. Testing and Software Quality

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| TEST-01 | Unit testing | P1 | Verification of isolated business logic. |
| TEST-02 | JUnit | P1 | Automated Java test implementation. |
| TEST-03 | Mockito | P1 | Isolation and simulation of dependencies. |
| TEST-04 | Integration testing | P1 | Verification of interactions between application components. |
| TEST-05 | Testcontainers | P1 | Reproducible integration testing against PostgreSQL. |
| TEST-06 | REST API testing | P1 | Verification of endpoints, validation and response contracts. |
| TEST-07 | Regression testing | P1 | Prevention of previously identified defects. |
| TEST-08 | Test case design | P1 | Verification of edge cases and failure scenarios. |
| TEST-09 | Test coverage analysis | P2 | Identification of insufficiently tested behaviour. |
| TEST-10 | Test-Driven Development | P2 | Test-first implementation of critical business rules. |
| TEST-11 | Concurrency testing | P2 | Verification of thread safety and duplicate prevention. |
| TEST-12 | Performance testing | P2 | Measurement of monitoring capacity and API performance. |
| TEST-13 | Static code analysis | P2 | Detection of maintainability and code quality issues. |

## 11. DevOps, Build Management and Infrastructure

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| DEV-01 | Maven | P1 | Dependency management, builds and application lifecycle. |
| DEV-02 | Git | P1 | Version control and traceable development history. |
| DEV-03 | GitHub | P1 | Repository management, issues and pull requests. |
| DEV-04 | Docker | P1 | Reproducible application containerisation. |
| DEV-05 | Docker Compose | P1 | Application and database environment configuration. |
| DEV-06 | GitHub Actions | P1 | Automated build and test verification. |
| DEV-07 | Continuous Integration | P1 | Continuous verification of implementation changes. |
| DEV-08 | Environment management | P1 | Separation of development, testing and deployment settings. |
| DEV-09 | Linux | P2 | Application execution, deployment and troubleshooting. |
| DEV-10 | Continuous Delivery | P2 | Automated preparation of deployable releases. |
| DEV-11 | Application observability | P2 | Structured logs, health checks and metrics. |
| DEV-12 | Cloud deployment | P2 | Deployment to an appropriate cloud environment. |
| DEV-13 | Dependency vulnerability scanning | P2 | Identification of vulnerable third-party dependencies. |
| DEV-14 | Infrastructure as Code | P3 | Automated infrastructure provisioning. |

## 12. Professional Software Engineering Practices

| ID | Competency | Priority | Proposed practical application and evidence |
|---|---|---|---|
| ENG-01 | Requirements engineering | P1 | Functional and non-functional requirements. |
| ENG-02 | Scope management | P1 | Defined MVP, exclusions and feature priorities. |
| ENG-03 | Specification-Driven Development | P1 | Approved feature specifications before implementation. |
| ENG-04 | Agile development | P1 | Incremental development and manageable releases. |
| ENG-05 | Task decomposition | P1 | Features divided into actionable GitHub issues. |
| ENG-06 | Git workflow | P1 | Feature branches, meaningful commits and pull requests. |
| ENG-07 | Code review | P1 | Documented review and verification of changes. |
| ENG-08 | Technical documentation | P1 | Version-controlled specifications and architecture documentation. |
| ENG-09 | Requirements traceability | P1 | Connections between requirements, implementation and tests. |
| ENG-10 | AI-assisted development | P1 | Controlled AI implementation, review and verification. |
| ENG-11 | Quality gates | P1 | Definition of Done and automated verification. |
| ENG-12 | Technical problem-solving | P1 | Investigation and resolution of implementation challenges. |
| ENG-13 | Technical debt management | P2 | Identification and prioritisation of future improvements. |
| ENG-14 | Release management | P2 | Version tags, changelogs and reproducible releases. |

## 13. Optional Advanced Technologies

The following technologies are candidates for future development stages. Their inclusion is not mandatory and must be justified by functional requirements, engineering constraints or meaningful learning objectives.

| ID | Technology or competency | Priority | Potential application |
|---|---|---|---|
| ADV-01 | Redis | P3 | Caching and temporary application data. |
| ADV-02 | RabbitMQ | P3 | Asynchronous messaging and background processing. |
| ADV-03 | Apache Kafka | P3 | Event streaming and distributed event processing. |
| ADV-04 | Microservices | P3 | Independent deployment of selected business domains. |
| ADV-05 | Kubernetes | P3 | Container orchestration. |
| ADV-06 | Prometheus and Grafana | P3 | Advanced metrics collection and visualisation. |
| ADV-07 | Angular and TypeScript | P3 | Development of a complementary frontend application. |
| ADV-08 | Resilience patterns | P3 | Circuit breakers, retries and fault tolerance. |
| ADV-09 | Distributed tracing | P3 | Investigation of distributed execution flows. |

## 14. Competency Verification

A competency may only be considered demonstrated when relevant implementation evidence exists.

For each completed competency, the following information should be recorded:

- Competency identifier.
- Current proficiency level.
- Associated feature or GitHub issue.
- Relevant source code.
- Automated verification or demonstration evidence.
- Associated technical documentation, where applicable.
- Known limitations or remaining knowledge gaps.

A competency must not be presented as independently understood solely because an AI coding agent has successfully implemented it.

## 15. Learning and Assessment Criteria

For essential competencies, the developer should be capable of:

1. Explaining the fundamental concepts.
2. Describing their application within SerWatch.
3. Independently implementing or modifying a representative example.
4. Justifying important technical decisions.
5. Evaluating relevant alternatives and trade-offs.
6. Identifying potential failures and limitations.
7. Explaining how the implementation is verified.

## 16. Scope and Technology Selection Rules

The competency matrix defines learning objectives rather than mandatory application features.

Overlapping competencies should be demonstrated through shared functionalities whenever possible.

Technology selection must remain proportional to the application requirements. Advanced technologies must not be introduced solely to increase the number of technologies listed in the portfolio.

The exact technology stack, implementation approach and functional scope will be established in subsequent planning stages.

## 17. Continuous Maintenance

This document must evolve throughout the software development lifecycle.

Competencies may be added, removed or reprioritised when justified by technical findings, professional objectives or project constraints.

The matrix should eventually provide direct links to implementation evidence, allowing technical reviewers to verify the competencies demonstrated by the project.