# Study Skills

[![MIT](https://img.shields.io/badge/license-MIT-22664f)](LICENSE) [![v1.0.0](https://img.shields.io/badge/release-v1.0.0-3556a3)](https://github.com/ljx130012/study-skills/releases/tag/v1.0.0)　[简体中文](README.md) · English

**From understanding concepts to solving unfamiliar problems.** Two independent AI skills for source-linked notes, guided practice and feedback on the first faulty step in an argument.

> **Student**　Any two odd numbers are both 2k + 1. Their sum is 4k + 2, which is even. Does that proof work? Please give me a hint.
>
> **Problem Coach**　The conclusion is true. Try 3 and 5. Can the same k represent both numbers?

[Proof feedback](examples/mistake-review.md) · [Hall’s theorem](examples/discrete-mathematics.md) · [Counting inversions](examples/data-structures.md) · Examples are in Chinese.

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
Use $skill-installer to install skills/study-wiki and skills/problem-coach from https://github.com/ljx130012/study-skills.
```

For manual installation, copy each desired directory under `skills/` with all its contents into your Codex user skills directory, such as `~/.codex/skills/`. Check for local edits before replacing an existing copy. Reload skills or restart the client, then type `$` to check discovery. Choose one installation method to avoid duplicates.

## Try it

| Task | Prompt |
|---|---|
| [Merge notes](skills/study-wiki/SKILL.md) | `$study-wiki Merge these slides into my graph theory notes. Keep my annotations and cite slide numbers.` |
| Explore an assumption | `$study-wiki Everyone has a possible job. Why might a matching still fail? Give the smallest counterexample.` |
| Prepare for an exam | `$study-wiki Turn these chapters into a concise table of conditions, first steps and common traps.` |
| [Practice](skills/problem-coach/SKILL.md) | `$problem-coach Give me an inversion-counting problem with repeated values. One hint at a time.` |
| See a solution | `$problem-coach Solve this directly. Explain what suggests the first step and test the boundary cases.` |
| Review a mistake | `$problem-coach Find the first gap in my proof. Record it in my discrete math review page and test it in a new setting.` |

```mermaid
flowchart LR
    A[Course sources] --> B[Concepts and counterexamples]
    B --> C[Independent attempt]
    C --> D{Sound reasoning?}
    D -->|Gap| E[Find the first faulty step]
    E --> F[Test a variation]
    F --> C
    D -->|Yes| G[Choose a method in mixed practice]
```

## Notes and privacy

Both skills work in chat or with an existing Markdown or Obsidian workspace. Instructions are in Chinese and ask the assistant to answer in your language. Follow local conventions for indexes, links and logs. Keep source files read-only. When writing is permitted, the coach groups real errors and retests on one page per subject. Simulated attempts stay out of personal records. For a conversation without edits, say “read only, do not write files.”

File access depends on the host. Keep private materials out of public repositories. Scanned PDFs, legacy PowerPoint slides and PDF export require suitable host tools. These skills include no OCR engine, video transcription service or scheduled reminders.

## Context cost

Each entry points to task-specific references. Measurements for v1.0.0 use `tiktoken 0.14.0` with `o200k_base` on individual UTF-8 files with LF endings. Entry counts include YAML frontmatter.

| Skill | Entry characters | Entry tokens | Optional reference tokens |
|---|---:|---:|---|
| study-wiki | 729 | 474 | Comprehension 383 · Exam review 354 |
| problem-coach | 689 | 439 | Practice 395 · Error review 396 |

The coach entry and practice guide add up to 834 tokens when counted separately. Total context varies with the model, host, source materials and responses. READMEs, examples and contribution notes live outside the skill directories.

## Contribute

[Report an issue or suggest an improvement](https://github.com/ljx130012/study-skills/issues/new/choose) · [Contribution guide](CONTRIBUTING.md) · [MIT license](LICENSE)

A useful contribution is a problem that breaks a current explanation, along with the hint or counterexample you would have wanted. Please anonymize examples.

The instructions were written independently. These projects inspired the course structure, source attribution, diagnostic questions, practice variations and compact review format.

[ko-lesson](https://github.com/Liunian06/ko-lesson) · [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes) · [tutor-skills](https://github.com/bevibing/tutor-skills) · [good-learning](https://github.com/yoli-mi/good-learning) · [cheatsheet-generator](https://github.com/Evan715823/cheatsheet-generator-skill)
