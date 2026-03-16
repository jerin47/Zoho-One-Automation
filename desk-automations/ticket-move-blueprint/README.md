# Ticket Move Blueprint – Cross-Department Transfer with Audit Logging

A Zoho Desk Blueprint transition that automates ticket transfers between departments with tagging, commenting, and audit logging to Zoho Sheets.

## Problem It Solves
Moving premium tickets across departments was a manual 5-step process: tag the ticket, add a comment, move it, notify the team, and log it somewhere. Agents sometimes forgot steps, and there was no audit trail.

## How It Works
1. Agent initiates the Blueprint transition and selects the target department
2. Script tags the ticket as premium (`z1ps`)
3. Adds a formatted comment notifying the receiving department
4. Moves the ticket to the selected department via Desk API
5. Logs transfer details (ticket ID, agent, department, timestamp) to Zoho Sheets

## Setup
1. In Zoho Desk, create a Blueprint with a transition that includes a custom field "Move To Channel"
2. Add this script as a **During Transition** function
3. Create a Zoho Sheet called "Ticket Transfer Log" with columns: Ticket Number, Agent, Department, Timestamp
4. Update connection names and Sheet ID in the code

## Technologies
- Zoho Desk Blueprints & Transitions
- Zoho Desk REST API v1 (tickets, departments, tags, comments)
- Zoho Sheets API (audit logging)
