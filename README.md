```sh
npx skills@latest add Lancetnik/skills
```

# Agent skills

## User-facing skills

Entry points intended for direct invocation by the user.

[**grilling**](skills/productivity/grilling/SKILL.md) stress-tests plans in small rounds, with context, options, recommendations, and code visuals. Vendored from [futorio/grilling-v2](https://github.com/futorio/grilling-v2) at `1a2a5974d996976b13cf10ea71d848e85214bc4d`; its examples are preserved, and visual guidance uses the shared `show-me` skill. Select both skills during installation. MIT attribution is included in the root [LICENSE](LICENSE).

> Use $grilling to stress-test this plan, three questions per round.

[**pr-review**](skills/engineering/pr-review/SKILL.md) is the entry point for maintainers. Invoke it explicitly to understand why a PR exists, how it changes behavior, and what matters before merging. It calls `review` and can use `show-me` to illustrate the findings. Select `pr-review`, `review`, and `show-me` during installation to use all three together.

> Use $pr-review on PR #3028. Explain the change with an example and tell me what needs fixing before merge.

[**spec-review**](skills/engineering/spec-review/SKILL.md) audits a specification against its originating discussion and project rules. Each invocation uses a fresh reviewer to report defects; the main session asks clarifying questions and resolves every finding by repairing the spec and tickets or explicitly dismissing it with evidence. Invoke it explicitly, including during grilling; invoke it again when you want another review.

> Use $spec-review on docs/spec.md and its implementation tickets against our discussion. Run an independent reviewer, bring the unresolved decisions back here, then update the documents after we agree.

[**repo-tidy**](skills/productivity/repo-tidy/SKILL.md) removes stale worktrees, verified merged local branches, and obsolete `.scratch` files. Invoke it explicitly; use `--dry-run` to preview cleanup without changing files or refs.

> Use $repo-tidy --dry-run to check what can be safely cleaned up.

## Agent-facing skills

Skills intended for agents to use on their own or as part of another skill's workflow.

[**review**](skills/engineering/review/SKILL.md) gives coding agents actionable findings under Spec, Regressions, Bugs, Tests, and Standards. It includes the reviewed commits, code locations, evidence, and separate impact and likelihood ratings for concrete failures.

> Use $review to check this branch against main. The requirements are in docs/spec.md.

If your spec lives in an issue tracker, tell the agent how to fetch the issue. One reviewer checks [requirements and behavior](skills/engineering/review/references/behavior.md). The other checks [tests and coding standards](skills/engineering/review/references/tests-and-standards.md).

## Supporting skills

[**blast-radius**](skills/engineering/blast-radius/SKILL.md) traces what a change could break beyond the diff and runs the affected code to test the assumption that makes the change safe.

> Use $blast-radius on this cache eviction change. Could a request still be using an entry when it gets evicted?

[**show-me**](skills/productivity/show-me/SKILL.md) helps agents illustrate a review finding, a grilling question, or a technical explanation with a focused example or visual. Agents can use it on their own, and other skills can refer to it by name.

## Skill dependencies

Read left to right: entry point, called skill, then deeper calls. Shared skills appear once.

```mermaid
flowchart LR
    subgraph entry[Entry points]
        user([User])
        agent([Agent])
    end
    subgraph workflows[Workflows]
        pr[pr-review]
        grilling[grilling]
        spec[spec-review]
        tidy[repo-tidy]
    end
    subgraph reviewing[Review]
        review[review]
    end
    subgraph supporting[Supporting skills]
        blast[blast-radius]
        show[show-me]
    end

    user --> pr
    user --> grilling
    user --> spec
    user --> tidy
    agent --> review
    pr --> review
    review -.->|when installed| blast
    pr -.->|optional visuals| show
    grilling -.->|when drawing visuals| show
```

`pr-review` requires `review`. Its behavior reviewer invokes `blast-radius` on every review when installed. `pr-review` optionally uses `show-me` for explanations; `grilling` uses it when drawing visuals. Agents can also invoke supporting skills directly.

`review` and `spec-review` delegate to subagents using their own bundled reference files; these are not additional skills to install.

## License

The [root LICENSE](LICENSE) contains the MIT terms and third-party attributions.

Include that file when redistributing an individual skill.
