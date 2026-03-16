# Ticket Closing Stats – Day & Night Shift Handover

A scheduled Deluge function that posts open ticket statistics at the end of each shift (6 PM for day shift, 6 AM for night shift), ensuring smooth handovers with clear visibility into pending workload.

## Problem It Solves
Shift leads had no automated way to see pending ticket counts at handover time. Night shift agents inherited unknown backlogs, and day shift managers couldn't review overnight progress without manually checking Desk.

## How It Works
1. Scheduler triggers at 6:00 PM (day shift end) and 6:00 AM (night shift end)
2. Fetches tickets from Open Premium and Unassigned Premium views
3. Groups by status and counts totals
4. Posts formatted summary to the Stats channel in Cliq

## Technologies
- Zoho Desk REST API v1 (ticket views)
- Zoho Cliq Scheduled Functions
- Data aggregation logic
