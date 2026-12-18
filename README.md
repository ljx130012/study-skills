# Study Skills

[![MIT](https://img.shields.io/badge/license-MIT-22664f)](LICENSE) [![v1.0.0](https://img.shields.io/badge/release-v1.0.0-3556a3)](https://github.com/ljx130012/study-skills/releases/tag/v1.0.0)　简体中文 · [English](README.en.md)

**从看懂知识，到独立解题。** 两个可单独使用的 AI 技能，帮你整理课程资料、找到证明里的第一处错步，再用一道新题检验能否自己选对方法。

> **学生**　任意两个奇数都是 2k + 1，相加得到 4k + 2，所以是偶数。这样证对了吗？先别告诉我答案。
>
> **Problem Coach**　结论正确。试着让这两个奇数分别等于 3 和 5，能找到同一个 k 吗？

[看完整批改与复测](examples/mistake-review.md) · [看 Hall 定理反例](examples/discrete-mathematics.md) · [练逆序对](examples/data-structures.md)

## 快速安装

通过 [Skills CLI](https://github.com/vercel-labs/skills) 安装，需 Node.js 和 Git。按客户端提示选择安装范围。

```sh
npx skills add ljx130012/study-skills
```

只要一个技能时，任选下面一行。

```sh
npx skills add ljx130012/study-skills --skill study-wiki
npx skills add ljx130012/study-skills --skill problem-coach
```

在 Codex 里也可以直接发送以下请求。

```text
用 $skill-installer 从 https://github.com/ljx130012/study-skills 安装 skills/study-wiki 和 skills/problem-coach。
```

手动安装时将所需技能目录连同子目录复制到 Codex 用户技能目录（如 `~/.codex/skills/`）。同名目录已存在时先检查本地改动。重新加载技能或重启客户端后，输入 `$` 查看列表。选择一种安装方式即可，避免重复发现。

## 怎么用

| 你现在想做什么 | 可直接发送的请求 |
|---|---|
| [整理笔记](skills/study-wiki/SKILL.md) | `$study-wiki 把这份课件并入图论专题，保留批注，标出课件页码。` |
| 理解条件 | `$study-wiki 为什么每个人都有可选岗位仍然可能分配失败？用最小反例解释。` |
| 考前复习 | `$study-wiki 把这两章压成一张速查表，突出何时用、第一步和易错点。` |
| [独立练习](skills/problem-coach/SKILL.md) | `$problem-coach 带我练逆序对，先出一道含重复元素的题，一次只给一层提示。` |
| 看完整解法 | `$problem-coach 直接讲清这题怎么解，解释为什么想到第一步，并检查边界。` |
| 批改与复测 | `$problem-coach 这是我的证明。找出最早的错步，记录到离散数学错题页，再换情境考我。` |

```mermaid
flowchart LR
    A[课程材料] --> B[概念与反例]
    B --> C[独立作答]
    C --> D{推理成立吗}
    D -->|有缺口| E[定位错步]
    E --> F[换条件复测]
    F --> C
    D -->|成立| G[混合题中独立选法]
```

## 笔记与隐私

两个技能都能在纯对话中使用，也能沿用 Markdown 或 Obsidian 知识库的索引、链接和日志规则。原始材料只读。允许写入时，同一科目的真实错题和复测结果合并到一页。模拟作答不计入个人表现。只想讨论时，在请求中写“只读，不写文件”。

技能提供工作指令，文件访问取决于客户端权限。请勿将私人资料提交到公共仓库。读取扫描版 PDF、旧 PPT 或制作 PDF 需要宿主具备相应工具。项目不附带 OCR、音视频转写或定时复习服务。

## 上下文开销

主入口只引用当前任务需要的专项说明。下表为 v1.0.0 各文件的独立实测值，使用 `tiktoken 0.14.0` 和 `o200k_base`，UTF-8、LF 换行，入口含 YAML 元数据。

| 技能 | 主入口字符数 | 主入口 Token | 按需参考文件 Token |
|---|---:|---:|---|
| study-wiki | 729 | 474 | 理解与辨析 383 · 考前精炼 354 |
| problem-coach | 689 | 439 | 分步练习 395 · 错题与复测 396 |

例如，陪练入口与分步练习两份文件合计 834 个 Token。实际对话还受模型、客户端、原始资料和回复长度影响。README、示例和贡献指南都在技能目录外。

## 参与改进

[提交问题或建议](https://github.com/ljx130012/study-skills/issues/new/choose) · [贡献指南](CONTRIBUTING.md) · [MIT 许可证](LICENSE)

欢迎提供一道能让现有讲法失效的题，附上你希望看到的提示或反例。示例请先脱敏。

本项目独立编写。课程组织、讲义溯源、概念诊断、变式练习与速查表设计受到以下项目启发。

[ko-lesson](https://github.com/Liunian06/ko-lesson) · [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes) · [tutor-skills](https://github.com/bevibing/tutor-skills) · [good-learning](https://github.com/yoli-mi/good-learning) · [cheatsheet-generator](https://github.com/Evan715823/cheatsheet-generator-skill)
