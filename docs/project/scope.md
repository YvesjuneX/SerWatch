# Project Scope

## 1. Purpose

This document defines the functional and technical boundaries of SerWatch.

The project scope is established according to the engineering objectives and competency matrix, prioritising technical learning, professional relevance, implementation efficiency and verifiable software engineering competencies.

SerWatch is an engineering portfolio project rather than a commercial product.

## 2. Product Overview

SerWatch is a backend-focused IT operations platform designed to register infrastructure resources, monitor service availability, detect operational failures, manage incidents and provide access to historical operational information.

The application provides a realistic business domain for applying enterprise Java development practices, including REST API development, relational persistence, security, concurrency, transaction management and automated testing.

## 3. Scope Selection Principles

Functionalities are selected according to the following principles:

- Relevance to professional Java backend development.
- Technical and educational value.
- Ability to demonstrate verifiable engineering competencies.
- Functional coherence within the application domain.
- Proportional implementation complexity.
- Security, reliability and maintainability.
- Avoidance of redundant or unnecessarily complex functionalities.

The project prioritises a limited but technically meaningful scope over a large number of superficial features.

## 4. Operational Context

The initial application is designed for a single organisation managing a collection of servers and monitored services.

The primary user profiles are administrators, technicians and users with read-only access.

The system will operate within an explicitly authorised monitoring environment.

The initial release does not target large-scale distributed infrastructure or multi-tenant commercial operations.

## 5. Minimum Viable Product

The MVP consists of six functional modules.

### M01 — Identity and Access Management

- User authentication.
- Administrator-managed user creation.
- User account management and deactivation.
- Secure password storage.
- Predefined user roles.
- Role-based authorisation.
- Protection of restricted API operations.

### M02 — Infrastructure and Service Registry

- Server registration and management.
- Service registration and management.
- Optional association of services with servers.
- Infrastructure and service archival.
- Service criticality classification.
- Monitoring configuration.
- Monitoring activation and deactivation.
- Resource searching, filtering and pagination.

### M03 — Service Monitoring

- HTTP and HTTPS availability monitoring.
- Automatic scheduled availability checks.
- Concurrent monitoring with controlled resource consumption.
- Configurable monitoring intervals and request timeouts.
- Response time measurement.
- Failure and recovery detection.
- Consecutive check threshold evaluation.
- Historical monitoring result persistence.
- Manual availability checks.
- Monitoring resumption after application restart.
- Restriction of monitoring destinations to authorised targets.

### M04 — Incident Management

- Automatic incident creation based on monitoring results.
- Manual incident creation.
- Prevention of duplicate automatically generated active incidents for the same outage.
- Incident assignment.
- Incident priority management.
- Controlled incident state transitions.
- Incident resolution notes.
- Incident history.
- Association of incidents with affected services.
- Incident searching, filtering and pagination.

### M05 — Operational Statistics

- Service availability statistics.
- Average response time calculation.
- Successful and failed monitoring check counts.
- Incident statistics by status.
- Historical statistics filtered by date range.
- REST API access to operational statistics.

### M06 — Audit History

- Registration of significant user and system actions.
- Recording of infrastructure modifications.
- Recording of incident state transitions.
- Association of audit events with responsible users or system processes.
- Timestamped audit records.
- Restricted access to audit history.

## 6. Cross-Cutting Engineering Scope

The MVP includes the engineering infrastructure necessary to implement, verify and operate its functional modules.

### 6.1. Backend and Architecture

- Java-based backend development.
- Modular application architecture.
- Explicit separation of responsibilities.
- Dependency management.
- REST API design.
- Request validation.
- Consistent exception handling.
- Environment-specific configuration.

### 6.2. Data Management

- Relational database design.
- Object-relational persistence.
- Database schema migrations.
- Referential integrity and database constraints.
- Transaction management.
- Historical data retention.
- Appropriate database indexing.

### 6.3. Security

- Authentication and authorisation.
- Secure credential management.
- Input validation.
- Monitoring destination restrictions.
- Protection of sensitive configuration.
- Verification of critical security requirements.

### 6.4. Testing and Quality

- Automated unit tests.
- Automated integration tests.
- API behaviour verification.
- Authentication and authorisation tests.
- Verification of critical business rules.
- Concurrency and failure scenario testing.
- Continuous integration.

### 6.5. Deployment and Reproducibility

- Containerised application execution.
- Reproducible database and application environments.
- Automated build and verification workflows.
- Basic operational logging and health verification.
- Documented installation and execution procedures.

### 6.6. Engineering Documentation

- Functional and non-functional requirements.
- Business rules and acceptance criteria.
- Architecture documentation.
- Architecture Decision Records.
- Database design documentation.
- OpenAPI contracts.
- Security and testing documentation.
- Traceable development history.
- Competency evidence.

## 7. Initial Application Interface

The initial MVP will expose application functionality through a documented REST API.

The application must be demonstrable using API documentation tools, reproducible API requests, automated tests and predefined demonstration scenarios.

A graphical web interface is not required for completion of the initial backend MVP.

## 8. Complementary Scope

The following functionalities may be implemented after the initial MVP, subject to technical justification and available development time:

- Email notifications.
- Scheduled maintenance windows.
- CSV and Excel reporting.
- Web-based administration interface.
- Cloud deployment.
- Real-time frontend updates.
- Advanced application observability.
- Additional monitoring protocols.
- Operational task automation.
- Technical documentation management.

Complementary functionalities are not required for MVP completion.

## 9. Excluded Scope

The following functionalities and architectural approaches are excluded from the initial development scope:

- Artificial intelligence assistants.
- Mobile applications.
- Commercial billing and subscription management.
- Multi-tenant architecture.
- Distributed microservices.
- Kubernetes-based infrastructure.
- External message broker infrastructure.
- Distributed caching infrastructure.
- Arbitrary remote command execution.
- Advanced server resource monitoring.
- Extensive interface customisation.
- Commercial market differentiation requirements.

These exclusions may be reconsidered through an approved scope change.

## 10. MVP Completion Criteria

The MVP will be considered complete when:

- All approved MVP functionalities satisfy their acceptance criteria.
- User access restrictions are implemented and verified.
- Services can be registered and monitored automatically.
- Monitoring failures can generate incidents without unintended duplication.
- Incidents can be assigned, investigated and resolved.
- Monitoring results and operational history are persisted.
- Basic operational statistics are available through the REST API.
- Critical business rules and integration behaviour are verified through automated tests.
- The application can be executed in a reproducible environment.
- Automated build and verification workflows pass.
- Relevant technical documentation is available and consistent with the implementation.
- A complete operational scenario can be demonstrated.
- Significant limitations and remaining technical debt are documented.

## 11. Scope Management

The approved project scope establishes the initial development boundaries.

Any proposed addition must be evaluated according to its educational value, professional relevance, technical suitability, implementation complexity and impact on existing requirements.

Significant scope changes must be documented and approved before implementation.

Detailed requirements, business rules, API contracts, architectural decisions and implementation specifications will be established during subsequent planning stages.

## 12. Related Documentation

- [Project Vision](vision.md)
- [Engineering Objectives](engineering-objectives.md)
- [Engineering Competency Matrix](competency-matrix.md)