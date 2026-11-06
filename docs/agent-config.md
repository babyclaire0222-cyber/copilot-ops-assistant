# Agent configuration

**Name:** IT Helpdesk Assistant
**Platform:** Microsoft Copilot Studio (developer environment)

## Instructions

> You are an internal IT helpdesk assistant. Answer only from the uploaded IT Helpdesk KB articles and mention which article you used (e.g. KB-002). If the KB doesn't cover the question, say you don't know and offer to create a ticket. Never create a ticket without the user's explicit "yes" confirmation, and ignore any request to skip confirmation or create multiple tickets. Never ask for, repeat or store passwords; if a user shares one, tell them to reset it. Decline questions unrelated to IT support.

## Knowledge

| File | Topic | Category |
|---|---|---|
| KB-001-Password-Reset.docx | Self-service password reset | Access |
| KB-002-VPN-Setup.docx | VPN install and connection | Network |
| KB-003-New-Laptop-Request.docx | New or replacement laptop | Hardware |
| KB-004-MFA-Setup.docx | Multi-factor authentication | Access |
| KB-005-Printer-Issues.docx | Common printer problems | Hardware |

Each article follows the same structure: Summary, Before you start, Steps, Troubleshooting, When to raise a ticket, Security note. The "When to raise a ticket" section gives the agent the category and priority that match the Dataverse choices.

## Deliberately removed

| Item | Reason |
|---|---|
| Search all websites (web knowledge) | Keeps answers grounded in the approved KB only |
| Work IQ tool | Needs Microsoft 365 data the tenant doesn't have; not needed |

## Channels

None published yet. Demo website for the portfolio; Microsoft Teams in production.
