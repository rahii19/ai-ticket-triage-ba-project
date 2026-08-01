# Proposed Process — AI-Assisted Ticket Handling

```mermaid
flowchart TD
    A[Customer submits request<br/>Email or website form] --> B[Auto-categorize & prioritize<br/>7 categories, priority assigned]
    B --> C{Automatable<br/>category?}
    C -->|Yes| D[Bot sends response<br/>One-step human handoff]
    C -->|No| E[Human agent responds<br/>Sensitive or complex]
    D --> F[Ticket resolved & logged<br/>Feeds the performance dashboard]
    E --> F
    F --> G[Performance dashboard<br/>Response time, automation rate, misroutes]
```

**Notes:**
- Low-confidence classifications also route to a human, even if the category would normally be automatable.
- The Finance handoff note is preserved and auto-populated on escalation.
- Agents retain the ability to self-select any unassigned ticket.
