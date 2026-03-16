# SLA Breach Alert – Ticket Escalation

A multi-product automation pipeline that detects SLA violations in Zoho Desk and sends real-time alerts to available agents via Zoho Cliq, ensuring immediate action on overdue tickets.

## Problem It Solves
When a ticket breaches its 3-hour SLA, the only notification was an email to the manager — easily missed among dozens of daily emails. Overdue tickets were being discovered hours late.

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Zoho Desk   │────▶│  Zoho Mail   │────▶│  Zoho Flow   │────▶│  Zoho Cliq   │
│  SLA Breach  │     │  Email Filter │     │  Trigger +   │     │  Alert with  │
│  (3hr limit) │     │  → SLA Folder │     │  Parse ID    │     │  @available  │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
                                                │
                                                ▼
                                          Deluge Function
                                          fetches ticket
                                          details from
                                          Desk API
```

**4 Zoho products orchestrated**: Desk → Mail → Flow → Cliq

## How It Works
1. Ticket SLA of 3 hours is breached in Zoho Desk
2. Desk sends an SLA notification email to the manager's mailbox
3. A mail filter routes SLA emails into a dedicated folder
4. Zoho Flow triggers on new email in that folder
5. Flow parses the email subject to extract the Ticket ID
6. A Deluge function is called that:
   - Fetches ticket details from Desk API (ticket number, customer email, service name)
   - Looks up the assigned agent (or marks as "Unassigned")
   - Formats a rich card message with ticket details
7. Alert is posted to the Agents Availability channel in Cliq, tagging `@available`

## Setup
1. **Zoho Desk**: Configure SLA rules with email notification to manager
2. **Zoho Mail**: Create a filter that routes SLA breach emails to a dedicated folder
3. **Zoho Flow**: Create a flow triggered by new email in the SLA folder, calling the Deluge function
4. **Zoho Cliq**: Ensure the bot and channel exist

## Technologies
- Zoho Desk REST API v1 (tickets, agents)
- Zoho Flow (email trigger → function call)
- Zoho Cliq API v2 (channel messages with rich cards)
- Zoho Mail (email filtering)
