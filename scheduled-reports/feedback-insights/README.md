# Weekly & Monthly Feedback Insights – Agent Performance Analytics

A scheduled automation that calculates each agent's customer feedback percentage, compares it against performance benchmarks (80%, 85%, 90%), and sends personalized improvement targets via Zoho Cliq. Includes an interactive Feedback Calculator form.

## Problem It Solves
Agents had no visibility into their feedback performance until monthly reviews. "Improve your feedback" was vague and unactionable. Managers spent hours manually compiling feedback reports.

## How It Works

```
Scheduler runs (weekly/monthly)
        │
        ▼
For each agent:
  1. Fetch feedback stats from Desk API (good/bad/okay counts)
  2. Calculate feedback percentage: good / total × 100
  3. Compare against benchmarks:
     │
     ├── Below 80% → "You need X more good feedbacks to hit 80%"
     ├── 80-85%    → "You need X more good feedbacks to hit 85%"
     ├── 85-90%    → "You need X more good feedbacks to hit 90%"
     └── Above 90% → "Great work! Maintain your score!"
  4. Send personalized message via Cliq bot
```

### The Math Behind Target Calculation
```
Given:  total feedbacks = T, good feedbacks = G, target = P%
Need:   how many more good feedbacks (X) to reach P%

Formula: X = (P/100 × T - G) / (1 - P/100)

Example: Agent has 45 total, 35 good (77.8%), target 80%
         X = (0.80 × 45 - 35) / (1 - 0.80)
         X = (36 - 35) / 0.20
         X = 5 more good feedbacks needed
```

## Technologies
- Zoho Desk REST API v1 (Customer Happiness endpoint)
- Zoho Cliq Scheduled Functions + Bot messaging
- Mathematical benchmark calculations
- Interactive Cliq forms (Feedback Calculator)
