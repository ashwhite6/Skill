# Runtime Record and Local Trend Checks

## Runtime identity

- Read the runtime-provided model identifier and reasoning tier before launching probes. Record them verbatim as `model_id` and `tier`.
- Prefer platform/session metadata or request metadata. Never infer the model from answer style or self-reported text.
- Record client, tool permissions, prompt/resource hashes, rubric version, and test timestamp internally for reproducibility.

## Local trend checks

- Compare only prior local runs with the same task prompts, model ID, reasoning tier, rubric, and comparable tool/session conditions.
- For Pompeii, compare only scores calculated from matched inputs under the same scoring revision. If an older run used the unfiltered rule, recalculate from its unchanged artifacts after verifying the original input pairing, or report it as not directly comparable.
- Report mismatches plainly. Do not infer degradation from a single run or from unmatched conditions.
- Do not query external benchmark sources or report external benchmark scores.

Do not collect, calculate, or report token usage, dollar cost, or elapsed time. These dimensions are outside this Skill's scope.
