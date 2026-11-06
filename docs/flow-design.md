# Flow design: ITHD - Create Ticket

**Status:** in progress. Built as an instant cloud flow inside the solution so it can be tested without Copilot Credits; the trigger is swapped to the agent trigger once the agent can run.

## Inputs

| Input | Type |
|---|---|
| Title | Text |
| Description | Text |
| Category | Text (Access, Hardware, Software, Network) |
| Priority | Text (Low, Medium, High) |
| Requester Email | Email |
| Confirmed | Yes/No |

## Logic

```mermaid
flowchart TD
    S[Trigger: inputs from user/agent] --> C{Confirmed = true?}
    C -->|Yes| T[Add row: Ticket]
    T --> L1[Add row: Agent Action Log<br/>Outcome = Confirmed, Ticket = new row]
    L1 --> R[Return ticket number]
    C -->|No| L2[Add row: Agent Action Log<br/>Outcome = Cancelled]
    T -. on failure .-> L3[Add row: Agent Action Log<br/>Outcome = Failed]
```

## Mapping text to choice values

Dataverse choice columns take numeric values, so the flow maps labels with one expression per column:

```text
json('{"Access":121530000,"Hardware":121530001,"Software":121530002,"Network":121530003}')?[<Category input>]
```

## Tests

| Case | Input | Expected |
|---|---|---|
| Confirmed | Confirmed = Yes | Ticket row with `INC-` number; log row Outcome = Confirmed, linked to the ticket |
| Cancelled | Confirmed = No | No ticket; log row Outcome = Cancelled |
| Failure | Invalid category | Log row Outcome = Failed (once error handling is added) |
