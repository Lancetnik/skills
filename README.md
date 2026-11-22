# Agent skills

[**pr-review**](skills/pr-review/SKILL.md) is the entry point for maintainers. Invoke it explicitly to understand why a PR exists, how it changes behavior, and what matters before merging. It calls `review` and presents the findings with focused examples.

[**review**](skills/review/SKILL.md) gives coding agents actionable findings under Spec, Regressions, Bugs, Tests, and Standards. It includes the reviewed commits, code locations, evidence, and separate impact and likelihood ratings for concrete failures.

[**blast-radius**](skills/blast-radius/SKILL.md) traces what a change could break beyond the diff and runs the affected code to test the assumption that makes the change safe.

## Installation

Run these commands from your project's root directory and select your coding agent when prompted.

For maintainer-facing PR reviews, install `pr-review` with its required `review` skill.

```sh
npx skills add Lancetnik/skills --skill pr-review --skill review
```

For agent-to-agent reviews, install `review` on its own.

```sh
npx skills add Lancetnik/skills --skill review
```

To include downstream impact analysis, install `blast-radius` as well.

```sh
npx skills add Lancetnik/skills --skill blast-radius
```

## Usage

For a maintainer reading a PR:

> Use $pr-review on PR #3028. Explain the change with an example and tell me what needs fixing before merge.

For an agent reviewing another agent's branch:

> Use $review to check this branch against main. The requirements are in docs/spec.md.

If your spec lives in an issue tracker, tell the agent how to fetch the issue. One reviewer checks [requirements and behavior](skills/review/references/behavior.md). The other checks [tests and coding standards](skills/review/references/tests-and-standards.md).

To check a change for downstream regressions, invoke `blast-radius` explicitly.

> Use $blast-radius on this cache eviction change. Could a request still be using an entry when it gets evicted?

The original workflow refers to the separate pstack skills `arena` for multi-model analysis and `unslop` for editing the report.

## License

The [root LICENSE](LICENSE) contains the MIT terms and third-party attributions.

Include that file when redistributing an individual skill.
