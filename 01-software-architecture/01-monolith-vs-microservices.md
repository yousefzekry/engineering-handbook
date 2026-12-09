# Monolith vs. Microservices: Why I Chose to Refactor Instead of Rewrite

*An architecture decision from my experience modernizing an enterprise ERP.*

## The Problem Wasn't the Monolith

While leading the development of an internal ERP for an engineering consultancy, I faced a problem familiar to many engineering teams: **the system was becoming increasingly difficult to change safely.**

Our business operated across multiple contracts, each with its own rules, policies, and requirements. As new features were introduced, business logic became more interconnected.

Over time, even relatively small changes could require considerable debugging because of tight coupling between different parts of the application.

Sometimes changes would introduce regressions that weren't immediately noticeable. By the time an issue surfaced, tracing it back to its original cause could be difficult.

We needed to improve maintainability without interrupting ongoing development or significantly increasing operational costs.

At the same time, the business wanted to minimize its initial investment while preserving the possibility of eventually offering the software as a SaaS product.

This created an important architectural decision:

**Should we decompose the system into microservices, or improve the internal architecture of the existing monolith?**

## A Real Example: Contract Rules and Hidden Dependencies

One of the clearest examples of our growing architectural complexity came from the Contracts module.

In our ERP, contracts were more than employment agreements. Each contract represented a business context with its own rules and policies.

Administrators could configure contract types and their associated rules. When an employee was assigned to a contract, the application applied the relevant policies across different business operations.

This created dependencies between several modules.

### Employee Information

The Employee Information module assigned employees to their respective contracts.

An employee's contract determined certain rules and behavior applied throughout the application.

### Leave Management

Leave entitlements and balance calculations depended on contract-specific rules.

This meant that changes to contract-related logic could affect how leave balances were calculated for employees assigned to those contracts.

### Document Generation

We used Gotenberg for document generation, with document-related behavior depending partly on the company employing the individual.

This introduced another relationship between organizational information, employee data, and document generation.

### The Problem: Changes Had Unexpected Consequences

These dependencies made sense from a business perspective. The application needed contract information to apply the correct policies.

However, the implementation had become highly coupled.

A change in contract-related code could unexpectedly affect employee information, leave calculations, or generated documents.

The difficult part wasn't always implementing the change itself. It was understanding everything else that might be affected.

Some problems weren't discovered until much later, making the debugging process more expensive and complicated.

As the codebase grew, developers needed to understand increasingly large parts of the application before confidently modifying individual features.

**The problem wasn't that the modules depended on one another. The problem was that the impact of those dependencies was difficult to predict and control.**

This experience strongly influenced my architectural decision.

## Understanding the Actual Requirements

Before choosing an architectural approach, I considered our constraints.

| Consideration | Our situation |
|---|---|
| Users | Approximately 1,000 employees |
| Workload | Internal ERP, not a particularly write-heavy system |
| Primary difficulty | Tight coupling, regressions, and increasing maintenance costs |
| Business complexity | Contract-specific rules and frequently changing requirements |
| Budget | Minimize infrastructure and operational expenses |
| Engineering team | Growing team with varying levels of experience |
| Future direction | Potential evolution into a SaaS product |
| Delivery requirements | Continue shipping features while improving the codebase |

The important observation was that **our biggest bottleneck was development complexity, not distributed-system scalability**.

Introducing additional infrastructure wouldn't necessarily make our existing code easier to understand.

We needed to address the internal structure of the application first.

## Why I Didn't Choose Microservices

Microservices would have allowed us to deploy and potentially scale application components independently.

They can be valuable when different parts of a system have significantly different scaling requirements, when teams need independent deployment cycles, or when stronger service-level isolation is justified.

However, those benefits come with additional responsibilities.

We would have needed to consider:

- Inter-service communication and network failures.
- Distributed data consistency and transactions.
- Deployment coordination and service contracts.
- More complex logging, monitoring, and observability.
- Additional infrastructure and operational overhead.
- Increased engineering effort to maintain a distributed system.

Our ERP wasn't experiencing the kind of workload that required independently scaling multiple services.

More importantly, splitting an application into independently deployed services doesn't automatically eliminate tight coupling.

Poorly defined service boundaries can reproduce the same problems across network calls.

For our situation, I couldn't justify introducing that operational complexity just to organize the code.

**We didn't need multiple independently deployed applications. We needed better boundaries inside the application we already had.**

## The Decision: Move Toward a Modular Monolith

Rather than rewriting the application, I led an incremental refactoring effort.

We focused on separating responsibilities and making business logic easier to locate, understand, test, and modify.

### 1. Extracting Business Logic from Views

We progressively moved business operations into dedicated service modules.

The intention was to reduce the responsibilities handled directly by Django views and make business workflows easier to maintain.

Instead of having request handling and business operations mixed together, we worked toward clearer separation of concerns.

This made it easier for developers to locate the code responsible for particular business operations.

### 2. Organizing Database Queries

We introduced selectors to organize database retrieval logic.

This made it easier to identify frequently used queries, address query-related problems, and optimize database access.

It also reduced the need to search through unrelated application code when investigating a database query.

However, separating queries into selectors doesn't automatically guarantee independent modules. Clear ownership and controlled dependencies are still necessary.

### 3. Refactoring Incrementally

We didn't attempt to redesign the entire application in one release.

Instead, we approached refactoring in smaller steps, preserving existing behavior and running tests as we moved code.

This was especially important because the application already supported operational business processes.

A large rewrite would have introduced considerable risk while development requirements continued to change.

Incremental refactoring allowed us to improve the codebase without requiring an immediate replacement of the existing architecture.

### 4. Developing the Team Alongside the Architecture

One challenge was making sure developers understood why we were introducing these changes.

I started by introducing SOLID principles, separation of concerns, and design patterns, then assigned smaller refactoring tasks.

As engineers became more comfortable with these concepts, they took responsibility for larger modules.

We reviewed code together and discussed architectural decisions as part of the development process.

This allowed us to improve code organization while helping the team become more confident in making architectural decisions independently.

**Architecture isn't only about organizing code. It's also about building a team that understands and maintains the design.**

## What I Learned

### 1. Microservices Are Not a Solution to Spaghetti Code

Moving tightly coupled code into separate services doesn't automatically produce a maintainable architecture.

Without clear ownership and well-defined boundaries, complexity can simply move from function calls to network communication.

Microservices introduce additional failure modes that a monolith doesn't necessarily have.

I learned to address the underlying architectural problem before considering distributed deployment.

### 2. Not All Coupling Is Bad

The relationship between our Contracts and Leave Management modules taught me an important lesson.

Leave calculations legitimately depend on contract-specific business rules.

That dependency exists because of the business domain.

The goal isn't to eliminate every dependency. It's to reduce unnecessary implementation coupling and make interactions between modules easier to understand and maintain.

### 3. A Modular Monolith Still Requires Discipline

Separating code into services and selectors improves organization, but file structure alone doesn't guarantee architectural independence.

Module ownership, dependency direction, public interfaces, and clearly defined responsibilities are equally important.

A modular monolith can still become tightly coupled if developers bypass intended boundaries.

### 4. Architecture Must Reflect Business Constraints

A technically sophisticated design isn't necessarily the most appropriate one.

Infrastructure cost, team capabilities, maintenance responsibilities, and current workload all matter.

For our system, the cost of introducing distributed services outweighed the benefits we expected at that stage.

### 5. Refactoring Is Also a Leadership Challenge

Changing architecture requires changing how people develop software.

Teaching the team why boundaries matter was just as important as writing the refactored code.

Introducing architectural concepts gradually and allowing developers to build confidence through practical tasks made the transition more manageable.

### 6. Future Scalability Doesn't Require Premature Distribution

A monolith can support significant workloads and can be horizontally scaled when designed appropriately.

If independent scaling, deployment ownership, or operational requirements eventually justify service extraction, the application can be reassessed using evidence from production.

Choosing a monolith today doesn't mean rejecting microservices permanently.

It means selecting the appropriate architecture for the current stage of the system.

## What I Would Do Differently Today

Looking back, I would place even more emphasis on explicitly documenting module boundaries and permitted dependencies.

For example, when Leave Management requires contract information, I would prefer a clearly defined interface that exposes the required business information without unnecessarily exposing internal implementation details.

I would also introduce Architecture Decision Records (ADRs) to document the context, alternatives, and trade-offs behind significant decisions.

Another improvement would be automated architecture checks where practical, so that architectural principles aren't enforced solely through code review.

Finally, I would establish more systematic maintainability measurements, such as regression frequency, dependency complexity, and debugging effort, to evaluate whether the refactoring was achieving its objectives.

These are areas I continue to explore as I develop my architecture and engineering leadership skills.

## Final Thoughts

My biggest lesson from this experience was that architectural maturity isn't measured by the number of services an application has.

It's measured by how effectively the architecture supports business requirements, engineering productivity, reliability, and long-term maintainability.

Our biggest problem wasn't insufficient distribution. It was the difficulty of understanding and safely changing interconnected business logic.

Moving toward a modular monolith helped us approach that problem incrementally, without introducing operational complexity we couldn't justify.

**The right architecture was not the most distributed one. It was the one that addressed our actual problems without introducing unnecessary complexity.**

---

*This case study is based on professional experience. Implementation details are generalized to avoid disclosing proprietary information.*
