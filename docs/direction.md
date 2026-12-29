# Direction

These are hypotheses, not requests. The stack of each module is decided in [ADR 0004](adr/0004-one-stack-per-module.md), but no module is built until a use case asks for it.

I know where an architecture like this can end, because I built one at WM Trading: one master orchestrator, a TX bus and an RX bus on EventBridge, and SQS queues in front of each service. But users only know what they want after they see what they don't want. So the use cases are written one at a time. The next one is written only when the previous one is closed, from what it showed. Each line below is the pain that would usually push the system one step further. If the real story takes another path, this page changes, not the story.

| Act | A pain that could appear | Where it would push the system |
| --- | --- | --- |
| 1 · Each team asks for its own tool | Each team still works in spreadsheets and paper. Then anyone can open any screen, and nobody knows who decided. | Independent services, each with its own data and its own screen. Then login and roles for the internal teams, with Keycloak. |
| 2 · Stop retyping | "Why do I have to type this proposal again?" | An orchestrator in Nest.js that takes the proposal to Credit and then to Contracts, first the naive way, and then with queues. |
| 3 · One master | "Where is this proposal right now?" Nobody can answer. | The orchestrator becomes the master: it keeps the state of each proposal, with TX and RX, routes and compensation. |
| 4 · Volume arrives | Many proposals a day, and some get lost or processed twice. | Long polling, backoff, visibility timeout, dead-letter queues, idempotency. |
| 5 · People from outside | Farmers want to follow their own proposal. | A customer portal in Next.js, using the login that already exists. The first thing to cut if it weighs too much. |
| 6 · Show it and ship it | It has to run somewhere other than a laptop. | Containers, Terraform on AWS, a pipeline. |

## Order of the modules

1. **Login with Keycloak.** Everything built after it is born protected.
2. **Orchestrator in Nest.js.** It adds something the teams do not have.
3. **Credit in Python.** It changes the code, not what the teams see, so no act asks for it. A pain that could bring it: the score is too simple, and Credit wants a better one.
4. **Documents in Python on Lambda.** It comes after credit, so Python is not new anymore, and it needs S3, so it comes with AWS (act 6). UC-04 stores the documents first, without the cloud.
5. **Customer portal in Next.js.** Last, and only if it is still worth it.

## Written so far

- UC-01 · Sales registers a financing proposal (spec-hermes#16)
- UC-02 · Sales submits a proposal and Credit analyzes it (spec-hermes#17)
- UC-03 · Contracts issues the contract for an approved proposal (spec-hermes#35)
- UC-03 · Nothing reaches main without a pull request, and every merge is released (spec-hermes#38)
- UC-04 · Sales attaches the farmer's documents to a proposal (spec-hermes#36)
- UC-05 · A credit decision is never replaced without anyone noticing (spec-hermes#37)
- UC-06 · Each person signs in and works only on their own team's screen (spec-hermes#41)
