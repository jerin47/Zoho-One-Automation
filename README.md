# 🛠️ Zoho Automation Toolkit

A collection of **8 production-tested Deluge scripts and automation patterns** for the Zoho One ecosystem, built to streamline premium support operations across Zoho Desk, Cliq, Flow, and Sheets.

These automations are actively used by a team of 18+ support agents handling enterprise-tier customers.

---

## 📋 What's Inside

| # | Automation | Products | Description |
|---|-----------|----------|-------------|
| 1 | [/aid Command System](cliq-commands/aid-command/) | Cliq + Desk | Dynamic form-based support request tool with auto-ticket logging |
| 2 | [Channel Bot Reminder](cliq-commands/channel-bot/) | Cliq | Message moderation bot ensuring structured request format |
| 3 | [SLA Breach Alert](desk-automations/sla-breach-alert/) | Desk + Mail + Flow + Cliq | Multi-product pipeline for real-time SLA violation detection |
| 4 | [Ticket Move Blueprint](desk-automations/ticket-move-blueprint/) | Desk + Sheets | Automated cross-department ticket transfer with audit logging |
| 5 | [Feedback Notifier](desk-automations/feedback-notifier/) | Desk + Cliq | Real-time sentiment-based customer feedback alerts |
| 6 | [Ticket Opening Stats](scheduled-reports/ticket-opening-stats/) | Desk + Cliq | Weekly Monday snapshot of open ticket backlog |
| 7 | [Ticket Closing Stats](scheduled-reports/ticket-closing-stats/) | Desk + Cliq | Day/night shift handover reports (6 AM / 6 PM) |
| 8 | [Feedback Insights](scheduled-reports/feedback-insights/) | Desk + Cliq | Weekly/monthly personalized agent performance analytics |

---

## 🏗️ Architecture Overview

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Zoho Desk   │───▶│  Zoho Flow    │───▶│  Zoho Cliq   │
│  (Tickets)   │    │  (Triggers)   │    │  (Alerts)    │
└──────┬───────┘    └──────────────┘    └──────┬───────┘
       │                                        │
       │         ┌──────────────┐              │
       └────────▶│  Zoho Sheets  │◀─────────────┘
                 │  (Audit Logs) │
                 └──────────────┘
```

**Data flows:**
- **Desk → Cliq**: Real-time alerts for SLA breaches, feedback, ticket stats
- **Cliq → Desk**: /aid command posts structured comments back to tickets
- **Desk → Sheets**: Blueprint transitions log transfer details for auditing
- **Mail → Flow → Cliq**: SLA breach emails trigger automated escalation pipeline

---

## 🔧 Technologies

- **Scripting**: Deluge (Zoho's proprietary scripting language)
- **APIs**: Zoho Desk REST API v1, Zoho Cliq API v2
- **Orchestration**: Zoho Flow (iPaaS), Zoho Desk Blueprints
- **Reporting**: Zoho Sheets (audit logging)
- **Patterns**: Scheduled functions, event-driven bots, dynamic forms, webhook integrations

---

## ⚙️ Setup Guide

### Prerequisites
- Zoho One or individual subscriptions to Desk, Cliq, Flow, and Sheets
- API connections configured in Zoho (Settings → Connections)
- Admin access to create Cliq commands and Desk Blueprints

### Connection Setup

Each script uses named connections to authenticate API calls. You'll need to create these connections in your Zoho account:

| Connection Name | Service | Scopes Required |
|----------------|---------|-----------------|
| `desk_connection` | Zoho Desk | `Desk.tickets.ALL`, `Desk.contacts.READ`, `Desk.settings.READ` |
| `cliq_connection` | Zoho Cliq | `Cliq.Channels.ALL`, `Cliq.Bots.ALL` |
| `sheet_connection` | Zoho Sheet | `Sheet.content.ALL` |

> **Note**: Connection names in the code are placeholders. Replace them with your actual connection names.

### Deploying a Script

1. Open the relevant `.dg` file from this repo
2. In Zoho, navigate to the appropriate setup area:
   - **Cliq Commands**: Cliq Admin → Commands → Create
   - **Desk Functions**: Desk Setup → Automation → Custom Functions
   - **Scheduled Functions**: Cliq Admin → Scheduled Functions
   - **Blueprint Transitions**: Desk Setup → Blueprints → During Transition
3. Paste the Deluge code
4. Update connection names and configuration variables (marked with `// CONFIG:` comments)
5. Test in a sandbox/dev environment before production

---

## 📁 Repository Structure

```
zoho-automation-toolkit/
├── README.md
├── LICENSE
├── cliq-commands/
│   ├── aid-command/           → Dynamic support request tool
│   │   ├── README.md
│   │   ├── command-handler.dg
│   │   ├── form-change-handler.dg
│   │   └── form-submit-handler.dg
│   └── channel-bot/           → Message moderation bot
│       ├── README.md
│       └── participation-reminder.dg
├── desk-automations/
│   ├── sla-breach-alert/      → SLA violation pipeline
│   │   ├── README.md
│   │   └── sla-escalation.dg
│   ├── ticket-move-blueprint/ → Cross-department transfers
│   │   ├── README.md
│   │   └── move-transition.dg
│   └── feedback-notifier/     → Sentiment-based alerts
│       ├── README.md
│       └── feedback-alert.dg
├── scheduled-reports/
│   ├── ticket-opening-stats/  → Weekly backlog snapshot
│   │   ├── README.md
│   │   └── opening-stats.dg
│   ├── ticket-closing-stats/  → Shift handover reports
│   │   ├── README.md
│   │   └── closing-stats.dg
│   └── feedback-insights/     → Agent performance analytics
│       ├── README.md
│       └── weekly-monthly-feedback.dg
└── docs/
    └── setup-guide.md
```

---

## 👤 Author

**Jerin Joel** — Premium Product Support Engineer at Zoho  
Building internal tools and automation systems across the Zoho One ecosystem.

- [LinkedIn](https://www.linkedin.com/in/jerin-joel-bb58a9195/)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

> **Disclaimer**: This toolkit contains generalized patterns inspired by production systems. All identifying information (emails, ticket IDs, internal channel names) has been replaced with placeholders. These scripts are provided as-is for educational and reference purposes.
