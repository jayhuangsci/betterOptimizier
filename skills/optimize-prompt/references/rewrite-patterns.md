# Worked rewrites

Use these examples to see which details belong in the prompt. Each rewrite keeps the downstream task for the model that receives it.

## A project term with a local meaning

**Draft**

> Explain how this repo decides a reading is stale. This is for operators.

Suppose the referenced documentation identifies `config/monitor.yml` and defines `stale_after_s` as seconds since the last accepted reading. Those two facts let the prompt travel with its context.

**Rewrite**

> Explain to an operator how this project decides a reading is stale. Use the definition in `config/monitor.yml`, where `stale_after_s` measures seconds since the last accepted reading. Explain which event starts the clock and where the operator can check the configured threshold.

The exact threshold can vary by deployment. Including a made-up value would change the answer.

## A structured response in another language

**Draft**

> Give me JSON for each article in {{articles}}. Fields are title and finding. Keep the title as printed, write the finding in Chinese, and use null for missing info.

**Rewrite**

> Read {{articles}} and return a JSON array in article order. For each article, copy its printed title into `title` and summarize its stated finding in Chinese in `finding`. Use JSON `null` for either field when the article omits that information. Output the array alone.

The prompt stays in English. Its field names, missing-value convention, and requested language for the finding survive the rewrite.

## A plan with a real dependency

**原稿**

> 给 {{team}} 写个两周的接口迁移计划。新接口通过验收才能停用旧接口。

**改写**

> 为 {{team}} 制定为期两周的接口迁移计划。按依赖顺序列出各阶段的工作和完成条件，说明如何验收新接口，并将通过验收列为停用旧接口的前提。标出排期前仍需团队确认的信息。

The acceptance decision establishes the order. The team can supply staffing and calendar dates when those details become available.
