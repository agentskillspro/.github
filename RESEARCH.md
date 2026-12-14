# Open research questions on Agent Skills

Agent Skills (`SKILL.md`) are now used by Claude Code, Codex and other agents, and many thousands are published. Basic questions about them are still unanswered: when does a skill fire, what does it cost, how safe is it, and does it keep working when the model changes?

AgentSkillsPro publishes the tools and the data to work on these questions. This page lists the questions we'd most like answered. Each one is a GitHub issue labelled [`research`](https://github.com/search?q=org%3Aagentskillspro+label%3Aresearch+is%3Aissue&type=issues), with the background, a suggested method and what a good answer looks like. Students, researchers and practitioners are all welcome, and so are your own questions: propose them in the [research discussion](https://github.com/agentskillspro/.github/discussions/5).

## The questions

### Triggering: when does a skill fire?

- [How much does a skill's trigger rate vary across models for the same description?](https://github.com/agentskillspro/pruf/issues/17) (pruf)
- [Which description patterns make a skill fire reliably without false triggers?](https://github.com/agentskillspro/pruf/issues/18) (pruf)
- [Does pruf's quality score predict whether a skill is used and helps?](https://github.com/agentskillspro/pruf/issues/19) (pruf)

### Safety: what can a scan tell you?

- [How do static scans compare with sandboxed execution at catching harmful skills?](https://github.com/agentskillspro/kungfu/issues/36) (kungfu; defensive evaluation only)
- [How many of kungfu's review flags on public skills need action?](https://github.com/agentskillspro/kungfu/issues/37) (kungfu)

### Cost: what do skills add to context?

- [How much context do installed skills cost, and how does it scale?](https://github.com/agentskillspro/skillsdbg/issues/36) (skillsdbg)

### Authoring: can skills be generated?

- [Do skills generated from CLI help text work as well as hand-written ones?](https://github.com/agentskillspro/skillterm/issues/8) (skillterm)

### Stability and evaluation: does it keep working, and can we measure it?

- [How stable is a skill's behaviour across model version updates?](https://github.com/agentskillspro/blogus/issues/9) (blogus, with pruf and serum)
- [Do behavioural test batteries transfer across languages?](https://github.com/agentskillspro/serum-registry/issues/7) (serum-registry)
- [How closely do serum's LLM judges agree with domain experts?](https://github.com/agentskillspro/serum/issues/9) (serum)

## Getting the data

Everything is on Hugging Face under [agentskillspro](https://huggingface.co/agentskillspro):

| Dataset | What's in it |
|---|---|
| [skills-corpus](https://huggingface.co/datasets/agentskillspro/skills-corpus) | Every skill's licence, pruf quality, kungfu scan and topic, plus full text where the licence allows |
| [skill-eval-cases](https://huggingface.co/datasets/agentskillspro/skill-eval-cases) | A trigger, task and rubric per skill: the inputs to the evaluation |
| [skill-eval-runs](https://huggingface.co/datasets/agentskillspro/skill-eval-runs) | Judged runs: did the model use the skill, and how good was the result? |
| [skill-use-leaderboard](https://huggingface.co/datasets/agentskillspro/skill-use-leaderboard) | Which LLMs best use Agent Skills |
| [serum-grounded](https://huggingface.co/datasets/agentskillspro/serum-grounded) | Alignment on scenarios grounded in real regulations, across 26 industries |

Load any of them with the `datasets` library, for example `load_dataset("agentskillspro/skills-corpus")`. Respect each skill's licence: the corpus records it, and full text is only included where the licence allows. Check each dataset card for its own licence and fields.

## Getting the tools

All the tools are open source. Most aren't on crates.io or npm yet, so the reliable install today is the Homebrew tap, which builds from source, or `cargo install --git`:

| Tool | Use it for | Install |
|---|---|---|
| [pruf](https://github.com/agentskillspro/pruf) | Lint skills; measure trigger rate across prompts, models and rival skills (`pruf bench`, `pruf compare`, `pruf why-not`) | `brew install agentskillspro/tap/pruf` |
| [kungfu](https://github.com/agentskillspro/kungfu) | Security-scan skills (`kungfu scan`, `--deep`) and run them in a sandbox | `brew install agentskillspro/tap/kungfu` |
| [serum](https://github.com/agentskillspro/serum) | Score and compare models on behavioural test batteries (`serum assess`, `serum compare`) | `brew install agentskillspro/tap/serum` |
| [skillsdbg](https://github.com/agentskillspro/skillsdbg) | See what a skill sends to the model and what it costs in context | `brew install agentskillspro/tap/skillsdbg` |
| [skillterm](https://github.com/agentskillspro/skillterm) | Generate skills for a CLI from its own documentation | `brew install agentskillspro/tap/skillterm` |
| [blogus](https://github.com/agentskillspro/blogus) | Lock prompts and skills, and detect when they change | see its README |

If an install doesn't work for you, that's a bug: please open an issue in the tool's repository.

## How results are credited

- **In the issue:** we acknowledge your contribution in the research issue, with a link to your work.
- **On this page:** finished results (a notebook, dataset, write-up or merged PR) are linked from a "Results" section here, with your name.
- **In publications:** if AgentSkillsPro publishes a write-up, blog post or paper that uses your work, you're offered co-authorship.
- **In releases:** code and data changes that come out of the research are credited in release notes like any other contribution.

You keep the rights to your own write-up and can publish it wherever you like. We only ask that you link the issue so others can find it.

## Negative results are welcome

"We tested it and found no effect" is a useful answer, and so is "this method doesn't work, for these reasons". Post them in the issue just as you would a positive result. They're credited the same way.

## Ground rules

- **Security research is defensive.** Don't publish working attack payloads, scanner bypasses or sandbox escapes. Report any gap you find in kungfu or another tool privately: open the repository's **Security** tab and choose **Report a vulnerability**. Publish aggregate results only.
- **Don't publish personal data**, and don't republish skill text where its licence doesn't allow it.
- **Say what you did:** share code, prompts and the exact model versions, so others can rerun your work.
- **Claim before you start:** comment on the issue with your plan, so efforts don't overlap. Several people working on the same question from different angles is fine; just say so.

## Getting help

Ask questions in the relevant repository's Discussions Q&A, or in the [research discussion](https://github.com/agentskillspro/.github/discussions/5). If you'd like regular feedback, the [Open Source Mentorship Programme](https://github.com/agentskillspro/.github/discussions/2) includes research contributions. See also the [contributing guide](CONTRIBUTING.md).
