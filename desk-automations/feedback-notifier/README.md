# Feedback Notifier – Real-Time Sentiment Alerts

Monitors customer feedback on Zoho Desk tickets in real-time, analyzes sentiment (positive/neutral/negative), and sends instant alerts to the relevant agent and managers via Zoho Cliq.

## Problem It Solves
Customer feedback was only visible inside individual tickets. Agents didn't know about negative feedback until managers reviewed it days later. Positive feedback went unrecognized.

## How It Works
1. Customer submits feedback on a support ticket
2. Automation reads the ticket and identifies the assigned agent
3. Analyzes feedback sentiment based on content patterns
4. Formats a rich message with: Ticket ID, Customer Email, Agent Name, Feedback Comment, Direct Ticket Link
5. Sends alert to the agent and managers in Zoho Cliq

## Technologies
- Zoho Desk REST API v1 (tickets, threads, agents)
- Zoho Cliq API v2 (direct messages + channel posts)
- Sentiment pattern matching
