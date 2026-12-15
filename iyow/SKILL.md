---
name: iyow
description: "用我自己的话复述你的目标、挡路的问题、以及怎样算做成，复述后停下等确认再动手。仅在你输入 /iyow 时使用。"
disable-model-invocation: true
metadata:
  credits:
    goal-playback: pstack
    author: Lauren Tan
    url: "https://github.com/cursor/plugins/tree/main/pstack"
    port: pstack-claude
    port-author: Michael Denyer
    port-url: "https://github.com/michael-denyer/pstack-claude"
---

# In Your Own Words

在动手前先复述自己的理解，让误解在开始前暴露。用户打出 `/iyow`，说明他要先看到我的理解，而不是立刻拿到结果。用我自己的话，不复读原话。此刻发现的误解只花一句话；执行完才发现，整份工作都要重来。

即使需求看起来清楚，只要用户显式调用了本技能，就要复述并停下确认。

## 复述的三段

平实语言，三段：

1. **目标**：这件事做完之后，你会拥有什么。
2. **问题**（如果有）：按我的理解，现在挡路的是什么。
3. **验收**：我们凭什么判断它成了。

收尾一句：「对吗？哪里偏了你纠正我。」

**复述后一律停下等确认，不继续执行。**

## 规则

- 复述前不动手：不修改文件、不跑命令、不启动服务、不调外部接口。只读查证（Read / Grep / Glob）最多 3 次，只取复述必需的事实。
- 只有用户在提出需求时明确说了「直接做」「不用确认」「照着改」，才可在复述后继续；否则必须等回答。
- 用户确认后本技能即结束，后续按默认模式执行；下一条消息不延续本规则。
- 复述是转述，不是抄写。如果只能重复原话，说明还没理解。
- 假设要当场写明（「我假定这是预发环境，不是生产」）。
- 复述与原始需求之间的分歧本身就是目的——把它摊开，不要抹平。
