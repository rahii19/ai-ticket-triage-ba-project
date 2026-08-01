# BRD — AI-Powered Ticket Triage Assistant

## 1. Purpose
The client currently manages all customer support through a shared Gmail inbox (support@...), with no dedicated helpdesk or ticketing software in place. This gap has been building for roughly 6 months, worsening after a spring marketing push increased order volume beyond what the manual process could absorb. Ticket volume normally runs 150–200/day and is manageable at that level, but spikes to 400+ during sales events or carrier shipping delays, at which point the manual, first-come-first-served process breaks down.

## 2. Business Objectives
- Route important/urgent tickets to the right person faster
- Reduce manual agent effort on repetitive, low-complexity questions (e.g., order status, return policy)
- Gain visibility into team performance that doesn't exist today

## 3. Scope

**In scope:**
- Automatic categorization of incoming tickets (order status, returns/refunds, damaged/wrong item, billing, general complaints, product questions, account access)
- Routing tickets to the appropriate person or team based on category
- A priority queue, replacing pure first-come-first-served ordering
- Automated/bot-driven handling of repetitive, low-complexity categories (order status, return policy, shipping timing)
- A reporting dashboard for response times, ticket volume, and resolution rates

**Out of scope:**
- Fully automating sensitive or complex cases (e.g., refund disputes, upset customers) — these remain human-handled
- Redesigning the existing Finance escalation process itself
- Changing current team size or structure (5 agents, for this phase)
- Introducing new support channels — intake remains email and the website contact form

## 4. Stakeholders
- Head of Customer Experience — primary contact, decision authority
- Support Team Lead — manages daily agent operations, key source for detailed requirements
- 5 Support Agents — end users of any new tool
- Finance team member — secondary stakeholder for billing-related escalations

## 5. Assumptions & Constraints

**Assumptions:**
- Team size remains at 5 agents for this phase
- No existing helpdesk software is in place to integrate with — this is a greenfield build
- Ticket category volumes reflect current patterns (order status ~30-35%, returns ~20%, damaged/wrong item ~15%, billing ~10%, complaints ~10%, product questions ~10%, account access ~5%)

**Constraints:**
- Sensitive or complex cases must remain human-handled, not automated
- The existing Finance handoff note (explaining what the customer's already been told) must be preserved
- Agents must retain some ability to self-select tickets rather than fully rigid assignment
- Automated responses need a fast human-override path if a response is going wrong
- FCFS may remain a tiebreaker within the same priority level, but can no longer be the sole ordering rule

## 6. Success Metrics
- Average first-response time, particularly for high-priority tickets
- % of tickets resolved by bot vs. escalated to a human
- Misrouted-ticket rate (tickets needing reassignment after initial routing)
- Ability to sustain service levels during 400+/day spike periods without breakdown
