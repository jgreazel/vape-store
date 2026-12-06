# Agentic Storefront Spec

A worked example of **spec-driven development (SDD)** with [GitHub Spec Kit](https://github.com/github/spec-kit). The feature is an online specialty coffee & tea storefront where an **AI product advisor** chats with shoppers, recommends 2–3 products from the catalog, and hands them off to a 3-step checkout.

> **This repo is a specification, not an implementation.** There is no application code here. It holds the artifacts Spec Kit produces *before* code is written: a constitution, a feature spec, a technical plan, a data model, API contracts and a dependency-ordered task list. Point an AI coding agent at them with `/speckit.implement`, or use them as a reference for what a complete SDD package looks like.

## What's in the box

```text
.specify/memory/constitution.md          # Project principles every spec and plan is checked against
specs/001-agentic-product-advisor/
├── spec.md                              # WHAT and WHY: user stories, requirements, success criteria
├── checklists/requirements.md           # Spec quality gate + the clarification questions and answers
├── plan.md                              # HOW: stack, architecture, constitution check, project layout
├── data-model.md                        # PostgreSQL schema, validation rules, order state machine
├── contracts/
│   ├── advisor-api.md                   # Conversational endpoint, streaming, ranking, fallback
│   ├── product-api.md                   # Catalog, filtering, detail, reviews
│   └── checkout-api.md                  # 3-step checkout, payment failure recovery, stock checks
├── quickstart.md                        # How a developer would stand the system up and test it
└── tasks.md                             # ~270 tasks grouped by user story, with [P] parallel markers
.github/agents, .github/prompts          # Spec Kit slash commands (Copilot integration)
```

## The feature in one paragraph

A shopper lands on the home page and is greeted by an advisor that asks about brew method, flavor, caffeine level and budget, then recommends 2–3 in-stock products with a short reason for each. Recommendations are **grounded**: the server passes the catalog to the model and drops any product ID that isn't in it (FR-012), so the advisor can't invent products, prices or stock. Shoppers who'd rather not chat can skip to filtered browsing. Checkout is capped at three steps with guest checkout, saved-address prefill and a retry path that keeps the cart when a payment fails. Targets include LCP < 1 s on mobile 4G, checkout < 90 s, and advisor first-token < 3 s.

## How the spec → plan → tasks flow works

Each Spec Kit command produces one artifact and feeds the next. The constitution is the guardrail at every step.

| Step | Command | Output in this repo | What it pins down |
| --- | --- | --- | --- |
| 0 | `/speckit.constitution` | `.specify/memory/constitution.md` | Non-negotiables: SSR + progressive enhancement, Web Components, WCAG 2.1 AA, Core Web Vitals budgets, TDD, 3-step checkout |
| 1 | `/speckit.specify` | `spec.md` | Five prioritized, independently testable user stories (P1–P3), 16 functional requirements, 10 measurable success criteria. No technology choices. |
| 2 | `/speckit.clarify` | `spec.md` → *Clarifications*, `checklists/requirements.md` | Ambiguities turned into explicit decisions (latency SLA, payment-failure recovery, off-catalog requests, guest checkout, SMS scope) |
| 3 | `/speckit.plan` | `plan.md`, `data-model.md`, `contracts/`, `quickstart.md` | Stack (Node/Express, PostgreSQL, native Web Components, Stripe, LLM API), a constitution check that has to pass, schema, and API contracts |
| 4 | `/speckit.tasks` | `tasks.md` | Tasks ordered by dependency and grouped by user story so each story ships as its own increment; `[P]` marks tasks that can run in parallel |
| 5 | `/speckit.analyze` | *(report)* | Cross-checks spec ↔ plan ↔ tasks for gaps and contradictions before any code is written |
| 6 | `/speckit.implement` | *(code)* | Not run here. This is where an agent works through `tasks.md` |

A few things worth noticing when you read the artifacts:

- **Traceability.** Requirements (FR-0xx) and success criteria (SC-0xx) are referenced from the plan, contracts and tasks, so you can follow a requirement from user story to test task.
- **Independent increments.** Every user story has its own *Independent Test*, and `tasks.md` is grouped the same way. US1 (advisor) plus US2 (checkout) is a shippable MVP on its own.
- **Tests first.** Each story phase lists its unit, integration and E2E test tasks, marked TDD.
- **AI behavior is specified like any other requirement.** Latency SLA, fallback to browse when the model is unavailable, a 10-exchange cap, rate limits, and grounding with a test task that proves it (T086).

## Running Spec Kit against this repo

Prerequisites: [uv](https://docs.astral.sh/uv/), Git, and an AI agent that Spec Kit supports (this repo is set up for GitHub Copilot in VS Code; Claude Code and others work too).

```bash
# 1. Install the Specify CLI
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# 2. Clone and check the environment
git clone https://github.com/jgreazel/agentic-storefront-spec.git
cd agentic-storefront-spec
specify check

# 3. (Optional) add another agent's slash commands alongside Copilot's
specify init --here --ai claude
```

Then, in your agent's chat:

```text
/speckit.analyze                     # audit the existing spec, plan and tasks for consistency
/speckit.clarify                     # ask the spec more questions and record the answers
/speckit.specify Add a coffee subscription with flexible delivery cadence
                                     # start feature 002 on its own branch, constrained by the same constitution
/speckit.implement                   # have the agent build feature 001 from tasks.md
```

`.specify/feature.json` points the commands at `specs/001-agentic-product-advisor`. New features get their own numbered folder under `specs/`.

## Status

| Artifact | State |
| --- | --- |
| Constitution | v1.0.0, ratified |
| Spec | Complete, clarifications resolved |
| Plan, data model, contracts, quickstart | Complete |
| Tasks | Generated, none started |
| Implementation | Not in this repo |

The store is fictional. Product names, prices and order numbers in the examples are made up.

## License

[MIT](LICENSE) © Jonathan Greazel
