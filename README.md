# Study Skills

[![MIT](https://img.shields.io/badge/license-MIT-22664f)](LICENSE) [![v1.1.0](https://img.shields.io/badge/release-v1.1.0-3556a3)](https://github.com/ljx130012/study-skills/releases/tag/v1.1.0)　简体中文 · [English](README.en.md)

**从看懂知识，到独立解题。** 两个可以分开使用的学习技能。Study Wiki 帮你把资料整理成能用来判断的知识，Problem Coach 让你在新情境下自己选方法、做出成果、核对效果。

> **学员**　我能背出“相关不等于因果”。给我一组材料试试，先别讲解。
>
> **教练**　镇公报说新桥开通后，登记摊位从 60 个增至 120 个。商会月刊引用了公报。登记簿注明，今年首次把 48 个临时摊计入总数。请给地方史展板写两句话。哪些变化可以确认，哪些解释还需要证据？

[查看证据分析和独立练习](examples/historical-evidence.md) · [练习英语表达](examples/english-register.md) · [评价产品方案](examples/design-tradeoffs.md) · [运行 C++ 示例](examples/resource-lifetime.md)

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

**从 v1.0 升级**　保留现有学习记录。若通过 Skills CLI 安装了两项技能，在原安装范围运行 `npx skills update study-wiki problem-coach`。手动安装可从 [v1.1.0](https://github.com/ljx130012/study-skills/releases/tag/v1.1.0) 下载源码，备份本地修改后更新所需技能的整个目录。

## 选一个起点

| 想达到的效果 | 可以直接发送的请求 |
|---|---|
| [整理知识](skills/study-wiki/SKILL.md) | `$study-wiki 对照这三份资料，梳理能解释现象的机制、可能冲突的前提和证据出处。` |
| 讲透一个难点 | `$study-wiki 两个方法看起来都能用。给我两个相似场景，讲清哪条条件会改变选择。` |
| [独立练习](skills/problem-coach/SKILL.md) | `$problem-coach 换一个我没见过的背景考我，混入一道原方法会失效的题，先不要提示。` |
| 评价作品 | `$problem-coach 从受众和目标出发比较我的两篇稿子。指出最值得改的一处，区分事实错误和风格取舍。` |
| 系统学习 | `$study-wiki $problem-coach 先给全貌和短诊断，再围绕关键能力做一次示范，给我空白练习、提示和自评标准。` |

普通问题直接回答。想自己做，说明“先等我作答”。要自学讲义，可以要求“一次给全，答案后置”。

```mermaid
flowchart LR
    A[目标与资料] --> B[知识联系和短诊断]
    B --> C[独立尝试]
    C -->|概念不清| D[对照前提与证据]
    C -->|执行受阻| E[示范关键决策]
    D --> C
    E --> C
    C -->|能独立完成| F[换背景或改变条件]
    F --> G[说明选择并检验结果]
```

## 同一个判断，换个地方还会用吗？

| 练习 | 第一项任务 | 换条件后 |
|---|---|---|
| [史料分析](examples/historical-evidence.md) | 核对摊位是否翻倍 | 闸机计数能说明到访者变多吗？ |
| [英语写作](examples/english-register.md) | 给不同读者写同一个请求 | 截止时间已过，改用电话怎么办？ |
| [产品设计](examples/design-tradeoffs.md) | 比较两套线下借用流程 | 两个窗口断联时怎样避免重复承诺？ |
| [程序设计](examples/resource-lifetime.md) | 保证失败重试时正确释放资源 | 工作改到后台后，谁持有资源？ |

更多练习见 [Hall 定理](examples/discrete-mathematics.md)、[逆序对](examples/data-structures.md)和[证明复盘](examples/mistake-review.md)。

## 使用边界

可在对话中学习，也可沿用现有 Markdown 或 Obsidian 库的索引、链接和日志规则。资料原件只读。允许记录时，每科一页汇总真实失误和复测证据，区分独立完成、经提示完成和看过答案后完成。模拟作答、合理取舍和个人偏好不算错题。要避免任何文件写入，直接说“只读”。

文件访问与执行由客户端控制。扫描件识别、运行程序和观察实际操作需要对应的工具或材料。未经验证的结果应注明限制。请勿向公开仓库提交私人资料。

## 上下文开销

v1.1.0 按 UTF-8、LF 换行，用 `tiktoken 0.14.0` 的 `o200k_base` 对文件独立计数。入口包含 YAML 元数据。参考文件按需读取。

| 技能 | 入口字符 | v1.0 → v1.1 入口 Token | 各参考文件 Token |
|---|---:|---:|---|
| study-wiki | 704 | 474 → 431 | 知识综合 484 · 理解与应用 429 · 考前精炼 314 |
| problem-coach | 757 | 439 → 444 | 分步练习 435 · 迁移设计 423 · 开放任务评价 359 · 复盘记录 351 |

例如陪练入口加迁移设计共 867 个 Token。复杂任务可能读取多份参考。实际对话还受模型、资料、工具和回复影响。示例与贡献指南不随技能加载。

## 参与改进

[提交问题或建议](https://github.com/ljx130012/study-skills/issues/new/choose) · [贡献指南](CONTRIBUTING.md) · [MIT 许可证](LICENSE)

欢迎提供一道能让现有讲法失效的题，附上你希望看到的提示或反例。示例请先脱敏。

本项目独立编写。课程组织、讲义溯源、概念诊断、变式练习与速查表设计受到以下项目启发。

[ko-lesson](https://github.com/Liunian06/ko-lesson) · [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes) · [tutor-skills](https://github.com/bevibing/tutor-skills) · [good-learning](https://github.com/yoli-mi/good-learning) · [cheatsheet-generator](https://github.com/Evan715823/cheatsheet-generator-skill)
