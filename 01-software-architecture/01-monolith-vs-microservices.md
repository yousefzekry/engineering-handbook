# Monolith vs. Microservices: Why I Chose to Refactor Instead of Rewrite

*An architecture decision from my experience modernizing an enterprise ERP.*

## The Problem Wasn't the Monolith

While leading the development of an internal ERP for an engineering consultancy, I faced a problem familiar to many engineering teams: the system was becoming increasingly difficult to change.

Our business operated across multiple contracts, each with its own requirements. As new features were introduced, business logic became more interconnected.

Over time, even relatively small changes could require considerable debugging because of the coupling between different parts of the application.

We needed to improve maintainability without interrupting development or significantly increasing operating costs.

At the same time, the business wanted to minimize its investment while preserving the possibility of eventually offering the software as a SaaS product.

This created an important architectural decision:

**Should we decompose the system into microservices, or improve the internal architecture of the existing monolith?**

## Understanding the Actual Requirements

Before choosing an architectural approach, I considered our constraints.

| Consideration | Our situation |
|---|---|
| Users | Approximately 1,000 employees |
| Workload | Internal ERP, not a particularly write-heavy system |
| Primary difficulty | Tight coupling and increasing maintenance costs |
| Budget | Minimize infrastructure and operational expenses |
| Engineering team | Growing team with varying levels of experience |
| Future direction | Potential evolution into a SaaS product |
| Delivery requirements | Continue shipping features while improving the codebase |

The important observation was that **our biggest bottleneck was development complexity, not distributed-system scalability**.

## Why I Didn't Choose Microservices

Microservices would have allowed us to deploy and potentially scale application components independently.

However, those benefits came with additional responsibilities.

We would have needed to consider service communication, distributed transactions, deployment coordination, inter-service contracts, and more complex observability.

Splitting an application into independently deployed services also doesn't automatically eliminate tight coupling. Poorly defined service boundaries can reproduce the same problems across network calls.

For our situation, I couldn't justify introducing that operational complexity just to organize the code.

**We didn't need multiple independently deployed applications. We needed better boundaries inside the application we already had.**

## The Decision: Move Toward a Modular Monolith

Rather than rewriting the application, I led an incremental refactoring effort.

We focused on separating responsibilities and making business logic easier to locate, understand, test, and modify.

### 1. Extracting Business Logic from Views

Business operations were moved toward dedicated service modules.

The intention was to reduce the responsibility of views and make business workflows easier to maintain.

### 2. Organizing Database Queries

We introduced selectors to organize database retrieval logic.

This made it easier to identify frequently used queries, address query-related problems, and optimize database access.

### 3. Refactoring Incrementally

We didn't attempt to redesign the entire application in one release.

Instead, we approached refactoring in smaller steps, preserving existing behavior and running tests as we moved code.

This was important because the application was already serving business operations.

### 4. Developing the Team Alongside the Architecture

One challenge was making sure developers understood why we were introducing these changes.

I started by introducing SOLID principles and design patterns, then assigned smaller refactoring tasks.

As engineers became more comfortable, they took responsibility for larger modules.

This allowed us to improve code organization while helping the team become more confident in making architectural decisions.

## What I Learned

### 1. Microservices Are Not a Solution to Spaghetti Code

Moving tightly coupled code into separate services doesn't automatically produce a maintainable architecture.

Without clear ownership and well-defined boundaries, complexity simply moves from function calls to network communication.

### 2. A Modular Monolith Still Requires Discipline

Separating code into services and selectors improves organization, but file structure alone does not guarantee architectural independence.

Module ownership, dependency direction, and public interfaces are equally important.

### 3. Architecture Must Reflect Business Constraints

A technically sophisticated design is not necessarily the most appropriate one.

Infrastructure cost, team capabilities, maintenance responsibilities, and current workload matter.

### 4. Refactoring Is Also a Leadership Challenge

Changing architecture requires changing how people develop software.

Teaching the team why boundaries matter was just as important as writing the refactored code.

### 5. Future Scalability Doesn't Require Premature Distribution

A monolith can support significant workloads and can be horizontally scaled when designed appropriately.

If independent scaling, deployment ownership, or organizational requirements eventually justify service extraction, the application can be reassessed using evidence from production.

## What I Would Do Differently Today

Looking back, I would place even more emphasis on explicitly documenting module boundaries and permitted dependencies.

I would also introduce architectural decision records and automated checks where practical, so that architectural principles aren't enforced solely through code review.

Another improvement would be establishing more systematic maintainability measurements to evaluate whether the refactoring was achieving its objectives.

These are areas I continue to explore as I develop my architecture and engineering leadership skills.

## Final Thoughts

My biggest lesson from this experience was that architectural maturity isn't measured by the number of services an application has.

It's measured by how effectively the architecture supports business requirements, engineering productivity, reliability, and long-term maintainability.

**The right architecture was not the most distributed one. It was the one that addressed our actual problems without introducing unnecessary complexity.**

---

*This case study is based on professional experience. Implementation details are generalized to avoid disclosing proprietary information.*
