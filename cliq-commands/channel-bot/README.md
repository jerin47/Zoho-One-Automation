# Channel Bot – Participation Reminder

A Zoho Cliq message handler that enforces structured communication in the support channel by reminding team members to use the `/aid` command for raising requests.

## Problem It Solves
Team members were posting free-form messages in the support channel instead of using the `/aid` command. This meant requests weren't being tracked, categorized, or logged to tickets.

## How It Works

```
Message posted in channel
        │
        ▼
  Is sender a team member?  ──── No ───▶ Check message format
        │                                      │
       Yes                              Does it match /aid
        │                              or known templates?
        ▼                                      │
  Ignore (team members                   No ───▶ Bot replies:
  can post freely)                              "@user Please use /aid"
```

## Setup
1. Deploy as a **Message Handler** on your Cliq channel
2. Update the `teamEmails` list with your team's email addresses
3. Update the channel name in the configuration

## Technologies
- Zoho Cliq Message Handler API
- Pattern matching for message validation
