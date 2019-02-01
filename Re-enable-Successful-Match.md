1. Via the console, find the match: `m = ClientOpportunityMatch.find(1234)`
2. `m.update(closed: false, active: true)`
3. `m.current_decision.update(status: nil)` to back it up to the step prior to completion
4.  `m.current_decision.update(status: :pending)` to un-complete the current step.