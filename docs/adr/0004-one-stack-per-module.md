# 0004. Each module picks its own stack

Status: accepted · Use case: UC-06 (#41) · Amends: [0001](0001-architecture.md) (more than one front end, one of them rendered on the server)

## Context

Hermes has two goals. It shows how I worked at WM Trading, and it is where I learn and practice. Today every service is in Spring Boot and the front end is in Angular. That covers the first goal and very little of the second: there is no Python, no Node.js back end and no React in it.

ADR 0001 makes a mix possible. The services do not know about each other, and the only way into a domain is its API. If the API stays the same, nobody outside notices that the code behind it changed.

## Decision

**Each module picks its own stack, and the API is the contract between them.**

| Module | Stack | State | Why |
| --- | --- | --- | --- |
| `hermes-proposals` | Spring Boot | stays | It works, and nothing asks for a change. |
| `hermes-contracts` | Spring Boot | stays | Money and transactions: a good place to show Spring. |
| `hermes-credit` | Python, FastAPI | to be rewritten | Rules and calculation, and it can grow into a real score. |
| proposal documents | Python, AWS Lambda | new | A file arrives in S3, a function checks it and ends. No server waits for the next file. |
| `hermes-orchestrator` | Nest.js | new, the repository is empty | A back end with no screen, in TypeScript. |
| `hermes-web` | Angular | stays | The screens of the internal teams. |
| customer portal | Next.js | new, last | Pages for people outside the company, rendered on the server. |
| login | Keycloak | new, first | Users and roles live outside the services, so every stack uses the same login. |

**What comes from WM and what is exploration.** The shape comes from WM: one service per domain, and one master that connects them. The Python, Nest.js and Next.js modules are exploration. I never present them as something I built at WM. From the rewrite on, credit is exploration too.

**The order:** login, orchestrator, credit in Python, documents in Lambda, customer portal. This table is a map, not a backlog. Each module still waits for its use case, and nothing is built before that.

**The rewrite of credit has two rules:**

- The last Spring version gets a tag in `hermes-credit` before the first line of Python, so it can still be read and run.
- The API does not change: same paths, same fields, same errors, including the 409 of UC-05. `hermes-web` must work without a single edit.

## Alternatives

- **Spring for everything.** One stack to learn, build and maintain. For a company with one small team this is the better choice. It fails the second goal of this project.
- **Rewrite contracts instead of credit.** Contracts has the transaction that saves a contract with all its installments, which is what Spring shows best here.
- **Keep credit in Spring and add a second credit service in Python.** Two services would own the same domain, which breaks ADR 0001.
- **Next.js for the orchestrator.** Next.js is for screens, and the orchestrator has none.
- **No customer portal.** Still open. It needs a new kind of user, and Angular already shows front-end work. It is the first thing to cut.

## Consequences

- Hermes shows different stacks working behind one login, and each choice has a reason.
- There are three languages to build, test and update, instead of two. A fix that every service needs is written once per stack.
- Credit is done twice. The rewrite adds no feature for the user, and that is the real price of this decision.
- Flyway and Testcontainers in credit are tied to Java today. What replaces them is decided in the use case that brings the rewrite.
- Lambda and S3 belong to AWS. UC-04 (#36) leaves the cloud out of scope, so it goes on as written, inside `hermes-proposals`, and the function comes in a later use case.
- The customer portal ends two lines of ADR 0001: "one front end for all" and "nothing is rendered on the server". Both still hold for the internal teams.

## How I say it

> Hermes started with Spring Boot services and an Angular front end. The services only know each other's APIs, so I can change what is behind an API without touching the rest. I used that on purpose. Credit is rules and calculation, so it goes to Python with FastAPI. The orchestrator is a back end with no screen, so it is in Nest.js. Contracts stays in Spring, because it handles money and needs transactions. Login is in Keycloak, outside the services, so every stack checks the same token. I'm honest about the reason: the architecture comes from my last company, and the mix of stacks is me learning. In a small team I would keep one stack, because every new one is something else to maintain.

## Words

| Word | Meaning here |
| --- | --- |
| stack | the language and the framework a module is built with |
| API contract | the paths, fields and errors a service promises to keep |
| rewrite | building the same behavior again with different code |
| tag | a fixed name for one commit, used to find a version later |
| serverless function | code that runs when an event arrives and then ends, such as AWS Lambda |
| token | signed data that says who the user is, sent with each request |
| server-side rendering | the server builds the page and sends it ready to the browser |
