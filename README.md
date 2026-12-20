# Study Skills

[![MIT](https://img.shields.io/badge/license-MIT-22664f)](LICENSE) [![v1.2.1](https://img.shields.io/badge/release-v1.2.1-3556a3)](https://github.com/ljx130012/study-skills/releases/tag/v1.2.1)　简体中文 · [English](README.en.md)

**大学理工科的知识梳理与独立解题训练。** Study Wiki 从定义和假设出发，逐步说明结论是怎样得到的。Problem Coach 帮助你独立选择解题方法，并用反例、实验或程序检验结果。

> **学员**　五段信号依次排列，每次合并相邻两段。我算出 24 种，哪里错了？
>
> **教练**　你记录的是最终嵌套结构，还是每一步的时间顺序？先用四段试试，把两次互不干扰的合并换个顺序，看看哪份记录会变。

[独立做一次](examples/counting.md) · [检验下落模型](examples/drag.md) · [电路初值与稳态](examples/rc-step.md)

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

**从旧版升级**　保留现有学习记录。若通过 Skills CLI 安装了两项技能，在原安装范围运行 `npx skills update study-wiki problem-coach`。手动安装可从 [v1.2.1](https://github.com/ljx130012/study-skills/releases/tag/v1.2.1) 下载源码，备份本地修改后更新所需技能的整个目录。

## 如何参照课程材料整理笔记和试题

Study Wiki 沿用课件中的术语和符号，补充幻灯片中省略的推导。要求整理整个知识库时，它会逐页阅读正文、表格、例题、折叠内容和导航说明。Problem Coach 参照试卷的设问方式编写题目，说明每个评分点所依据的推理，并将提示与参考答案分开。没有课程原件时，两项技能均采用规范的教材用语，明确标注自拟题与参考解答。

## 使用示例

| 你想练什么 | 直接发送 |
|---|---|
| [知识梳理](skills/study-wiki/SKILL.md) | `$study-wiki 参照课件逐页整理全部笔记。请补全推导，同时改写表格和例题中不够清楚的说明。` |
| 建模与验证 | `$study-wiki 从受力图推到方程，再从曲线反推参数。说明哪些假设能用实验检验。` |
| [陌生题陪练](skills/problem-coach/SKILL.md) | `$problem-coach 混合两章出题，隐藏方法名。先等我写下第一步，再逐层提示。` |
| 编程与批改 | `$problem-coach 用最小输入检验我的实现，先让我找出不变量在哪里失效。` |
| 联合复习 | `$study-wiki $problem-coach 先说明各章的联系，再用一道例题示范如何选择方法。另留一道独立练习，提示和解答分开。` |

要完整解法就直接说明。要求独立练习时，先提交自己的选择和依据。换背景时检验能否认出相同结构，改条件时检验能否及时换方法。

## 七组可复现练习

| 任务 | 改动哪个条件？ |
|---|---|
| [组合计数](examples/counting.md) | 记录合并的结构和记录合并的次序，为什么会得到不同的计数结果？ |
| [Hall 定理](examples/discrete-mathematics.md) | 给资源增加容量，或要求任意一个岗位失效后仍能分配 |
| [证明订正](examples/mistake-review.md) | 判断哪些参数可以共用 |
| [逆序对](examples/data-structures.md) | 比较符号改变，能否复用同一个指针？ |
| [C++ 资源管理](examples/resource-lifetime.md) | 异常退出与异步执行怎样改变资源寿命？ |
| [大学物理](examples/drag.md) | 单位和极限都对，运动规律仍可能错在哪里？ |
| [一阶 RC 电路](examples/rc-step.md) | 增加负载后，稳态和时间常数怎样变化？ |

## 使用边界

可在对话中学习，也可沿用现有 Markdown 或 Obsidian 库的索引、链接和日志规则。资料原件只读。允许记录时，每科一页汇总真实失误和复测证据，区分独立完成、经提示完成和看过答案后完成。模拟作答、合理取舍和个人偏好不算错题。要避免任何文件写入，直接说“只读”。

文件访问与执行由客户端控制。扫描件识别、运行程序和观察实际操作需要对应的工具或材料。未经验证的结果应注明限制。请勿向公开仓库提交私人资料。

## 上下文开销

用 `tiktoken 0.14.0` 的 `o200k_base` 对 UTF-8、LF 换行文件逐个计数，入口含 YAML。专项参考只在需要时加载。

| 技能 | 入口字符 | v1.2.0 → v1.2.1 入口 Token | 各参考文件 Token |
|---|---:|---:|---|
| study-wiki | 900 | 447 → 591 | 知识综合 723 · 原理与建模 479 · 考前精炼 337 |
| problem-coach | 898 | 425 → 583 | 分步练习 660 · 迁移设计 393 · 验解与反馈 452 · 复盘记录 333 |

实际消耗还包括所选参考、资料、工具和回复。以上计量不代表学习效果。

## 参与改进

[提交问题或建议](https://github.com/ljx130012/study-skills/issues/new/choose) · [贡献指南](CONTRIBUTING.md) · [MIT 许可证](LICENSE)

欢迎提供一道能让现有讲法失效的题，附上你希望看到的提示或反例。示例请先脱敏。

本项目独立编写。课程组织、讲义溯源、概念诊断、变式练习与速查表设计受到以下项目启发。

[ko-lesson](https://github.com/Liunian06/ko-lesson) · [lecture-to-notes](https://github.com/ysyecust/lecture-to-notes) · [tutor-skills](https://github.com/bevibing/tutor-skills) · [good-learning](https://github.com/yoli-mi/good-learning) · [cheatsheet-generator](https://github.com/Evan715823/cheatsheet-generator-skill)
