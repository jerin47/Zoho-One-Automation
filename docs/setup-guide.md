# Setup Guide

## Prerequisites

- **Zoho One** or individual subscriptions to Zoho Desk, Cliq, Flow, and Sheets
- **Admin access** to Zoho Cliq (for creating commands and scheduled functions)
- **Admin access** to Zoho Desk (for creating custom functions and blueprints)
- **API Connections** configured in Zoho settings

## Step 1: Create API Connections

Each automation uses named connections to authenticate API calls. Create these in your Zoho account:

### Zoho Desk Connection
1. Go to **Zoho Desk → Setup → Developer Space → Connections**
2. Create a new connection to **Zoho OAuth**
3. Scopes needed: `Desk.tickets.ALL`, `Desk.contacts.READ`, `Desk.settings.READ`, `Desk.basic.READ`
4. Note the connection name — replace `your_desk_connection` in all scripts

### Zoho Cliq Connection
1. Go to **Zoho Cliq → Admin → Connections**
2. Create a connection with scopes: `Cliq.Channels.ALL`, `Cliq.Bots.ALL`, `Cliq.Chat.ALL`
3. Note the connection name — replace `your_cliq_connection` in all scripts

### Zoho Sheet Connection (for Ticket Move automation)
1. Create a connection to Zoho Sheet with scope: `ZohoSheet.dataAPI.ALL`
2. Note the connection name — replace `your_sheet_connection`

## Step 2: Get Your Desk View IDs

The ticket stats automations use Desk View IDs to fetch filtered ticket lists.

1. In Zoho Desk, open the view you want to use (e.g., "Open Premium Tickets")
2. Look at the URL — it contains the view ID: `desk.zoho.com/support/.../ShowHomePage.do#Views/.../{VIEW_ID}`
3. Replace `OPEN_PREMIUM_VIEW` and `UNASSIGNED_PREMIUM_VIEW` in the stats scripts

## Step 3: Deploy Automations

### Cliq Commands (/aid)
1. Go to **Zoho Cliq → Admin → Bots & Tools → Slash Commands**
2. Create a new command: `/aid`
3. Paste code from `command-handler.dg` into **Execution Handler**
4. Paste code from `form-change-handler.dg` into **Form Change Handler**
5. Create a function named `support_request_form` with code from `form-submit-handler.dg`

### Cliq Message Handler (Channel Bot)
1. Go to the target channel → **Settings → Message Handler**
2. Paste code from `participation-reminder.dg`
3. Update the `teamEmails` list with your team's email addresses

### Desk Custom Functions (Feedback Notifier, SLA Breach)
1. Go to **Zoho Desk → Setup → Automation → Custom Functions**
2. Create new functions and paste the respective `.dg` code
3. Set triggers (e.g., on ticket feedback event, or called by Zoho Flow)

### Desk Blueprints (Ticket Move)
1. Go to **Zoho Desk → Setup → Blueprints**
2. Create or edit a blueprint with a transition that includes the "Move To" custom field
3. Add the `move-transition.dg` code as a **During Transition** function

### Scheduled Functions (Stats, Feedback Insights)
1. Go to **Zoho Cliq → Admin → Scheduled Functions**
2. Create scheduled functions for each report:
   - `opening-stats.dg` → Weekly, Monday 4:00 AM
   - `closing-stats.dg` → Daily, 6:00 PM AND 6:00 AM
   - `weekly-monthly-feedback.dg` → Weekly Friday 5:00 PM AND Monthly last day

## Step 4: Testing

1. **Always test in a sandbox** or with test tickets first
2. For Cliq commands, test in a private channel before deploying to the team channel
3. For scheduled functions, run them manually once to verify output
4. Check Zoho logs for any connection or permission errors

## Common Issues

| Issue | Solution |
|-------|----------|
| Connection error | Verify the connection name matches exactly and scopes are sufficient |
| "Permission denied" | Ensure the connection has the right OAuth scopes |
| Empty response from Desk API | Check that the view ID is correct and contains tickets |
| Bot not posting to channel | Verify the bot has access to the channel and the channel name is exact |
| Scheduled function not triggering | Check the schedule configuration and timezone settings |

## Customization

All scripts contain `// CONFIG:` comments marking values you need to update:
- Connection names
- Channel names
- View IDs
- Email lists
- Custom field names

Search for `CONFIG` in any `.dg` file to find all configurable values.
