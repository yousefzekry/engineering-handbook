# Monolith vs. Microservices: Why I Chose to Refactor Instead of Rewrite

*An architecture decision from my experience modernizing an enterprise ERP.*

## 1. The Problem Wasn't the Monolith

While leading the development of an internal ERP for an engineering consultancy, I encountered a problem that became increasingly difficult to ignore: **our codebase was growing faster than our ability to safely change it.**

Our business operated across multiple contracts, each with different requirements, approval workflows, and employee policies.

As new features were introduced, business logic became increasingly interconnected. A change in one module could unexpectedly affect functionality elsewhere.

Sometimes these regressions weren't discovered immediately. They could surface much later, making debugging more difficult because the original change was no longer obvious.

At the same time, the company wanted to minimize development and infrastructure costs while preserving the possibility of eventually offering the software as a SaaS product.

We faced an architectural decision:

**Should we break the application into microservices or improve the architecture of the existing monolith?**

## 2. A Real Example: Contract Rules and Hidden Dependencies

One of the clearest examples of our architectural problems came from the Contracts module.

In our ERP, a contract wasn't simply a document or an employment agreement. It represented a business context with its own rules.

Administrators could configure contract types and their associated policies. Employees were then assigned to contracts, and the application applied the relevant rules to them.

Those rules influenced multiple areas of the system.

### Employee Information

The employee's assigned contract affected how the application handled employee-related information and behavior.

### Leave Management

Contract-specific rules influenced leave entitlement and balance calculations.

Changing contract logic could therefore have consequences for employee leave management.

### Document Generation

The application used Gotenberg to generate documents, with document behavior depending partly on which company employed the individual.

This introduced another dependency on employee and organizational information.

### The Hidden Cost of Coupling

From a business perspective, these relationships were legitimate. Leave Management needed contract information to apply the correct policies.

The problem was how difficult it became to understand the consequences of changing shared logic.

A modification in the Contracts module could affect employee information, leave calculations, or generated documents.

The application was becoming harder to reason about because developers needed to understand increasingly large portions of the codebase before safely modifying individual features.

The problem wasn't that modules communicated with one another.

**The problem was that their dependencies and responsibilities weren't sufficiently clear, making the impact of changes difficult to predict.**

## 3. Understanding the Actual Requirements

Before deciding on an architectural direction, I considered the problems we actually needed to solve.

| Consideration | Our situation |
|---|---|
| Application | Internal enterprise ERP |
| Users | Approximately 1,000 employees |
| Workload | Not particularly write-heavy |
| Main problem | Tight coupling and maintenance complexity |
| Business requirements | Frequently changing, with contract-specific rules |
| Budget | Minimize operational and infrastructure costs |
| Team | Growing engineering team with different experience levels |
| Future direction | Potential evolution into a SaaS product |

Our main challenge was not handling extremely high throughput or scaling independent services.

It was improving maintainability while continuing to deliver business functionality.

That distinction shaped my decision.

## 4. Why I Didn't Choose Microservices

Microservices can provide valuable benefits, including:

- Independent service deployment.
- Independent scaling of components.
- Clear ownership across autonomous engineering teams.
- Isolation of some operational failures.
- Flexibility in technology selection where justified.

However, these benefits come with additional complexity.

We would need to manage inter-service communication, distributed data consistency, network failures, service observability, and more complex deployments.

We also needed to consider the additional engineering effort required to maintain distributed infrastructure.

For a relatively small internal ERP, that cost was difficult to justify.

More importantly, **moving tightly coupled code into separate deployable services would not automatically eliminate the coupling.**

If service boundaries were poorly designed, we could end up with the same architectural problems, now distributed across network calls.

Our system didn't require that complexity at this stage.

We needed clearer responsibilities, more manageable dependencies, and safer ways to modify existing functionality.

## 5. The Decision: Move Toward a Modular Monolith

Instead of rewriting the application as microservices, I led an incremental refactoring effort to improve modularity within the existing Django application.

Our approach focused on three areas.

### 5.1 Separating Business Logic from Views

We progressively extracted business operations from Django views into dedicated service modules.

The goal was to reduce the amount of responsibility handled directly by views and make business workflows easier to identify and maintain.

This also gave developers more focused locations for modifying business operations.

### 5.2 Organizing Database Queries with Selectors

We introduced selectors to organize database retrieval logic.

This helped developers locate queries, reduce repeated query logic, and identify opportunities for performance optimization.

It also made database-related changes easier to review.

However, extracting queries into selectors doesn't automatically enforce module independence. Clear interfaces and dependency rules are still necessary to establish stronger architectural boundaries.

### 5.3 Refactoring Incrementally

We didn't attempt to rewrite the application in one release.

Instead, we identified areas that needed improvement and refactored them in smaller steps.

The process involved:

1. Identifying problematic dependencies and responsibilities.
2. Breaking refactoring work into manageable tasks.
3. Introducing clearer abstractions where appropriate.
4. Moving code incrementally.
5. Running tests to check existing behavior.
6. Reviewing changes before continuing.

This approach reduced the risk of making large structural changes to a system already supporting business operations.

## 6. The Human Side of Architecture

One challenge I learned from this experience is that architecture isn't only about the codebase.

It's also about the engineering team's ability to understand and maintain it.

While leading the team, I introduced concepts such as SOLID principles, design patterns, separation of concerns, and incremental refactoring.

Rather than immediately assigning large architectural changes, I started with smaller tasks.

As engineers became more comfortable with the concepts, I gradually gave them responsibility for refactoring larger modules.

I wanted developers to understand not only how to organize code, but why particular responsibilities should be separated.

**An architecture that only one engineer understands eventually becomes another maintenance problem.**

## 7. What Improved, and What Still Needed Work

The refactoring effort helped us organize business operations and database queries more clearly.

It also created opportunities to address inefficient queries and reduce unnecessary work.

For example, in the ERP, I later reduced repeated authorization queries per request from 11 to 5, approximately a 55% reduction, without changing authorization behavior.

However, I wouldn't claim that moving logic into services and selectors completely solved coupling.

A modular monolith requires more than well-organized files.

It needs clear module ownership, controlled dependencies, and stable interfaces between business capabilities.

Those are architectural concerns that continue to matter as the application evolves.

## 8. What I Would Do Differently Today

Looking back, there are several improvements I would prioritize.

### Explicit Module Contracts

I would define which interfaces other modules are allowed to depend on, rather than relying solely on folder organization.

For example, Leave Management legitimately needs contract-related information, but that dependency should be expressed through a deliberate interface rather than unnecessary knowledge of the Contracts module's internal implementation.

### Architecture Decision Records

I would document major decisions, including the alternatives considered and the reasons behind the selected approach.

This would help future engineers understand why the architecture evolved as it did.

### Automated Architecture Checks

Where practical, I would introduce tests or architectural tooling to detect forbidden dependencies.

This would help prevent architectural boundaries from gradually deteriorating as new requirements are introduced.

### More Systematic Maintainability Metrics

I would also establish clearer ways to assess whether the refactoring was reducing maintenance difficulty, such as regression frequency, module dependencies, and time spent diagnosing changes.

These are improvements I would consider based on what I learned, rather than features I'm claiming were already implemented.

## 9. When Would I Consider Microservices?

I don't believe microservices are inherently better or worse than a modular monolith.

They solve different problems and introduce different trade-offs.

I would reconsider service extraction if we encountered requirements such as:

- Components requiring significantly different scaling characteristics.
- Multiple autonomous teams needing independent release cycles.
- Strong operational isolation requirements.
- Service boundaries that have become sufficiently stable and well understood.
- A clear business benefit that justifies distributed-system complexity.

Even then, I would prefer extracting services incrementally, supported by production evidence, rather than committing to a complete rewrite.

## 10. Final Lessons

This experience reinforced several principles that influence how I approach software architecture.

**First, architecture should solve demonstrated problems.** Choosing a technology because it is popular doesn't guarantee that it addresses the system's actual limitations.

**Second, modularity and distribution are different concepts.** An application can be modular without being distributed, and a distributed application can still be tightly coupled.

**Third, not all coupling can or should be eliminated.** Business capabilities have legitimate dependencies. The objective is to make those dependencies explicit, understandable, and manageable.

**Finally, architecture is a continuous process.** Business requirements evolve, engineering teams grow, and the choices that made sense at one stage may need to be reconsidered later.

For our situation, moving toward a modular monolith was a pragmatic decision that addressed our immediate challenges without introducing unnecessary infrastructure and operational complexity.

> The best architecture is not necessarily the most sophisticated one. It's the one that solves the right problems while keeping the system understandable, reliable, and maintainable.

---

*This article reflects my professional experience and architectural lessons. Project details have been generalized to avoid disclosing confidential information.*
