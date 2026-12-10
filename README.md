```sh
npx skills@latest add Lancetnik/skills
```

# Agent skills

## User-facing skills

[**grilling-v2**](skills/productivity/grilling-v2/SKILL.md) stress-tests plans in small rounds, with context, options, recommendations, and code visuals. Vendored from [futorio/grilling-v2](https://github.com/futorio/grilling-v2) at `1a2a5974d996976b13cf10ea71d848e85214bc4d`; its examples and references are preserved in the skill directory; MIT attribution is included in the root [LICENSE](LICENSE).

> Use $grilling-v2 to stress-test this plan, three questions per round.

[**pr-review**](skills/pr-review/SKILL.md) is the entry point for maintainers. Invoke it explicitly to understand why a PR exists, how it changes behavior, and what matters before merging. It calls `review` and can use `show-me` to illustrate the findings. Select `pr-review`, `review`, and `show-me` during installation to use all three together.

> Use $pr-review on PR #3028. Explain the change with an example and tell me what needs fixing before merge.

## Agent-facing skills

[**review**](skills/review/SKILL.md) gives coding agents actionable findings under Spec, Regressions, Bugs, Tests, and Standards. It includes the reviewed commits, code locations, evidence, and separate impact and likelihood ratings for concrete failures.

> Use $review to check this branch against main. The requirements are in docs/spec.md.

If your spec lives in an issue tracker, tell the agent how to fetch the issue. One reviewer checks [requirements and behavior](skills/review/references/behavior.md). The other checks [tests and coding standards](skills/review/references/tests-and-standards.md).

[**spec-review**](skills/engineering/spec-review/SKILL.md) audits a specification against its originating discussion and project rules. A fresh, read-only subagent finds decision drift, unapproved choices, ambiguities, and conflicts. The main session resolves questions with the user, repairs the spec and related tickets, and requests a closure review. It can be invoked directly or as a checkpoint during grilling.

> Use $spec-review on docs/spec.md and its implementation tickets against our discussion. Run an independent reviewer, bring the unresolved questions back here, then update the documents after we agree.

## Supporting skills

[**blast-radius**](skills/blast-radius/SKILL.md) traces what a change could break beyond the diff and runs the affected code to test the assumption that makes the change safe.

To check a change for downstream regressions, invoke `blast-radius` explicitly.

> Use $blast-radius on this cache eviction change. Could a request still be using an entry when it gets evicted?

The original workflow refers to the separate pstack skills `arena` for multi-model analysis and `unslop` for editing the report.

[**show-me**](skills/show-me/SKILL.md) helps agents illustrate a review finding, a grilling question, or a technical explanation with a focused example or visual. Agents can use it on their own, and other skills can refer to it by name.

## License

The [root LICENSE](LICENSE) contains the MIT terms and third-party attributions.

Include that file when redistributing an individual skill.
