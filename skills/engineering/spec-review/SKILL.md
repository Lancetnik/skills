---
name: spec-review
description: Independently review a specification against its discussion, clarify decisions, and repair the spec and tickets.
disable-model-invocation: true
---

# Spec review

1. Launch a fresh, isolated subagent with references/reviewer.md as its instructions. Pass the specification and tickets to review (their exact paths or links), plus the current session ID so it can independently retrieve the discussion log. Do not summarize the discussion or select excerpts; start a new subagent each round.
2. Read the report at the path returned by the reviewer. Use its full list of defects to formulate and ask the user a new round of clarifying questions. The main session decides which questions are needed, without discarding reviewer findings; keep unresolved items open.
3. Repair the specification and related tickets according to the user's clarifications, within the authorized editing scope.
4. Repeat from step 1. Finish when the reviewer finds no remaining issues or the user stops the loop; report any unresolved items.
