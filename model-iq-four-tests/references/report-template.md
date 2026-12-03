# User-Facing Report Template

Use report version `mr-report-150-v4`. Keep the visible report to the local score summary and candidate result artifacts/images. Do not show audit fields, execution metadata, scoring breakdowns, timing, token usage, cost, or external benchmark comparisons. Keep internal scoring evidence for reproducibility. For targeted runs, include only requested tasks.

## Scores

| 测试 | 得分 |
|---|---:|
| 糖果 | `<weighted / 22.5>` |
| 鹈鹕 | `<weighted / 22.5>` |
| 秦始皇 | `<weighted / 60>` |
| 庞贝 | `<weighted / 45>` |
| **总分** | **`<score / 150 or incomplete>`** |

If a task was not run or invalid, write `未运行` or `无效` and mark the total `incomplete`.

## Results

- 糖果：`<answer/result in one short line>`
- 鹈鹕：`<inline preview or link to candidate HTML/SVG>`
- 秦始皇：`<inline preview or link to candidate SVG>`
- 庞贝：`<inline preview or link to candidate image/JSON>`

Show the actual candidate-generated visual artifacts inline when supported; otherwise provide direct links to the preserved files. Never redraw or alter candidate artifacts for presentation. For non-visual Candy, show the final answer and brief result only.
