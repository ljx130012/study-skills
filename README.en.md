# Study Skills

[![MIT](https://img.shields.io/badge/license-MIT-22664f)](LICENSE) [![v1.1.0](https://img.shields.io/badge/release-v1.1.0-3556a3)](https://github.com/ljx130012/study-skills/releases/tag/v1.1.0)　[简体中文](README.md) · English

**From understanding concepts to solving unfamiliar problems.** Study Wiki connects evidence to decisions. Problem Coach lets you try a new task, explain your choice and check the result. Each skill also works on its own.

> **Learner**　I can repeat “correlation does not imply causation.” Give me a case without hints.
>
> **Coach**　A town bulletin says registered stalls doubled from 60 to 120 after a bridge opened. A trade magazine cites the bulletin. The register includes 48 temporary stalls for the first time this year. Write two sentences for a museum display. What changed, and what still needs evidence?

[Practice writing in English](examples/english-register.md) · [Evaluate sources](examples/historical-evidence.md) · [Compare designs](examples/design-tradeoffs.md) · [Run a C++ exercise](examples/resource-lifetime.md)

## Install

Use [Skills CLI](https://github.com/vercel-labs/skills) with Node.js and Git. Select the installation scope if prompted.

```sh
npx skills add ljx130012/study-skills
```

For a single skill, choose one command.

```sh
npx skills add ljx130012/study-skills --skill study-wiki
npx skills add ljx130012/study-skills --skill problem-coach
```

Alternatively, send this request in Codex.

```text
Use $skill-installer to install skills/study-wiki and skills/problem-coach from https://github.com/ljx130012/study-skills
```

For manual installation, copy each desired directory under `skills/` with all its contents into your Codex user skills directory, such as `~/.codex/skills/`. Check for local edits before replacing an existing copy. Reload skills or restart the client, then type `$` to check discovery. Choose one installation method to avoid duplicates.

**Upgrading from v1.0**　Keep your study records. If you installed both via Skills CLI, run `npx skills update study-wiki problem-coach` in the original scope. For manual installs, back up local edits and replace the desired skill folders with the complete versions from [v1.1.0](https://github.com/ljx130012/study-skills/releases/tag/v1.1.0).

## Choose a starting point

| Goal | Prompt |
|---|---|
| [Connect sources](skills/study-wiki/SKILL.md) | `$study-wiki Compare these three accounts. Explain the mechanism, check conflicting assumptions and cite the evidence.` |
| Understand a distinction | `$study-wiki Show me two similar cases where a single condition changes which approach works.` |
| [Practice independently](skills/problem-coach/SKILL.md) | `$problem-coach Give me an unfamiliar setting and mix in a case where the old method fails. No hints yet.` |
| Review a draft | `$problem-coach Compare these drafts against the audience and goal. Separate factual errors from stylistic trade-offs and suggest one revision.` |
| Study a topic in depth | `$study-wiki $problem-coach Map the topic, give a short diagnostic, then show one key decision. Include a blank task, optional hints and self-checks.` |

Ask a narrow question for a direct answer. For interactive practice, say “wait for my attempt.” For a complete self-study lesson, ask for answers at the end.

```mermaid
flowchart LR
    A[Goal and sources] --> B[Connections and a quick diagnostic]
    B --> C[Independent attempt]
    C -->|Concept gap| D[Contrast assumptions and evidence]
    C -->|Execution gap| E[Model a key decision]
    D --> C
    E --> C
    C -->|Ready| F[Change the setting or a condition]
    F --> G[Explain the choice and check the outcome]
```

## Will the same decision hold up elsewhere?

| Exercise | First task | Changed situation |
|---|---|---|
| [Historical evidence](examples/historical-evidence.md) | Check a claim about market growth | Do more gate entries mean more visitors? |
| [English writing](examples/english-register.md) | Adapt one request for two readers | The deadline has passed and only a phone update will work. |
| [Product design](examples/design-tradeoffs.md) | Compare two offline lending workflows | Two disconnected desks must avoid double booking. |
| [Programming](examples/resource-lifetime.md) | Release resources after a failed export | A background job outlives its caller. |

More exercises cover [Hall’s theorem](examples/discrete-mathematics.md), [inversions](examples/data-structures.md) and [proof feedback](examples/mistake-review.md). The writing example is in English. The other examples and skill instructions are in Chinese. Both skills ask the assistant to use your language.

## Notes and privacy

Work in chat or follow an existing Markdown or Obsidian workspace’s conventions for links, indexes and logs. Keep originals read-only. With permission, the coach groups real errors and retest evidence on one page per subject. It distinguishes independent work, hints and attempts after seeing an answer. Hypothetical mistakes and valid preferences stay out of personal error records. To avoid file edits, say “read only.”

The host controls file access and execution. Scans, runnable examples and physical performance checks need suitable tools or evidence. Unverified results should be identified as such. Keep private materials out of public repositories.

## Context cost

Measurements for v1.1.0 use `tiktoken 0.14.0` and `o200k_base` on individual UTF-8 files with LF endings. Entry counts include YAML frontmatter. References are read on demand.

| Skill | Entry characters | Entry tokens v1.0 → v1.1 | Reference tokens |
|---|---:|---:|---|
| study-wiki | 704 | 474 → 431 | Synthesis 484 · Comprehension 429 · Exam review 314 |
| problem-coach | 757 | 439 → 444 | Practice 435 · Transfer 423 · Assessment 359 · Error review 351 |

The coach entry and transfer guide total 867 tokens. Complex tasks may use several guides. Conversation cost also depends on the model, sources, tools and response. Examples and contribution notes live outside the skills.

## Contribute

[Report an issue or suggest an improvement](https://github.com/ljx130012/study-skills/issues/new/choose) · [Contribution guide](CONTRIBUTING.md) · [MIT license](LICENSE)

A useful contribution is a problem that breaks a current explanation, along with the hint or counterexample you would have wanted. Please anonymize examples.

The instructions were written independently. These projects inspired the course structure, source attribution, diagnostic questions, practice variations and compact review format.

[ko-lesson](https://github.com/Liunian06/ko-lesson) · [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes) · [tutor-skills](https://github.com/bevibing/tutor-skills) · [good-learning](https://github.com/yoli-mi/good-learning) · [cheatsheet-generator](https://github.com/Evan715823/cheatsheet-generator-skill)
