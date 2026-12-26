# Architecture
```mermaid
flowchart LR
Input[Native input] --> State[Actual control state]
State --> Form[ElementInternals form value]
State --> Choreography[Original ink movement]
Choreography --> Settle[Rest state]
State --> Event[Application event]
```
Each ES module embeds its own artwork, CSS and implementation. The gallery imports only the current page of modules. No external runtime resources; optional Web Audio contact effects are generated locally after opt-in.
