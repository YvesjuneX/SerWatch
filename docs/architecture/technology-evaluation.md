# Technology Evaluation and Selection

## 1. Purpose

This document establishes the initial technology stack for SerWatch and explains the reasoning behind its selection.

Technology decisions are guided by the approved project vision, engineering objectives, competency matrix and functional scope.

The selected technologies must provide a technically coherent foundation while supporting the development of competencies relevant to enterprise Java software engineering.

## 2. Selection Criteria

Technologies are evaluated according to the following criteria:

- Suitability for the functional and non-functional requirements.
- Relevance to professional Java backend development.
- Educational value.
- Compatibility with the existing technology ecosystem.
- Maintainability and long-term support.
- Security and reliability.
- Implementation and operational complexity.
- Availability of documentation and community resources.
- Reproducibility and testability.
- Proportionality to the project scope.

Technology popularity alone is not sufficient justification for inclusion.

## 3. Selected Technology Stack

| Category | Selected technology | Status |
|---|---|---|
| Programming language | Java 21 LTS | MVP |
| JDK distribution | Eclipse Temurin OpenJDK | MVP |
| Backend framework | Spring Boot 4.2.x | MVP |
| Web framework | Spring MVC | MVP |
| Build management | Apache Maven and Maven Wrapper | MVP |
| Database | PostgreSQL 18.x | MVP |
| Persistence abstraction | Spring Data JPA | MVP |
| ORM | Hibernate | MVP |
| Database connectivity | PostgreSQL JDBC driver | MVP |
| Database migrations | Flyway | MVP |
| API architecture | REST | MVP |
| Data representation | JSON | MVP |
| JSON processing | Jackson | MVP |
| API contracts | OpenAPI | MVP |
| API documentation | springdoc-openapi and Swagger UI | MVP |
| Input validation | Jakarta Bean Validation | MVP |
| Authentication and authorisation | Spring Security | MVP |
| Password management | Spring Security PasswordEncoder | MVP |
| HTTP communication | Java HttpClient | MVP |
| Scheduling | Spring Scheduling | MVP |
| Concurrency | Java ExecutorService and related concurrency utilities | MVP |
| Unit testing | JUnit Jupiter | MVP |
| Dependency mocking | Mockito | MVP |
| Application testing | Spring Boot Test | MVP |
| API testing | MockMvc | MVP |
| Security testing | Spring Security Test | MVP |
| Database integration testing | Testcontainers | MVP |
| Coverage measurement | JaCoCo | MVP |
| Logging | SLF4J and Logback | MVP |
| Operational health | Spring Boot Actuator | MVP |
| Application metrics | Micrometer | MVP |
| Containerisation | Docker | MVP |
| Local infrastructure | Docker Compose | MVP |
| Version control | Git | MVP |
| Repository platform | GitHub | MVP |
| Project management | GitHub Projects | MVP |
| Continuous integration | GitHub Actions | MVP |
| Dependency maintenance | Dependabot | MVP |
| Technical documentation | Markdown and Mermaid | MVP |

## 4. Technology Decisions

### TD-001 — Programming Language

Selected: Java 21 LTS using Eclipse Temurin OpenJDK.

Alternatives considered: Java 17 and Java 25.

Java 21 provides a modern long-term support foundation with established enterprise development relevance. It supports the language features, concurrency facilities and standard libraries required by the application.

Java 25 is a valid alternative, but its additional capabilities are not required for the initial scope.

### TD-002 — Backend Framework

Selected: Spring Boot 4.2.x.

Alternatives considered: Spring Boot 3.5, Quarkus, Micronaut and Jakarta EE.

Spring Boot provides an integrated ecosystem for web development, dependency injection, configuration, security, persistence, testing and operational monitoring.

A supported Spring Boot 4.2 release is preferred over an older release line without standard open-source maintenance.

### TD-003 — Build Management

Selected: Apache Maven with Maven Wrapper.

Alternative considered: Gradle.

Maven provides declarative dependency management, established build lifecycle conventions and integration with the Spring Boot ecosystem.

Maven Wrapper ensures that the project uses a consistent, explicitly configured Maven version.

### TD-004 — Web Framework

Selected: Spring MVC.

Alternative considered: Spring WebFlux.

Spring MVC provides a conventional request-processing model that is appropriate for the application's REST API and blocking relational persistence operations.

Reactive programming is not required by the initial application scope.

### TD-005 — Relational Database

Selected: PostgreSQL 18.x.

Alternatives considered: MySQL, MariaDB and SQL Server.

PostgreSQL provides relational integrity, transaction management, database constraints, indexing and advanced SQL capabilities.

These capabilities support service registration, monitoring history, incident management and operational statistics.

PostgreSQL 18 provides a supported and established baseline without requiring the adoption of the newest major database release.

### TD-006 — Persistence

Selected: Spring Data JPA with Hibernate.

Alternatives considered: JDBC, Spring JDBC, MyBatis and jOOQ.

Spring Data JPA provides repository abstractions, while Hibernate implements the Jakarta Persistence specification.

This approach supports relational persistence, entity relationships and transaction management while providing opportunities to study object-relational mapping and its associated trade-offs.

Explicit SQL may be introduced where justified by query complexity or performance requirements.

### TD-007 — Database Migrations

Selected: Flyway.

Alternatives considered: Liquibase and automatic schema management through Hibernate.

Flyway provides version-controlled database schema evolution through migration scripts.

Database changes must be traceable and reproducible across development, testing and deployment environments.

Hibernate schema validation should be used in persistent environments instead of uncontrolled automatic schema modification.

### TD-008 — API Design

Selected: REST, JSON, OpenAPI and Swagger UI.

Alternative considered: GraphQL.

REST provides a suitable resource-oriented interface for service management, incident management and operational data retrieval.

OpenAPI establishes documented API contracts, while Swagger UI provides interactive API exploration and demonstration capabilities.

Jakarta Bean Validation will be used to enforce applicable input constraints.

### TD-009 — Application Security

Selected: Spring Security.

Spring Security provides established authentication, authorisation and access control mechanisms.

The application will use predefined roles and appropriate password hashing mechanisms.

Session-based authentication is the provisional baseline. The final authentication strategy, including evaluation of JWT-based authentication, will be established during security design.

Custom cryptographic algorithms and unnecessary identity infrastructure are excluded.

### TD-010 — Monitoring and Concurrency

Selected: Java HttpClient, Spring Scheduling and native Java concurrency utilities.

Alternatives considered: Spring WebFlux, Quartz and external task-processing infrastructure.

The selected technologies support periodic HTTP availability checks, concurrent execution, timeout handling and background processing without introducing distributed infrastructure.

Concurrency must remain bounded and appropriate to the available resources.

The detailed execution model will be established during technical design.

### TD-011 — Testing

Selected: JUnit Jupiter, Mockito, Spring testing facilities and Testcontainers.

The selected tools provide complementary approaches to unit testing, API verification, security testing and integration testing.

Database integration tests will use PostgreSQL to reduce behavioural differences between testing and deployed environments.

JaCoCo will provide coverage measurements, but coverage percentages must not replace meaningful verification of critical behaviour.

### TD-012 — Containerisation

Selected: Docker and Docker Compose.

Alternatives considered: Manual installation, virtual machine-based deployment and Kubernetes.

Docker provides reproducible application packaging, while Docker Compose coordinates the application and its supporting database.

The initial deployment scope does not require container orchestration infrastructure.

### TD-013 — Continuous Integration

Selected: GitHub Actions.

Alternatives considered: Jenkins and GitLab CI/CD.

GitHub Actions provides automated build and verification workflows integrated with the project's repository.

Continuous integration will verify relevant implementation changes through compilation, automated tests and approved quality checks.

Automated deployment will be evaluated according to future infrastructure requirements.

### TD-014 — Observability

Selected: Spring Boot Actuator, Micrometer, SLF4J and Logback.

The selected technologies support application health verification, operational metrics and structured logging.

Advanced external monitoring infrastructure is not required for the initial MVP.

### TD-015 — Development Architecture

Selected: A modular monolith using the Spring ecosystem.

Alternative approaches considered: Traditional unstructured monolithic architecture and distributed microservices.

The application will be organised around explicit business modules with controlled dependencies.

This approach balances maintainability, architectural learning and operational simplicity.

Detailed module boundaries, dependency rules and internal architectural patterns will be established during software architecture design.

## 5. Complementary Technologies

The following technologies may be evaluated after establishing the core backend:

| Technology | Potential application |
|---|---|
| Spring Mail | Operational email notifications |
| Angular | Web-based administration interface |
| TypeScript | Typed frontend development |
| Angular Material | Reusable frontend components |
| AWS | Cloud deployment |
| Prometheus | Operational metrics collection |
| Grafana | Metrics visualisation |
| Apache POI | Excel reporting |
| Spring Modulith | Application module verification and documentation |
| ArchUnit | Automated architectural rule verification |
| WebSockets | Real-time frontend updates |

These technologies are not mandatory MVP dependencies.

Their adoption requires an identifiable technical or educational justification.

## 6. Excluded Technologies

The following technologies and architectural approaches are excluded from the initial implementation:

- Distributed microservices.
- Kubernetes.
- Apache Kafka.
- RabbitMQ.
- Redis.
- MongoDB.
- Elasticsearch.
- GraphQL.
- Spring WebFlux.
- Separate Python backend services.
- Artificial intelligence integration.

These exclusions prevent unnecessary complexity and maintain alignment with the approved backend scope.

They may be reconsidered through an approved scope or architectural change.

## 7. Dependency Management

The project will use Spring Boot dependency management to coordinate compatible versions of its managed libraries.

Dependency versions must not be overridden without technical justification.

External dependencies and Maven plugins that are not managed by the selected Spring Boot configuration must use explicitly defined compatible versions.

Dependencies must be introduced incrementally according to approved implementation requirements.

## 8. Version Policy

The initial version baselines are:

- Java 21 LTS.
- Spring Boot 4.2.x.
- A stable and compatible Maven 3.x release.
- PostgreSQL 18.x.
- A compatible springdoc-openapi 3.3.x release.
- Docker Compose v2.

Exact dependency, plugin and container image versions will be established during development environment preparation.

Stable releases must be preferred over milestone, release candidate and snapshot versions.

The effective build configuration and deployment definitions will serve as the authoritative sources of exact implementation versions.

Security and compatibility updates must be evaluated and verified through automated tests before adoption.

## 9. Development and Learning Considerations

The technology stack is designed to provide practical exposure to enterprise Java development without introducing unnecessary infrastructure.

The developer must understand the responsibilities, operation and relevant limitations of each core technology.

Automation libraries and framework abstractions should not prevent the developer from understanding the underlying programming concepts.

Implementation progress and developer proficiency must be evaluated separately.

## 10. Decision Management

The decisions documented here establish the initial technology baseline.

Significant architectural decisions will subsequently be formalised through Architecture Decision Records.

Changes to the selected stack must be justified according to technical requirements, compatibility, security, maintainability or meaningful educational value.

Technology additions must not be made solely to increase the number of technologies presented in the portfolio.

## 11. References

- Java: https://dev.java/
- Eclipse Temurin: https://adoptium.net/
- Spring Boot: https://spring.io/projects/spring-boot
- Spring Boot System Requirements: https://docs.spring.io/spring-boot/system-requirements.html
- Spring Security: https://spring.io/projects/spring-security
- Apache Maven: https://maven.apache.org/
- PostgreSQL Versioning Policy: https://www.postgresql.org/support/versioning/
- Hibernate: https://hibernate.org/orm/
- Flyway: https://documentation.red-gate.com/flyway
- OpenAPI: https://spec.openapis.org/
- springdoc-openapi: https://springdoc.org/
- JUnit: https://junit.org/
- Mockito: https://site.mockito.org/
- Testcontainers: https://testcontainers.com/
- Docker: https://docs.docker.com/
- GitHub Actions: https://docs.github.com/en/actions

## 12. Related Documentation

- [Project Vision](../project/vision.md)
- [Engineering Objectives](../project/engineering-objectives.md)
- [Engineering Competency Matrix](../project/competency-matrix.md)
- [Project Scope](../project/scope.md)