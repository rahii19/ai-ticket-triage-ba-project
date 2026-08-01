# Wireframes — AI-Powered Ticket Triage Assistant

Two screens were designed, covering the two primary user roles identified in the user stories.

## Screen 1: Agent Ticket Queue + AI-Suggested Reply
- **Left panel:** Ticket queue sorted by priority (High/Medium/Low badges), showing category tag and a short message snippet per ticket. Covers US-5, US-6, US-7.
- **Right panel:** Selected ticket detail. For automatable categories (e.g., order status), shows an AI-suggested reply with Send / Edit first / Escalate to human actions. For non-automatable categories (e.g., billing), shows a direct-to-human routing note instead of an AI suggestion, with an option to assign or forward. Covers US-8, US-9, US-10.

## Screen 2: Support Team Lead Dashboard
- **Metric cards (top row):** Avg response time (high priority), avg response time (overall), automated resolution rate, misrouted-ticket rate. Covers US-13, US-14, US-15.
- **Ticket volume chart:** Daily volume for the past 7 days against a baseline reference line, with spike days flagged. Covers US-16.
- **Resolution split:** Bot-resolved vs. human-resolved percentage breakdown. Covers US-14.

*Screenshots of both screens (as rendered during design review) should be added to the `screens/` folder as `agent-queue.png` and `team-lead-dashboard.png`.*
