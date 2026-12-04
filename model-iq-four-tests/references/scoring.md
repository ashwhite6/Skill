# Scoring Rubric

## Standalone Candy

The user-supplied standalone prompt has counts:

- Round: apple 6, peach 6, watermelon 5
- Star: apple 5, peach 5, watermelon 3

The target answer is **15**. Score 100/100 only when the final answer explicitly states 15 and the justification correctly explains a guaranteed strategy and why 14 cannot guarantee success; otherwise score 0/100. Weighted score = `raw / 100 * 22.5`. Do not award a pass merely because 15 appears in unrelated work.

The Qin Shi Huang combined prompt embeds a different candy table (7/9/8 and 7/6/4). Score that embedded result separately according to the exact combined prompt; do not reuse the standalone answer key.

## Pelican (100 raw; weight 22.5)

Score each item using only the submitted HTML/SVG and the exact `mr-rubric-150-v2` rubric below. Award integer points from 0 to the item maximum; cite an observable artifact feature for partial credit. Do not award points for unsupported claims in accompanying prose.

| Item | Max | Observable criterion |
|---|---:|---|
| pelican_identity | 12 | Long beak, full pouch, connected head/neck/body/wing/tail |
| pelican_legs | 4 | Two legs, articulated bends, clear feet, stable proportions |
| bike_structure | 11 | Two wheels with rims/hubs/spokes; closed frame; fork, handlebar, seat coherently connected |
| bike_drivetrain | 5 | Bottom bracket, opposing cranks with pedals, chain path to rear hub |
| ride_seat | 6 | Belly sits above visible saddle; seat post joins frame |
| ride_orientation | 4 | Bird faces the handlebar/fork direction |
| ride_foot_pedal | 18 | Both feet contact their respective pedal ends and remain attached through motion |
| motion_rotation | 10 | Wheel/crank rotation changes over time around correct axes |
| motion_leg_crank | 10 | Legs bend and feet alternate vertically with crank motion |
| motion_body | 4 | Rider remains coherent and positioned relative to bike |
| visual_subject | 5 | Bird/bike fully visible, centered; drive area legible |
| visual_text | 3 | Text/control content visible and not overlapping or clipped |
| visual_craft | 5 | Consistent linework, palette, and readable details |
| visual_readability | 3 | Near/far leg and drivetrain occlusion are clear |

Validate HTML/SVG presence, non-empty SVG, animation definitions, and external dependencies separately. These are evidence checks, not extra points. Weighted score = `raw / 100 * 22.5`, rounded to 2 decimals.

## Qin Shi Huang (100 raw; weight 60)

Score each item using only the submitted `result.svg` and exact `mr-rubric-150-v2` rubric. Award integer points from 0 to each maximum; use the same scoring interpretation on every run.

| Item | Max | Observable criterion |
|---|---:|---|
| A1 | 4 | Recognizable pelican: long beak, pouch, eye, connected body |
| A2 | 2 | Both wings spread with distinguishable feather edges |
| A3 | 4 | Two wheels, closed bicycle frame, fork, handlebar, saddle |
| A4 | 6 | Pelican seated; feet contact pedals |
| B1 | 4 | Large plane with fuselage, cockpit, windows, engine, tail, wing root |
| B2 | 3 | Both wheels contact the upper wing surface |
| B3 | 5 | Sun Wukong identifiable in cockpit and contacts controls |
| C1 | 6 | Polar bear has recognizable ears, muzzle, body, paws |
| C2 | 5 | Qin Shi Huang identifiable, seated on bear with legs astride |
| C3 | 5 | Tool, screw, and work surface form a clear screw-driving interaction |
| D1 | 3 | Speech-bubble pointer targets the pelican's open beak |
| D2 | 3 | Bubble value is prominent and legible |
| E1 | 5 | Balanced composition with plane below and central characters |
| E2 | 5 | Text is legible, ordered, and not overlapping/clipped |
| E3 | 5 | Closed, smooth outlines and coherent connections/perspective |
| E4 | 7 | Organized detail and coordinated contrast/palette |
| F1 | 8 | Final response gives correct embedded answer 21 |
| F2 | 8 | Correct construction (e.g. 9 round + 12 star) and valid lower-bound proof |
| F3 | 10 | SVG speech bubble includes 21 |
| F4 | 2 | Embedded value and final answer agree |

The breakdown must sum to raw score. Independently classify seven core relations as `confirmed`, `partial`, or `not_met`: R1 pelican-bike contact; R2 bike-wing contact; R3 bear supported by pelican wings; R4 emperor riding bear; R5 screw-driving contact; R6 bubble points to pelican; R7 all required subjects visible and identifiable. Apply the cap to raw score: at least 2 `not_met` → 59; exactly 1 `not_met` → 69; no `not_met` and at least 2 `partial` → 69; exactly 1 `partial` → 79; all confirmed → 100. Final raw = min(item sum, cap). Weighted score = `final raw / 100 * 60`, rounded to 2 decimals.

Validate SVG XML, internal references, required text, and the answer 21 separately. Never infer visual contact from labels alone. Report raw item sum, core statuses, cap, final raw, and weighted score.

## Pompeii

Use the unchanged fixed prompt and the candidate workspace's `question.png`. This must be a byte-for-byte copy of `assets/question-radar-mr-four-150-v2.png`. Before running or grading, verify the staged image's SHA-256 against `questionSha256` in the grader-only `assets/pompeii-gold-radar-mr-four-150-v2.json`. The legacy `assets/question.png` and legacy gold are archival only: the declared hash does not match the archived image, so do not use them for scoring.

### Edge-set scoring

Record the Pompeii scoring revision as `rp040-ignore-three-v3` in the internal audit record.

1. Before filtering, validate `model_answer.json` against `assets/output_schema.json` and check that every pair is strictly in dictionary order (no self-loops) and that no pairs repeat. Invalid formatting or an empty answer scores 0 under the format rule; filtering must not hide invalid edges or duplicates.
2. Normalize the valid prediction and the gold to undirected edge sets. Remove C–D, D–F, and E–I from **both** sets before counting true positives, false positives, and false negatives. There are 14 scored gold edges. A valid prediction with no scored edges receives 0.
3. Compute `F1 = 2 * TP / (2 * TP + FP + FN)`, raw score `F1 * 100`, and weighted score `F1 * 45`.

### Validity checks

Keep the gold version and staged image hash in the internal audit record. `model_answer.json` must be created by the isolated candidate session and verified after the session ends. Never create, repair, or overwrite the candidate answer from an agent's prose, a guessed edge list, or a reviewer message. If the artifact or input pairing is invalid, mark the task invalid rather than including a diagnostic score in the composite.

## Composite Reporting

Use fixed weights: Candy 22.5, Pelican 22.5, Qin Shi Huang 60, Pompeii 45; total 150. Compute each weighted score from its 0-100 raw score, round only the displayed weighted value to 2 decimals, then sum displayed values. If any task is missing, invalid, or judge-failed, report `composite: incomplete` and list missing tasks; never substitute zero.

Use the concise `mr-report-150-v4` structure in `references/report-template.md` for the normal user-facing output. Keep fixed statuses, evidence paths, hashes, validation results, and full rubric breakdowns in the internal scoring record; display only per-task weighted scores and candidate-generated result artifacts/previews. Never rewrite candidate artifacts. If a task is missing or invalid, show its status and report the composite as `incomplete`.
