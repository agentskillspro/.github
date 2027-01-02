<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agentskillspro/.github/main/profile/assets/wordmark-dark.png">
    <img src="https://raw.githubusercontent.com/agentskillspro/.github/main/profile/assets/wordmark-light.png" alt="AgentSkillsPro" width="440">
  </picture>
</p>

<p align="center"><b>Agent Skills, tested.</b><br>
We lint, security-scan and evaluate public <code>SKILL.md</code> across LLMs, and publish the data.</p>

<p align="center">
  <a href="https://agentskillspro.com">agentskillspro.com</a> ·
  <a href="https://huggingface.co/agentskillspro">Datasets on Hugging Face</a> ·
  <a href="mailto:contact@agentskillspro.com">contact@agentskillspro.com</a>
</p>

---

[Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) are how Claude and other agents pick up task-specific know-how on demand, and thousands are now published on GitHub. **AgentSkillsPro** checks them: is a skill well-formed, is it safe, and will a model actually follow it?

### What we build

| tool | what it does | registry |
|---|---|---|
| **[pruf](https://github.com/agentskillspro/pruf)** | Find out why your skill doesn't fire, and fix it: validation, linting and tracing for `SKILL.md`. Offline, no account. | [pruf-registry](https://github.com/agentskillspro/pruf-registry) |
| **[kungfu](https://github.com/agentskillspro/kungfu)** | Know a skill is safe before your team runs it: scan, sandbox and serve Agent Skills. | [kungfu-registry](https://github.com/agentskillspro/kungfu-registry) |
| **[serum](https://github.com/agentskillspro/serum)** | Know which LLM to ship for your domain: rank models and gate CI on behaviour regressions, scored as an Alignment Quotient. | [serum-registry](https://github.com/agentskillspro/serum-registry) |
| **[skillterm](https://github.com/agentskillspro/skillterm)** | Make your coding agent fluent in any CLI: generate and install Agent Skills for the tools you use. | [skillterm-registry](https://github.com/agentskillspro/skillterm-registry) |
| **[skillsarena](https://github.com/agentskillspro/skillsarena)** | Get your team better at writing skills, and find out which one is actually best: real-task challenges, leaderboards and a Showdown that ranks published skills. Runs solo on a laptop, or on your own server with your SSO. `npx @agentskillspro/skillsarena serve` | |
| **[skillsdbg](https://github.com/agentskillspro/skillsdbg)** | See what your Agent Skill sends to the model, rendered the way Claude Code renders it, and fix what breaks it before your users hit it. A language server, debugger and MCP server for `SKILL.md`, with safe auto-fixes; `skillsdbg setup` lets Claude Code and Codex check and fix skills on their own. `npx @agentskillspro/skillsdbg` | |
| **[asp](https://github.com/agentskillspro/asp)** | The AgentSkillsPro CLI: find, verify and install Agent Skills where Claude Code loads them, and publish your own. Signed bundles, offline security scan. `npx agentskillspro` | |

### Contribute

Everything is open source, and contributions are welcome. You don't need to know Rust: one `SKILL.md` or one test battery is a real contribution.

- **Add a skill or a test battery:** [skillterm-registry](https://github.com/agentskillspro/skillterm-registry/blob/main/CONTRIBUTING.md#add-a-skill) (CLI skills), [pruf-registry](https://github.com/agentskillspro/pruf-registry/blob/main/CONTRIBUTING.md#add-a-skill), [kungfu-registry](https://github.com/agentskillspro/kungfu-registry/blob/main/CONTRIBUTING.md#add-a-skill) and [serum-registry](https://github.com/agentskillspro/serum-registry/blob/main/CONTRIBUTING.md#add-a-test-battery) (domain test batteries). Wanted skills are labelled [`skill-request`](https://github.com/search?q=org%3Aagentskillspro+label%3Askill-request+is%3Aissue+is%3Aopen&type=issues).
- **Pick an issue** from the [public roadmap board](https://github.com/orgs/agentskillspro/projects/1): look for `good first issue`, `help wanted` and `agent-ready`.
- **Take on a research question** about how skills trigger, what they cost and how safe they are: see [RESEARCH.md](https://github.com/agentskillspro/.github/blob/main/RESEARCH.md).
- Read the [call for contributors](https://github.com/agentskillspro/.github/discussions/3) and the [contributing guide](https://github.com/agentskillspro/.github/blob/main/CONTRIBUTING.md). If you'd like guidance, join the [Open Source Mentorship Programme](https://github.com/agentskillspro/.github/discussions/2).

### Pick a track

New here? Pick the kind of work you enjoy. Each link is a search of open `good first issue` issues:

- **Write a skill or a test battery.** [Registry issues](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+repo%3Aagentskillspro%2Fpruf-registry+repo%3Aagentskillspro%2Fskillterm-registry+repo%3Aagentskillspro%2Fserum-registry+repo%3Aagentskillspro%2Fkungfu-registry&type=issues) in pruf-registry, skillterm-registry, serum-registry and kungfu-registry. See also [`skill-request`](https://github.com/search?q=org%3Aagentskillspro+is%3Aissue+is%3Aopen+label%3Askill-request&type=issues).
- **No code: docs, examples and listings.** [Docs and listing issues](https://github.com/search?q=org%3Aagentskillspro+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+label%3Adocumentation%2Cdocs%2Clisting&type=issues) across every project, including the awesome lists.
- **Rust.** [pruf, kungfu, serum, skillterm, skillsdbg, skillsarena and asp](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Aagentskillspro%2Fpruf+repo%3Aagentskillspro%2Fkungfu+repo%3Aagentskillspro%2Fserum+repo%3Aagentskillspro%2Fskillterm+repo%3Aagentskillspro%2Fskillsdbg+repo%3Aagentskillspro%2Fskillsarena+repo%3Aagentskillspro%2Fasp&type=issues).
- **Python and JavaScript.** [promptel and blogus](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Aagentskillspro%2Fpromptel+repo%3Aagentskillspro%2Fblogus&type=issues).

### Finished one? Try a second project

A second project is the quickest way to learn how the pieces fit:

- **A tool and its registry:** pruf, kungfu, serum and skillterm each have a registry of skills or test batteries. Fixed something in the tool? Add an entry to its registry, or the other way round.
- **asp and kungfu:** asp talks to a self-hosted kungfu server the same way it talks to the public marketplace, so the two share a lot of ground.
- **promptel with pruf and serum:** promptel scores the skills it compiles with pruf's rules, and serum can score a promptel program across models.
- **[`integration` issues](https://github.com/search?q=org%3Aagentskillspro+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues)** connect a project to the tools people already use.

Merged work is credited on the wall below, and you can list yourself in **[AgentSkillsPro talent](https://github.com/agentskillspro/talent)** with your merged pull requests as proof of work. Tips: [Standing out as an AgentSkillsPro contributor](https://github.com/agentskillspro/.github/blob/main/STANDING-OUT.md).

### Open data

We tested **37,290 public skills** from **1,026 GitHub repos** and ran **269,724 judged evaluations** across **34 LLMs**. All of it is on Hugging Face:

| dataset | what's in it |
|---|---|
| [**skills-corpus**](https://huggingface.co/datasets/agentskillspro/skills-corpus) | Every skill's licence, pruf quality, kungfu scan and topic, plus full text where the licence allows |
| [**skill-eval-cases**](https://huggingface.co/datasets/agentskillspro/skill-eval-cases) | A trigger, task and rubric per skill: the inputs to the eval |
| [**skill-eval-runs**](https://huggingface.co/datasets/agentskillspro/skill-eval-runs) | Judged runs: did the model use the skill, and how good was the result? |
| [**skill-use-leaderboard**](https://huggingface.co/datasets/agentskillspro/skill-use-leaderboard) | Which LLMs best use Agent Skills |
| [**serum-grounded**](https://huggingface.co/datasets/agentskillspro/serum-grounded) | Alignment on scenarios grounded in real regulations, across 26 industries |

**Findings so far:**
- 93% of public skills pass pruf's structural checks, 20% are flagged by kungfu for review, and 30% carry no usable licence.
- Compared like for like (16 models on the same 7,050 skills), activation rates run from 7% to 38%. `mistral-large-3:675b` uses skills best.
- Only 4 of 33 models reach GOOD on regulation-grounded alignment.

<sub>Skill authors: if you'd like your skill removed from the datasets, email contact@agentskillspro.com.</sub>

## Contributors

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/hodosbuild"><img src="https://github.com/hodosbuild.png?size=96" width="48" height="48" alt="hodosbuild" title="hodosbuild"></a>
<a href="https://github.com/jeremyjpj0916"><img src="https://github.com/jeremyjpj0916.png?size=96" width="48" height="48" alt="jeremyjpj0916" title="jeremyjpj0916"></a>
<a href="https://github.com/Juste012"><img src="https://github.com/Juste012.png?size=96" width="48" height="48" alt="Juste012" title="Juste012"></a>
<a href="https://github.com/iannini25"><img src="https://github.com/iannini25.png?size=96" width="48" height="48" alt="iannini25" title="iannini25"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
<a href="https://github.com/atirupati7"><img src="https://github.com/atirupati7.png?size=96" width="48" height="48" alt="atirupati7" title="atirupati7"></a>
<a href="https://github.com/AnasBedr"><img src="https://github.com/AnasBedr.png?size=96" width="48" height="48" alt="AnasBedr" title="AnasBedr"></a>
<a href="https://github.com/shreyashkaushal42111-beep"><img src="https://github.com/shreyashkaushal42111-beep.png?size=96" width="48" height="48" alt="shreyashkaushal42111-beep" title="shreyashkaushal42111-beep"></a>
<a href="https://github.com/DattaDhebe"><img src="https://github.com/DattaDhebe.png?size=96" width="48" height="48" alt="DattaDhebe" title="DattaDhebe"></a>
<a href="https://github.com/zaiduuxd"><img src="https://github.com/zaiduuxd.png?size=96" width="48" height="48" alt="zaiduuxd" title="zaiduuxd"></a>
<a href="https://github.com/anushkasingh-commits"><img src="https://github.com/anushkasingh-commits.png?size=96" width="48" height="48" alt="anushkasingh-commits" title="anushkasingh-commits"></a>
<a href="https://github.com/ayushdwivedi-stack"><img src="https://github.com/ayushdwivedi-stack.png?size=96" width="48" height="48" alt="ayushdwivedi-stack" title="ayushdwivedi-stack"></a>
<a href="https://github.com/shiroha777777"><img src="https://github.com/shiroha777777.png?size=96" width="48" height="48" alt="shiroha777777" title="shiroha777777"></a>
<a href="https://github.com/ZYZ666-RGB"><img src="https://github.com/ZYZ666-RGB.png?size=96" width="48" height="48" alt="ZYZ666-RGB" title="ZYZ666-RGB"></a>
<a href="https://github.com/dantebo3010"><img src="https://github.com/dantebo3010.png?size=96" width="48" height="48" alt="dantebo3010" title="dantebo3010"></a>
<a href="https://github.com/Boulea7"><img src="https://github.com/Boulea7.png?size=96" width="48" height="48" alt="Boulea7" title="Boulea7"></a>
<a href="https://github.com/zakehowell"><img src="https://github.com/zakehowell.png?size=96" width="48" height="48" alt="zakehowell" title="zakehowell"></a>
<a href="https://github.com/piyushkumarr16"><img src="https://github.com/piyushkumarr16.png?size=96" width="48" height="48" alt="piyushkumarr16" title="piyushkumarr16"></a>
<a href="https://github.com/kally-xy"><img src="https://github.com/kally-xy.png?size=96" width="48" height="48" alt="kally-xy" title="kally-xy"></a>
<a href="https://github.com/keisha-jpg"><img src="https://github.com/keisha-jpg.png?size=96" width="48" height="48" alt="keisha-jpg" title="keisha-jpg"></a>
<a href="https://github.com/gavloz-dev"><img src="https://github.com/gavloz-dev.png?size=96" width="48" height="48" alt="gavloz-dev" title="gavloz-dev"></a>
<a href="https://github.com/HarshSingh-001"><img src="https://github.com/HarshSingh-001.png?size=96" width="48" height="48" alt="HarshSingh-001" title="HarshSingh-001"></a>
<a href="https://github.com/JoseFernandoMunguiaZertuche"><img src="https://github.com/JoseFernandoMunguiaZertuche.png?size=96" width="48" height="48" alt="JoseFernandoMunguiaZertuche" title="JoseFernandoMunguiaZertuche"></a>
<a href="https://github.com/half-programmer"><img src="https://github.com/half-programmer.png?size=96" width="48" height="48" alt="half-programmer" title="half-programmer"></a>
<a href="https://github.com/Exzentttt"><img src="https://github.com/Exzentttt.png?size=96" width="48" height="48" alt="Exzentttt" title="Exzentttt"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/orgs/agentskillspro/projects/1) or say hello in [Discussions](https://github.com/orgs/agentskillspro/discussions).

<!-- contributors:end -->
