# User Stories — AI-Powered Ticket Triage Assistant

Format: `As a [role], I want [goal], so that [benefit]`, with acceptance criteria in Given/When/Then.

## Categorization

**US-1:** As a support agent, I want incoming tickets automatically categorized, so that I don't have to manually read and sort every ticket before working on it.
- Given a new ticket arrives, when the system processes it, then it is assigned one of the 7 defined categories.

**US-2:** As a support agent, I want low-confidence categorizations flagged for manual review, so that tickets aren't silently misfiled.
- Given the system's classification confidence is below the threshold, when it processes the ticket, then it is flagged for manual categorization instead of auto-assigned.

## Routing

**US-3:** As a support agent, I want tickets automatically routed to the right team (e.g., billing tickets to Finance), so that customers reach the right person without manual forwarding.
- Given a ticket is categorized, when routing occurs, then it is sent to the corresponding team/individual for that category.

**US-4:** As a support agent, I want to manually reassign a misrouted ticket, so that errors can be corrected without restarting the process.
- Given a ticket is in the wrong queue, when an agent reassigns it, then the correction is logged.

## Priority Queue

**US-5:** As a Support Team Lead, I want each ticket assigned a priority level (High/Medium/Low) based on category and keywords, so that urgent issues are identifiable at a glance instead of relying on individual agents noticing them.
- Given a ticket's category and content, when the system evaluates it, then a priority level is assigned.

**US-6:** As a support agent, I want my ticket queue ordered by priority first (arrival time only as a tiebreaker), so that urgent tickets never wait behind routine ones.
- Given tickets of different priority levels are in the queue, when the queue is displayed, then higher-priority tickets appear before lower-priority ones, and arrival time only breaks ties within the same level.

**US-7:** As a support agent, I want to be able to pick up any unassigned ticket regardless of priority order, so that I retain flexibility in how I work.
- Given an unassigned ticket exists at any priority level, when an agent selects it, then the agent can claim it.

## Automated Response

**US-8:** As a customer asking about my order status, I want an instant automated response, so that I get an answer immediately instead of waiting in a queue.
- Given my ticket is categorized as "order status," when the system processes it, then it generates an automated response using my order data.

**US-9:** As a customer with a billing dispute or complaint, I want my ticket to go straight to a human, so that a sensitive issue isn't handled by a bot.
- Given my ticket is categorized as "billing" or "complaint," when the system processes it, then no automated response is generated and it routes directly to a human.

**US-10:** As a customer receiving an automated response, I want a one-step way to reach a human, so that I'm not stuck if the bot can't resolve my issue.
- Given I've received an automated response, when I request a human, then my ticket is escalated in one step.

## Human Handoff

**US-11:** As a support agent, I want tickets automatically escalated to me when they're sensitive, low-confidence, or the customer requests a human, so that nothing falls through the cracks of the automation.
- Given any of the three escalation triggers occurs, when the system detects it, then the ticket routes to a human agent queue.

**US-12:** As a Finance team member, I want an auto-populated handoff note summarizing what the customer's already been told, so that I don't have to ask the customer to repeat themselves.
- Given a ticket is escalated to Finance, when the handoff occurs, then a note summarizing prior communication is auto-populated.

## Dashboard

**US-13:** As a Support Team Lead, I want to see average first-response time by priority level, so that I can tell if urgent tickets are actually being handled faster.
- Given tickets have been processed over a time period, when I open the dashboard, then average first-response time is shown broken down by High/Medium/Low priority.

**US-14:** As a Support Team Lead, I want to see the percentage of tickets resolved by automation vs. escalated to humans, so that I can gauge how much manual load is actually being reduced.
- Given tickets have been resolved, when I view the dashboard, then the automation-vs-human resolution split is displayed.

**US-15:** As a Head of Customer Experience, I want to see the misrouted-ticket rate, so that I can tell if the categorization system is actually reliable.
- Given tickets have been reassigned after initial routing, when I view the dashboard, then the misrouted-ticket rate is displayed.

**US-16:** As a Head of Customer Experience, I want to see current ticket volume against historical baseline, so that I can spot spike periods as they're happening, not after the fact.
- Given current and historical ticket volume data, when I view the dashboard, then both are shown together for comparison.
