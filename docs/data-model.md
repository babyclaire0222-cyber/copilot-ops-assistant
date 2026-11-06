# Data model

Solution: **IT Helpdesk Copilot** (`ITHelpdeskCopilot`), publisher **Claire**, prefix **`cl`**.

## Ticket (`cl_ticket`)

| Column | Logical name | Type | Notes |
|---|---|---|---|
| Title | `cl_title` | Single line of text | Primary name column |
| Description | `cl_description` | Multiple lines of text | |
| Category | `cl_category` | Choice | Access, Hardware, Software, Network |
| Priority | `cl_priority` | Choice | Low, Medium, High (default Medium) |
| Ticket Status | `cl_ticketstatus` | Choice | New, In Progress, Resolved (default New) |
| Requester Email | `cl_requesteremail` | Email | |
| Ticket Number | `cl_ticketnumber` | Autonumber | `INC-` + 5 digits |

"Ticket Status" is used instead of "Status" because every Dataverse table already has a built-in Status column.

## Agent Action Log (`cl_agentactionlog`)

| Column | Logical name | Type | Notes |
|---|---|---|---|
| Action Name | `cl_actionname` | Single line of text | Primary name column |
| User | `cl_user` | Email | Who triggered the action |
| Inputs | `cl_input` | Multiple lines of text | Values passed to the action |
| Outcome | `cl_outcome` | Choice | Confirmed, Cancelled, Failed |
| Ticket | `cl_ticket` | Lookup → Ticket | Empty when no ticket was created |

## Choice values

Values come from the publisher's option-value prefix. Example for Category:

| Label | Value |
|---|---|
| Access | 121530000 |
| Hardware | 121530001 |
| Software | 121530002 |
| Network | 121530003 |

Confirm the values for Priority and Outcome in the table designer before using them in a flow.
