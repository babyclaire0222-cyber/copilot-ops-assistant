# Governance

## Environments

| Environment | Type | Purpose |
|---|---|---|
| Dev | Developer | Build and unit test (current) |
| Test | Sandbox / second developer env | Managed solution imported by pipeline (planned) |
| Prod | Production | Managed solution only, no direct edits (production option) |

## Identity and access

- Built with an organisational (Entra ID) member account, not a personal Microsoft account.
- In production, makers would hold Environment Maker in Dev only; the pipeline deploys with a service principal (app registration) added as an application user.
- The flow uses a **connection reference**, so connections are rebound per environment instead of hard-coded.

## Naming conventions

| Item | Convention | Example |
|---|---|---|
| Publisher prefix | `cl` | `cl_ticket` |
| Tables and columns | `cl_` + PascalCase | `cl_RequesterEmail` |
| Flows | `ITHD - <Verb> <Noun>` | `ITHD - Create Ticket` |
| Knowledge files | `KB-###-Topic` | `KB-002-VPN-Setup.docx` |

## Data loss prevention (DLP)

- **Business:** Dataverse, SharePoint, Office 365 Outlook, Microsoft Teams.
- **Blocked:** social media and consumer storage connectors.
- HTTP connectors only by exception.

## Logging and audit

- Every agent action writes a row to `cl_agentactionlog` (who, what inputs, outcome, linked ticket).
- Flow run history kept for troubleshooting; Dataverse auditing can be enabled on both tables in production.

## Change and rollback

- All changes are made in the unmanaged solution in Dev, exported and unpacked to Git, and reviewed by pull request.
- Releases are managed solutions with incremented versions.
- **Rollback:** re-import the previous managed version from the release artifacts.
