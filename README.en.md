# Study Skills

[![MIT](https://img.shields.io/badge/license-MIT-22664f)](LICENSE) [![v1.2.1](https://img.shields.io/badge/release-v1.2.1-3556a3)](https://github.com/ljx130012/study-skills/releases/tag/v1.2.1)　[简体中文](README.md) · English

**Two skills for university STEM.** Study Wiki rebuilds a derivation from its assumptions. Problem Coach helps you choose a method on an unfamiliar problem and check it with a counterexample, experiment or program.

> **Student**　I merged five adjacent signal segments in pairs and counted 24 possibilities. What did I miss?
>
> **Coach**　Are you counting final structures or ordered histories? Try four segments and swap two independent merges. Which record changes?

[Count the structures](examples/counting.md) · [Test a motion model](examples/drag.md) · [Analyze a circuit](examples/rc-step.md)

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

**Upgrading**　Keep your study records. If you installed both via Skills CLI, run `npx skills update study-wiki problem-coach` in the original scope. For manual installs, back up local edits and replace the desired skill folders with the complete versions from [v1.2.1](https://github.com/ljx130012/study-skills/releases/tag/v1.2.1).

## How the skills use your course materials

Study Wiki follows the vocabulary and notation of your lectures and explains steps omitted on the slides. For a full collection, it reviews every page, including tables, worked examples, hints and navigation. Problem Coach uses the question format of your exams, connects grading criteria to the reasoning and keeps hints separate from solutions. Without course materials, both skills use standard textbook language and label original exercises.

## Start with a problem

| Goal | Prompt |
|---|---|
| [Review notes](skills/study-wiki/SKILL.md) | `$study-wiki Review all my notes against the lectures. Explain omitted steps and revise unclear text in tables and worked examples too.` |
| Model a system | `$study-wiki Derive the equation from a force diagram. Which assumptions could I test against a measured curve?` |
| [Practice independently](skills/problem-coach/SKILL.md) | `$problem-coach Mix problems from two chapters. Hide method names and wait for my first step before giving hints.` |
| Debug an argument | `$problem-coach Give me a small input that breaks my invariant. Let me locate the first bad update.` |
| Combine both | `$study-wiki $problem-coach Map prerequisites, give a diagnostic and model one decision. Include an independent problem with hints and solution separated.` |

Ask for a full solution when you need one. To test transfer, change the setting while keeping the structure, then change an assumption that invalidates the old approach.

## Seven worked examples

| Exercise | Decision to test |
|---|---|
| [Counting](examples/counting.md) | Distinguish final structures from execution histories. |
| [Hall’s theorem](examples/discrete-mathematics.md) | Handle a missing resource or a capacity change. |
| [Proof repair](examples/mistake-review.md) | Decide when two quantities may share a parameter. |
| [Inversions](examples/data-structures.md) | Check whether counting and merging can use one pointer. |
| [C++ lifetime](examples/resource-lifetime.md) | Verify cleanup on failure and when work outlives its caller. |
| [Mechanics](examples/drag.md) | Reject a model with correct units and limits. |
| [RC circuit](examples/rc-step.md) | Determine which parameters change under load. |

Instructions and examples are in Chinese. Both skills ask the assistant to use your language.

## Notes and privacy

Work in chat or follow an existing Markdown or Obsidian workspace’s conventions for links, indexes and logs. Keep originals read-only. With permission, the coach groups real errors and retest evidence on one page per subject. It distinguishes independent work, hints and attempts after seeing an answer. Hypothetical mistakes and valid preferences stay out of personal error records. To avoid file edits, say “read only.”

The host controls file access and execution. Scans, runnable examples and physical performance checks need suitable tools or evidence. Unverified results should be identified as such. Keep private materials out of public repositories.

## Context cost

Individual UTF-8 files with LF endings measured with `tiktoken 0.14.0` and `o200k_base`. Entry counts include YAML. References load on demand.

| Skill | Entry characters | Entry tokens v1.2.0 → v1.2.1 | Reference tokens |
|---|---:|---:|---|
| study-wiki | 900 | 447 → 591 | Synthesis 723 · Principles and models 479 · Exam review 337 |
| problem-coach | 898 | 425 → 583 | Practice 660 · Transfer 393 · Validation 452 · Error review 333 |

Actual context includes selected references, sources, tools and responses. Token counts do not measure learning outcomes.

## Contribute

[Report an issue or suggest an improvement](https://github.com/ljx130012/study-skills/issues/new/choose) · [Contribution guide](CONTRIBUTING.md) · [MIT license](LICENSE)

A useful contribution is a problem that breaks a current explanation, along with the hint or counterexample you would have wanted. Please anonymize examples.

The instructions were written independently. These projects inspired the course structure, source attribution, diagnostic questions, practice variations and compact review format.

[ko-lesson](https://github.com/Liunian06/ko-lesson) · [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes) · [tutor-skills](https://github.com/bevibing/tutor-skills) · [good-learning](https://github.com/yoli-mi/good-learning) · [cheatsheet-generator](https://github.com/Evan715823/cheatsheet-generator-skill)
