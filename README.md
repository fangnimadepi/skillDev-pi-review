# 鲸研 · 测试大纲审查

给 Agent 一份项目任务书和一份测试大纲，生成项目经理人和 PI 可以直接阅读的中文 Markdown 报告。

**核心问题是，照大纲测完并判定通过，能否说明任务书里相应的要求已经达到？** 报告会逐项给出对照、依据位置和建议，并把需要向负责人确认的内容写成可直接发送的话。

[下载完整仓库 ZIP](https://github.com/fangnimadepi/skillDev-pi-review/archive/refs/heads/main.zip) · [使用介绍与判断树](pi-test-review/使用介绍.md) · [温柔版示例](pi-test-review/examples/gentle-report.md) · [复审示例](pi-test-review/examples/sample-report.md)

## 直接交给 Agent

把下面这段话和两份材料发给能读取仓库的 Agent。若 Agent 只能读本地文件，先下载 ZIP，解压后把里面的 `pi-test-review` 文件夹放进工作区。

> 请使用 https://github.com/fangnimadepi/skillDev-pi-review 中的 pi-test-review 技能。先读取 pi-test-review/SKILL.md，按其中的规则对照签字版任务书和本次测试大纲。给我一份 Markdown 简报，先说能否按方案推进，再列出需要跟项目负责人沟通的事项。

**给 Agent 的入口**是 [pi-test-review/SKILL.md](pi-test-review/SKILL.md)。请从技能目录读取 [设置](pi-test-review/settings.json) 和 [报告规则](pi-test-review/references/report.md)。用户只要求安装或介绍时，完成对应操作即可。收到项目材料并要求审查时再生成报告。

## 选择报告写法

默认自动判断。大纲基本对得上时，直接给出推进建议和简短提醒。遇到影响结论的差异时，列出原要求、差异及调整办法。

- **“这次温柔一点”** 采用温柔模式，合并一般提醒，保留会影响判断的事实和出处。
- **“按标准模式逐项列出”** 给出完整对照和分组建议，便于开会核查。
- **“以后默认用温柔模式”** 让 Agent 将技能目录下 `settings.json` 的 `mode` 设为 `gentle`。也可设为 `standard` 或恢复 `auto`。

使用当前会话模型，文档及扫描页的读取能力取决于所用 Agent。WorkBuddy、Codex、Antigravity（agy）、DeepSeek Harness 的加载方式见[使用介绍](pi-test-review/使用介绍.md)。
