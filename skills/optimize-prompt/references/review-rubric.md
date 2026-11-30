# Reviewing a prompt

Read the prompt from the perspective of the model that will receive it. For each material finding, point to the wording, explain one concrete way the output could go wrong, and give the smallest repair. Check for competing interpretations, conflicting requirements, and missing inputs. Treat declared template variables as inputs supplied at run time. Compare the wording and nesting of those variables with the source when it is available.

For a comparison, give both drafts the same plausible input and assess them against the caller's stated goal. If that goal favors different drafts under different conditions, name the deciding condition. Describe predicted behavior as a prediction. Claim an observed outcome only when an example was actually run.

## Scoring on request

Award points within the following limits. Support deductions with a specific finding about the candidate.

| Dimension | Maximum | What earns the points |
| --- | ---: | --- |
| Task clarity | 30 | The recipient can identify the goal, scope, and expected outcome without choosing between materially different interpretations. |
| Information completeness | 30 | The required inputs, relevant context, and constraints are available or the prompt explains how to handle the gap. |
| Output format | 20 | The recipient can produce the requested artifact and honor its language, fields, literal variables, and limits. A plain sentence can earn full marks. |
| Improvement over the baseline | 20 | The revision fixes consequential defects in the supplied original while preserving what already worked. Added length alone earns no credit. |

Use the first three dimensions for a standalone prompt or for two independent alternatives. Show improvement as N/A in that case. When judging a revision against an identified original, include improvement. If the original already met the brief and the candidate retained it verbatim, use N/A for improvement.

Report the points earned and available, then round `100 × earned / available` to the nearest whole number. For example, 26 + 20 + 18 gives 64/80, or 80/100, for a standalone prompt. The score is an editorial judgment about the text. When the user requests only a number or a specific schema, use their format.
