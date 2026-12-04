---
name: model-iq-four-tests
description: Runs a low-token or full four-task model capability check: candy reasoning, pelican SVG animation, Qin Shi Huang complex SVG instruction following, and Pompeii fragment adjacency. Use when asked to run these four IQ probes or compare local runs.
agent_created: true
---

# Four-Task Model IQ Check

## Purpose

Run the four supplied probes by default, preserve comparable conditions, and report observed task performance without claiming that a single score proves model identity or degradation. Use the bundled exact prompts and Pompeii image/schema; do not recreate or paraphrase test prompts.

## Modes

- **Default:** Run Candy, Pelican, Qin Shi Huang, and Pompeii in fresh isolated sessions.
- **Quick:** Run Candy only, and only when explicitly requested.
- **Targeted:** Run only requested tasks, each in a fresh isolated session.
- **Trend:** Compare local runs using the same prompt, model, tier, client, tools, and session conditions; state mismatches instead of attributing them to degradation.

## Execution

1. Treat "测智"、"执行一次测智"、"跑一遍测智" as Default; treat "快速测"、"低 token 测"、"省钱测"、"只测糖果题" as Quick.
2. Use exact bundled prompts and dependencies. Do not hint, paraphrase, disclose scoring, or reuse unrelated context.
3. Run at most **2 candidate subagents concurrently**. For four tasks, use two batches of at most two; wait for a batch to finish and verify its artifacts before starting the next. Never exceed this cap when retrying or resuming.
4. Give each task a fresh isolated session and directory. Let the candidate create its own required artifacts. Never fabricate, repair, or overwrite an answer from prose.
5. If an input is missing or the candidate fails without a valid artifact, mark the task **not run**. If an agent reports a transport failure, inspect the designated output file; count it only if the file exists and passes validation.
6. Keep Candy replies concise. Let SVG tasks produce the complete requested artifact. Do not execute generated code or grant network access; inspect only the task directory.
7. Validate artifacts, then score using `references/scoring.md`. Report results separately from any inference; a degradation claim requires matched, replicated results.

## Runtime identity

- Before launching any probe, read and record the runtime-provided `model_id`, reasoning `tier`, client, tool permissions, and timestamp. Prefer platform/session/request metadata; never infer identity from answer text.
- Do not collect, calculate, or compare token usage, dollar cost, or elapsed time. These dimensions are outside this Skill's reporting scope.

## Scoring and Reporting

- Apply `references/scoring.md` exactly. Record deterministic evidence separately from fixed-rubric visual judgments; do not award points from unsupported prose.
- Use `mr-four-150-v2` weights and `mr-rubric-150-v2`; do not present the composite as IQ or a universal ranking.
- Use `references/report-template.md` for the concise user-facing report: per-task weighted scores and candidate-generated visual result artifacts/previews. Do not query or compare external benchmark scores.
- Keep run metadata, integrity checks, rubric breakdowns, hashes, and validation evidence internally for reproducibility; do not display them in the normal report unless asked.
- For image-based scores, record the input image and matching gold version internally. Keep candidate artifacts unchanged and preserve their paths; show actual artifact previews or direct file links in the report.
- Mark unrun or invalid tasks and mark the composite incomplete. Do not collect or report token usage, cost, or elapsed time.

## Bundled Prompt Resources

Read `references/prompts.md` for filenames and dependencies. Copy prompts verbatim. For fixed Pompeii, copy `assets/question-radar-mr-four-150-v2.png` byte-for-byte to `question.png` at the root of the isolated candidate workspace. Supply the exact task prompt and `output_schema.json`. Verify the staged image hash before launching; keep the gold, rubric, and full skill bundle outside the candidate workspace and context. Score using `references/scoring.md`.
