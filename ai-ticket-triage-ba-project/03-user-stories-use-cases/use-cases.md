# Use Cases — AI-Powered Ticket Triage Assistant

## UC-1: Automated Ticket Categorization and Routing
- **Actors:** System (triggered by incoming ticket); Support Agent (in exception path)
- **Precondition:** A new ticket has arrived via email or web form
- **Main Flow:**
  1. System receives ticket.
  2. System analyzes content and assigns one of 7 categories.
  3. System checks classification confidence.
  4. If confidence is above threshold, system routes ticket to the corresponding team/individual.
  5. Ticket appears in the correct agent's queue with assigned priority.
- **Exception Flow:** At step 3, if confidence is below threshold, ticket is flagged for manual categorization and placed in a review queue instead of being auto-routed.
- **Postcondition:** Ticket is in the correct queue, correctly categorized, with a priority level assigned.

## UC-2: Automated Response to a Repetitive Query
- **Actors:** Customer; System
- **Precondition:** Ticket has been categorized as order status, return policy, or shipping timing
- **Main Flow:**
  1. System identifies the ticket as an automatable category.
  2. System pulls relevant order/account data.
  3. System generates and sends an automated response.
  4. Customer receives the response with a clear option to request a human.
- **Exception Flow:** If the customer selects "talk to a human" at step 4, the ticket is immediately escalated per UC-3.
- **Postcondition:** Customer's query is resolved without agent involvement, or escalated if unsatisfied.

## UC-3: Escalation to Human Agent
- **Actors:** System; Support Agent
- **Precondition:** Ticket is in a non-automatable category, has low classification confidence, or customer has requested a human
- **Main Flow:**
  1. System detects an escalation trigger.
  2. Ticket is routed to a human agent queue at the appropriate priority.
  3. If the ticket involves Finance, system auto-populates a handoff note summarizing prior customer communication.
  4. Agent picks up the ticket and resolves it.
- **Postcondition:** Sensitive or complex ticket is handled by a human, with full context preserved.

## UC-4: Team Lead Reviews Dashboard
- **Actor:** Support Team Lead
- **Precondition:** Tickets have been processed over some time period
- **Main Flow:**
  1. Team Lead opens the dashboard.
  2. System displays average first-response time by priority.
  3. System displays automation-vs-human resolution split.
  4. System displays misrouted-ticket rate.
  5. Team Lead uses this to identify whether the system is meeting its goals or needs adjustment.
- **Postcondition:** Team Lead has actionable visibility into support performance that didn't exist before.
