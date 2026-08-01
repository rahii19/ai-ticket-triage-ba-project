# Current Process — Manual Ticket Handling

```mermaid
flowchart TD
    A[Customer submits request<br/>Email or website form] --> B[Lands in shared inbox<br/>No dedicated ticketing tool]
    B --> C{Billing-related<br/>ticket?}
    C -->|Yes| D[Forward to Finance<br/>with handoff note]
    C -->|No| E[Agent resolves it<br/>Non-billing categories]
    D --> F[Agent responds to customer<br/>No shared visibility today]
    E --> F
```

**Notes:**
- Ticket pickup is first-come-first-served; experienced agents informally scan for urgent keywords, but this is inconsistent and undocumented.
- No system of record exists, so occasionally two agents unknowingly respond to the same ticket.
- No aggregated reporting exists — issues are only discovered anecdotally.
