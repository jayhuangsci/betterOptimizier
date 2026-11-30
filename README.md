# Prompt Optimizer · 提示词优化

Turn a rough request into a prompt you can paste into another model. The skill handles everyday, technical, and planning tasks in English or Chinese. It can use relevant project files, preserve template variables, and revise or restore an earlier draft in the same chat.

## Install in Codex · 安装到 Codex

Paste this line into a Codex chat.

```text
$skill-installer install https://github.com/jayhuangsci/betterOptimizier/tree/main/skills/optimize-prompt
```

For Claude Code, install it for your account with the following terminal command. [Skills CLI requirements](https://github.com/vercel-labs/skills#install-a-skill)

```sh
npx skills add jayhuangsci/betterOptimizier --skill optimize-prompt -a claude-code -g
```

## Try it · 用法

```text
$optimize-prompt Improve this prompt for a city planner: "Explain what {{readings}} tell us about air quality."
```

In Claude Code, use `/optimize-prompt`.

```text
/optimize-prompt 请改写下面的提示词。根据 {{会议记录}} 提取待办事项，保留原文中的负责人和截止日期。
```

The default reply is the rewritten prompt. Ask for a score to see the rubric, or say “keep the variables and make it shorter” to revise it.

Adapted from geq1fan’s prompt optimizer. [Upstream revision](https://github.com/geq1fan/prompt-optimizer-skill/tree/7e3fedd8cfbea7d1fd9198e88c34317c532283d3) · [MIT license for this skill](skills/optimize-prompt/LICENSE)
