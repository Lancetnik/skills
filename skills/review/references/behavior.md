# Behavior review

Check whether `blast-radius` is installed. If it is, invoke it on the pinned diff as part of every behavior review. In agents that load skills from files, open the installed `blast-radius/SKILL.md` and follow its instructions. Tell the coordinator which downstream assumption you checked, what evidence you found, and what remains unverified. If the skill is absent, continue with the checks below.

## Spec

Establish the intended outcome from the PR description, issue, or spec. Look for issue references in the commit messages and use the project's tracker instructions to retrieve them. Check any spec path supplied by the user and matching documents under `docs/`, `specs/`, or `.scratch/`. If only the PR goal is available, assess the change against that goal. If the goal is still unclear, tell the coordinating agent what to ask the user for. Mark the section unassessed if no goal or spec is available.

Compare the delivered change with each applicable acceptance criterion. Look for missing or partial requirements, an approach that falls short of the stated goal, and unrelated changes in scope. For each gap, cite the requirement and show what the diff delivers or where the required behavior is missing. Return the source of the goal so the coordinating agent can use it in the report header.

When the goal changes a shared contract, follow it beyond the files named in the spec or diff. Trace a representative input through other supported implementations, consumers, and their contract tests. For example, a promise about Kafka publication may apply to both single-message and batch publishers even if the spec names only one. Report an omitted path when you can connect it to the stated goal and show the missing behavior with code or a focused test. If applicability is unclear, surface the scope question.

## Regressions

Identify previously working behavior the change unintentionally breaks. Follow affected callers, existing input shapes, and supported configurations across the merge base and head. Check whether the spec explicitly calls for the behavior change.

For each regression, give the same input or caller at both revisions and describe the two outcomes. Support the comparison with source lines or a focused reproduction. If compatibility depends on a particular version, setting, or stored value, name that condition.

## Bugs

Trace newly introduced behavior from its entry point to its observable result. Use the feature's contract to determine what should happen. Check branches and interactions where the implementation could produce a different result, including supported configurations when they affect that path.

For each defect, identify the triggering input or sequence, the expected result, the actual result, and the changed code that causes it. Cite the contract when available. A short reproduction or a concrete trace through the code should explain how the failure occurs.

For a new fallback, trace one error it intercepts through to the caller. Report a defect if the contract requires that error to surface and the caller instead sees success, stale data, or a misleading default.
