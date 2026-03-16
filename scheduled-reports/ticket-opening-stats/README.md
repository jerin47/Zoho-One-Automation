# Ticket Opening Stats – Weekly Backlog Snapshot

A scheduled Deluge function that runs every Monday at 4:00 AM and posts a summary of all open premium tickets to Zoho Cliq, broken down by status.

## Problem It Solves
Managers had no quick way to see the ticket backlog at the start of each week. They had to manually check Desk views and count tickets across statuses.

## How It Works
1. Scheduler triggers every Monday at 4:00 AM
2. Fetches tickets from two Desk views: Open Premium + Unassigned Premium
3. Groups tickets by status (Open, Open Unassigned, In Progress, etc.)
4. Calculates totals and formats a summary table
5. Posts to the Stats channel in Cliq

## Technologies
- Zoho Desk REST API v1 (ticket views)
- Zoho Cliq API (scheduled function + channel post)
- Data aggregation and status grouping logic
