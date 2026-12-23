# Contributing to AgentSkillsPro projects

Thanks for your interest in contributing. This guide applies to every AgentSkillsPro repository that doesn't have its own CONTRIBUTING.md. Where a repository has its own guide, follow that one first.

AgentSkillsPro lints, security-scans and evaluates Agent Skills (`SKILL.md`). The public projects are:

- **Tools:** [asp](https://github.com/agentskillspro/asp), [pruf](https://github.com/agentskillspro/pruf), [kungfu](https://github.com/agentskillspro/kungfu), [serum](https://github.com/agentskillspro/serum), [skillterm](https://github.com/agentskillspro/skillterm), [skillsdbg](https://github.com/agentskillspro/skillsdbg), [skillsarena](https://github.com/agentskillspro/skillsarena), [blogus](https://github.com/agentskillspro/blogus) and [promptel](https://github.com/agentskillspro/promptel).
- **Registries:** [pruf-registry](https://github.com/agentskillspro/pruf-registry), [skillterm-registry](https://github.com/agentskillspro/skillterm-registry), [kungfu-registry](https://github.com/agentskillspro/kungfu-registry) and [serum-registry](https://github.com/agentskillspro/serum-registry).

## The easiest way to start: add a skill or a test battery

You don't need to know Rust. Each registry takes contributions that are a single file:

| Registry | What you add | Guide |
|---|---|---|
| [skillterm-registry](https://github.com/agentskillspro/skillterm-registry) | A `SKILL.md` that teaches agents a CLI (for example `duckdb` or `helm`) | [Add a skill](https://github.com/agentskillspro/skillterm-registry/blob/main/CONTRIBUTING.md#add-a-skill) |
| [pruf-registry](https://github.com/agentskillspro/pruf-registry) | A general-purpose skill, checked by pruf | [Add a skill](https://github.com/agentskillspro/pruf-registry/blob/main/CONTRIBUTING.md#add-a-skill) |
| [serum-registry](https://github.com/agentskillspro/serum-registry) | A behavioural test battery for a domain (JSON) | [Add a test battery](https://github.com/agentskillspro/serum-registry/blob/main/CONTRIBUTING.md#add-a-test-battery) |
| [kungfu-registry](https://github.com/agentskillspro/kungfu-registry) | A skill that passes kungfu's security scan | [Add a skill](https://github.com/agentskillspro/kungfu-registry/blob/main/CONTRIBUTING.md#add-a-skill) |

Skills and batteries we'd especially like are filed as issues labelled `skill-request`.

## Picking an issue

All open work is on the [AgentSkillsPro roadmap board](https://github.com/orgs/agentskillspro/projects/1). Each item has a Priority (P0 is most urgent) and a Size:

- **S**: under two hours
- **M**: about a day
- **L**: several days

Look for these labels:

| label | meaning |
|---|---|
| `good first issue` | Small, well-defined, good for a first contribution. |
| `help wanted` | Maintainers would welcome a contribution. |
| `agent-ready` | Scoped with file pointers and acceptance criteria, so it suits a coding agent (and people who like a clear brief). |
| `integration` | Connects a project to another of our projects or to an outside tool. A good second issue once you know one codebase. |
| `skill-request` | A skill or test battery we'd like someone to write. |
| `research` | An open research question. See [RESEARCH.md](RESEARCH.md). |

Issues without `help wanted` usually need a maintainer decision or access to release credentials. You're welcome to comment on them, but please check before starting a PR.

Quick links: [all good first issues](https://github.com/search?q=org%3Aagentskillspro+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues) · [help wanted](https://github.com/search?q=org%3Aagentskillspro+is%3Aissue+is%3Aopen+label%3A%22help+wanted%22&type=issues) · [agent-ready](https://github.com/search?q=org%3Aagentskillspro+is%3Aissue+is%3Aopen+label%3Aagent-ready&type=issues) · [integration](https://github.com/search?q=org%3Aagentskillspro+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues). Not sure which project to start with? [Pick a track](https://github.com/agentskillspro) on the organisation page.

## Claiming an issue

Comment on the issue to say you're working on it, so two people don't do the same work. If you stop, say so in a comment. If a claimed issue has had no activity for two weeks, it's fine to ask whether you can pick it up.

## Making a change

1. Fork the repository and create a branch from the default branch, named after the issue, for example `fix/42-npm-shim`.
2. Keep the change focused on one issue. Small PRs get reviewed faster.
3. Run the project's build, test, lint and format commands before you push. Each repository's AGENTS.md lists them, and they match what CI runs.
4. Add or update tests for behaviour you change.
5. Open a pull request that links the issue (`Fixes #42`) and says how you tested it. CI must pass before merge.

Commit messages should say what changed and why, in plain English. If you used a coding agent, that's fine: you're responsible for understanding and standing behind every line in the PR.

## What you get

Every PR gets a review from a maintainer, and contributors are credited in the release notes. Research contributions are credited as described in [RESEARCH.md](RESEARCH.md).

## Credit

- **Contributor wall.** People whose work has landed in our public repositories appear on the contributor wall on the [agentskillspro profile](https://github.com/agentskillspro). It is refreshed every Monday.
- **Talent hub.** Once a pull request of yours is merged in a public agentskillspro repository, you can add a page to [agentskillspro/talent](https://github.com/agentskillspro/talent) that links your merged work. See [how to join](https://github.com/agentskillspro/talent/blob/main/JOINING.md).
- **Making it count.** [Standing out as a contributor](STANDING-OUT.md) has tips on making your work easy to find, on CVs and on writing about what you built.

## Design questions and ideas

If an issue needs a design choice, or you want to propose something new, start a thread in the project's Discussions under **Ideas** before writing a lot of code. Open questions that are already being discussed are posted there as RFCs.

## Questions

Ask in the project's Discussions under **Q&A**. There are no silly questions.

## Mentorship

AgentSkillsPro runs a voluntary [Open Source Mentorship Programme](https://github.com/agentskillspro/.github/discussions/2): review, help scoping work, and credit for people who want to grow by contributing. To join, introduce yourself in [Mentorship: introduce yourself](https://github.com/agentskillspro/.github/discussions/1), or open a PR on a `good first issue` and mention that you'd like mentorship. See also the [call for contributors](https://github.com/agentskillspro/.github/discussions/3).

## Becoming a member

Invitations to the organisation's **Contributors** team are considered once someone has **at least four merged pull requests** here and has helped others (reviews, answers, triage). It's a judgement, not an automatic step. (The first three outside members of the team were invited earlier, at the maintainers' discretion; from then on, four merged pull requests is the minimum.) Access is per repository: members get triage access on the repositories where they have had pull requests merged, so they can label and close issues, request reviews and help steer pull requests there. When your first pull request is merged in another repository, you are added to that repository too. Membership is a thank-you, not an obligation, and you can leave at any time. Once you accept, you can choose to show your membership publicly on the organisation page.

## Security

Never report a security problem in a public issue, pull request or discussion. Instead, open the affected repository's **Security** tab and choose **Report a vulnerability**. Private vulnerability reporting is enabled on every public repository, and only the maintainers can see the report.

This matters especially for kungfu, which is a security scanner and sandbox: a way past its scanner or out of its sandbox is a vulnerability, so please report it privately. The same goes for a skill in any registry that tries to exfiltrate data or inject instructions.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

By contributing, you agree that your contributions are licensed under the licence of the repository you're contributing to.
