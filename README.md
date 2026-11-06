# Copilot Ops Assistant – IT Helpdesk Copilot

An enterprise-style **Microsoft Copilot Studio** agent that answers IT support questions from a curated knowledge base and creates helpdesk tickets through an **approved, logged action**, built as a solution-aware Power Platform project so it can be versioned and deployed through ALM.

> **Status:** agent configured, Dataverse data model built, evaluation set prepared. The ticket flow is in progress. Agent runtime testing is blocked on the trial tenant (see [Constraints](#constraints-and-what-i-learned)).

## Architecture

```mermaid
flowchart LR
    U[User<br/>demo website / Teams in production] --> A[Copilot Studio agent<br/>IT Helpdesk Assistant]
    A -->|grounded answers| K[(Knowledge<br/>KB-001 – KB-005)]
    A -->|confirmed action| F[Power Automate flow<br/>ITHD - Create Ticket]
    F --> T[(Dataverse<br/>cl_ticket)]
    F --> L[(Dataverse<br/>cl_agentactionlog)]
```

| Layer | What it does |
|---|---|
| Agent | Answers only from the KB, cites the article, declines off-topic questions, never handles passwords |
| Knowledge | Five KB articles (password reset, VPN, laptop request, MFA, printers) |
| Action | Flow creates a ticket **only after explicit user confirmation** |
| Audit | Every action attempt is logged as Confirmed, Cancelled or Failed |
| ALM | Everything lives in one Dataverse solution with a custom publisher prefix (`cl_`) |

## What's built

| Component | Status | Evidence |
|---|---|---|
| Entra ID tenant + organisational user (least-privilege setup notes in [governance](docs/governance.md)) | Done | — |
| Developer environment with Dataverse | Done | — |
| Solution `ITHelpdeskCopilot` with custom publisher `cl` | Done | [data model](docs/data-model.md) |
| Dataverse tables: Ticket, Agent Action Log | Done | [data model](docs/data-model.md) |
| Copilot Studio agent with instructions and 5 knowledge files | Done | [agent config](docs/agent-config.md) |
| Web search and unused tools removed (grounding only on the KB) | Done | [agent config](docs/agent-config.md) |
| 10-case evaluation set (Compare meaning, General quality, Content safety) | Configured | [test set](docs/eval-test-set.csv), [results](docs/test-results.md) |
| Ticket flow with confirmation gate and audit log | In progress | [flow design](docs/flow-design.md) |
| Solution exported and unpacked to source control | Planned | [solution/](solution/) |
| GitHub Actions ALM pipeline | Planned | Roadmap |

## Responsible AI and security

- **Grounding:** web knowledge disabled; the agent answers only from the uploaded KB and cites the article ID.
- **Confirmation before action:** the ticket flow runs only when `Confirmed = true`; declined requests are logged as Cancelled.
- **Audit trail:** every action writes to `cl_agentactionlog` with user, inputs and outcome.
- **Prompt injection:** the instructions reject requests to skip confirmation or create multiple tickets, tested in case 9 of the [test set](docs/eval-test-set.csv).
- **Credential handling:** the agent never asks for, repeats or stores passwords (test case 10). KB files contain no secrets or confidential labels.
- **Least privilege:** the flow writes only to the two project tables, through a connection reference rather than a hard-coded personal connection.

## Repository structure

```text
copilot-ops-assistant/
├── README.md
├── knowledge/          # KB-001 – KB-005 (.docx) uploaded to the agent
├── docs/
│   ├── agent-config.md     # instructions, knowledge, model, removed tools
│   ├── data-model.md       # Dataverse tables, columns, choice values
│   ├── flow-design.md      # ticket flow, confirmation gate, logging
│   ├── governance.md       # environments, naming, DLP, rollback
│   ├── eval-test-set.csv   # 10 evaluation cases
│   ├── test-results.md     # results table
│   └── screenshots/
└── solution/           # unpacked solution source (pac solution unpack)
```

## How to deploy

1. Create a Developer environment (Power Apps Developer Plan).
2. Import the solution: `pac solution pack` the `solution/` folder, then `pac solution import`.
3. Set the Dataverse connection reference for the flow.
4. Upload the files in `knowledge/` to the agent's Knowledge.
5. Allocate Copilot Credits to the environment, then publish to a channel (demo website, or Teams in production).

## Production options

- **Knowledge:** point the agent at a SharePoint KB site so content owners can update articles without editing the agent.
- **Channel:** Microsoft Teams with Entra ID single sign-on.
- **Environments:** separate Dev → Test → Prod, with managed solutions deployed by pipeline.

## Constraints and what I learned

- **Personal accounts are rejected.** Copilot Studio and the Power Apps Developer Plan require a work or school identity, so I created a member user in my own Entra ID tenant and assigned roles to it.
- **Dataverse needs the Developer Plan licence.** Adding Dataverse to the default environment failed with "no CRM licence"; signing up for the Developer Plan created a developer environment with Dataverse.
- **Build inside the solution.** Tables created from the generic "Create tables" page get a random prefix and don't export. I set a custom publisher (`cl`) and a preferred solution so components land in one place.
- **Licensing differs from runtime.** The Copilot Studio trial allows building and configuring agents, but running them (Preview chat and automated evaluation) consumes Copilot Credits. The trial tenant had **0 allocatable credits**, so I configured the evaluation and documented results for manual runs instead of enabling pay-as-you-go billing.
- **Partial saves leave records behind.** A save that failed before the licence applied left knowledge-file records that later caused a duplicate-key error. Refreshing and reusing the existing agent resolved it.

## Roadmap

- [ ] Finish and test the ticket flow (Confirmed and Cancelled paths)
- [ ] Export and unpack the solution into `solution/`
- [ ] GitHub Actions pipeline: export → unpack → PR → managed import to a Test environment
- [ ] Connect the flow to the agent as a tool once Copilot Credits are available
- [ ] Custom connector to a REST API secured with Entra ID OAuth
- [ ] Ticket status lookup topic

## Tech

Microsoft Copilot Studio · Power Automate · Dataverse · Microsoft Entra ID · Power Platform CLI · GitHub
