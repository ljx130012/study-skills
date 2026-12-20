# 参与贡献 · Contributing

欢迎带着一个具体学习场景来改进项目。请用自拟或脱敏材料，勿上传私有笔记、学生信息、试卷原件、账户信息或访问令牌。中文和英文均可。

Use a small, original or anonymized learning scenario. Keep personal notes, exam scans, credentials and student data out of issues and pull requests. English and Chinese are both welcome.

## 提 Issue · Open an issue

给出可复现的提问、实际表现和希望看到的变化。若发现数学错误，请给一个反例或指出出错的推导。若建议压缩指令，请附上仍能正确处理的边界案例。

Include a prompt, the observed behavior and the desired outcome. For a math error, point to the faulty step or supply a counterexample. For shorter instructions, include an edge case the edit should preserve.

## 提交修改 · Submit a change

1. Fork 后从 `main` 新建分支，一次聚焦一个改进。用户可见说明请同步更新两份 README。
2. 通用决策放在技能入口，专项步骤放在对应参考文档。示例放在 `examples/`。请说明任何新增依赖。
3. 用临时学习库运行原问题和一个对照情境。涉及记录时，检查重复输入、只读要求和模拟作答。不要把测试库提交到仓库。
4. 从分支发起 PR，附验证结果。维护者审核后决定合并。

Branch from `main` in your fork. Keep the change focused and update both READMEs for user-facing changes. Put shared decisions in the skill entry, optional procedures in references and sample conversations in `examples/`. Explain new dependencies. Try the prompt and a contrasting case in a disposable workspace. For persistence changes, check duplicate submissions, read-only mode and simulated answers. Include the results in your PR for maintainer review.

## 检查 · Checks

已安装 Codex skill-creator 且 Python 可导入 PyYAML 时，可用其 `scripts/quick_validate.py` 分别检查两个技能目录。用下列命令从仓库根目录检查可发现性。

With Codex skill-creator and PyYAML available, run its `scripts/quick_validate.py` on each skill directory. From the repository root, check discovery with the following command.

```sh
npx skills add . --list
```

如果修改了技能 Markdown，用 `tiktoken` 的 `o200k_base` 对 LF 换行的 UTF-8 文件逐个计数，更新两份 README 中的测量值。

For edits to skill Markdown, count each UTF-8 file with LF line endings using `tiktoken` and `o200k_base`. Refresh the measurements in both READMEs.

## 跨情境验收 · Transfer checks

改动教学方法时，请给出原任务和一项有区分力的变化。检查换背景后能否找到共性，或条件改变后能否放弃旧方法。开放任务用同一标准评估两条合理路径，标出未验证的假设。请记录实际观察，不用一次演示推断长期学习效果。

For a teaching change, provide the original task and a variation that can expose a mistaken choice. Check for a shared principle in a new setting or a changed condition that rules out the old method. For open tasks, compare two reasonable paths using the same criteria and identify untested assumptions. Report observed behavior without inferring long-term learning gains from a single trial.

## 理工科示例 · STEM examples

请写清前提、符号、适用范围和一条独立核验途径。证明题检查方向与反例，模型题检查单位、初边值和极限，程序题附最小失败输入和复现环境。将实测、仿真和理论预测分开。不要用未公开的试卷或个人错题作为公共样例。

State assumptions, notation, scope and an independent check. Test proof directions, model units and boundary conditions, or provide a minimal failing input and the compiler settings. Distinguish measurement, simulation and theory. Use original public examples.
