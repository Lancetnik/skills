---
name: pr-review
description: "Explain what a pull request changes, why it matters, and what the code review found."
disable-model-invocation: true
---

# PR review

Invoke the installed `review` skill once with the user's PR or Git reference, requirements, and any stated focus. In a file-based agent, open the installed `review/SKILL.md` and execute its workflow. Use its completed report as the source for the explanation. If `review` is missing, tell the user which skill to install. If the review stops early or cannot assess part of the change, carry that limitation into the answer.

## Explain the change

Write in the user's language for a maintainer coming to the PR fresh. Open with the problem the author wanted to solve and what changes for a caller. Explain the implementation by following one representative input, request, or operation before and after the change. For an internal refactor, explain which responsibility moves and what behavior callers should still see. Keep any uncertainty about the author's goal explicit.

## Explain the review

Give the merge verdict and its main reason near the top. Lead with the finding that most affects the decision. For each material issue, explain who encounters it, under what condition, what happens, and what would resolve it. Translate the agent's impact and likelihood ratings into concrete consequences and frequency, retaining any uncertainty.

Use the installed `show-me` skill if available when one of these visuals helps explain the change or a finding.

- Show a changed decision or edge case with pseudocode. Use a focused before/after diff when the surrounding code helps the reader see what changed.
- Trace a changed execution order with a call tree. Use Mermaid to show interactions, data flow, or state transitions.
- Show a shift in file responsibilities with a shallow file tree or a change in UI hierarchy with a component tree.
- Use a focused HTML artifact when a finding depends on UI layout or a visual comparison of UI states.

Use the reviewed revision or a recorded reproduction for factual examples. Label illustrative examples and inferred outcomes. Link to the changed line or test when the reader needs it to verify or act on a finding. Cite a shared location once.

When recommending a test, give the maintainer a minimal `input → expected observable result` for each case the test must distinguish. Keep any setup that changes the expectation. If a mutation exposed the gap, say which wrong result the existing tests accepted. If the expected behavior still needs a maintainer decision, state the open question.

Group related findings under descriptive headings. Keep minor observations short and omit empty sections. Account for every finding from `review`, preserving distinct scenarios even when they share a cause. Close with the checks that support the verdict, remaining evidence gaps, and any decision the maintainer needs to make. When a result depends on a version or test selection, name the version tested and any relevant exclusions alongside the result. For a clean review, say what was verified and why it supports merging.
