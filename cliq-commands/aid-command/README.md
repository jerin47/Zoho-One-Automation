# /aid Command System

A Zoho Cliq slash command that provides a dynamic, form-based interface for support agents to raise internal requests — chat transfers, call transfers, clarifications, and escalations — directly from a Cliq channel, with automatic logging to the relevant Zoho Desk ticket.

## Problem It Solves

Support agents were raising internal requests via free-form Cliq messages. This caused:
- Requests getting lost in channel noise
- No tracking or audit trail
- Inconsistent information provided per request type
- Managers unable to review or report on internal requests

## How It Works

```
Agent types /aid → Form opens → Agent selects request type
                                      │
                 ┌────────────────────┼────────────────────┐
                 ▼                    ▼                    ▼
          Chat Transfer        Call Transfer         Escalation
          - Customer Email     - Customer Email      - Customer Email
          - Data Center        - Data Center         - Data Center
          - Ticket ID          - Phone Number        - Ticket ID
          - Query              - Ticket ID           - Query
                               - Query
                                      │
                                      ▼
                        Form submitted → Data posted as
                        comment on Zoho Desk ticket +
                        notification in Cliq channel
```

### Dynamic Form Behavior

The form fields **change based on the selected request type**:

| Request Type | Required Fields | Optional Fields |
|-------------|----------------|-----------------|
| Chat Transfer | Customer Email, Data Center | Ticket ID, Query |
| Call Transfer | Customer Email, Data Center, Phone Number | Ticket ID, Query |
| Clarification | Query | Customer Email, Data Center, Ticket ID |
| Escalation | Customer Email, Query | Ticket ID, Data Center |

## Files

| File | Purpose | Where to Deploy |
|------|---------|----------------|
| `command-handler.dg` | Creates the initial form when `/aid` is typed | Cliq → Commands → Execution Handler |
| `form-change-handler.dg` | Dynamically updates form fields based on selection | Cliq → Commands → Form Change Handler |
| `form-submit-handler.dg` | Processes submission, posts to Desk + Cliq channel | Cliq → Commands → Form Submit Handler |

## Setup

1. In Zoho Cliq Admin, create a new **Slash Command** called `/aid`
2. Paste `command-handler.dg` into the **Execution Handler**
3. Paste `form-change-handler.dg` into the **Form Change Handler**
4. Paste `form-submit-handler.dg` into the **Form Submit Handler**
5. Update the `// CONFIG:` sections with your connection names and channel ID

## Technologies
- Deluge scripting
- Zoho Cliq Command Framework (forms, dynamic selects, change handlers)
- Zoho Desk REST API v1 (ticket comments)
