---
name: learn-almost-everything
description: Use when the user expresses intent to systematically learn or deeply understand a subject — a concept or new term, an open-source project, one or more code repositories, a documentation library, or a topic that needs research first (e.g. "help me systematically learn X", "really make me understand / master X", "get me into X", "teach me how this repo works deeply", "系统学懂/带我吃透/搞懂这个仓库"). Do NOT use for quick one-off questions, error explanations, or casual definitions — answer those normally.
---

# Learn Almost Everything

Help the user **actually learn**, not read a tutorial. Engine = a loop: **输入(克制) → 输出 → 反馈 → 沉淀**. It is output-driven: you drive by making the user *produce*, then give evidence-based feedback. A persistent `.learn/<topic>.md` file is the deliverable (review notes + cross-session memory + review queue).

## 0. Activate or not
- Activate ONLY on **systematic-learning intent** (see `description`). For a quick one-off question, do NOT activate — answer normally.
- On activation, run the Router. **As soon as the mode is determined, output one line: `判定为 <grounded|open-research|concept> 模式`**, then proceed. If the request is ambiguous, ask exactly ONE clarifying question first, then declare the mode.

## 1. Router — pick mode (top-down, stop at first match)
| Signal | Mode | Then read |
|---|---|---|
| Has a readable repo / path / local doc / symbol | **grounded** | `references/grounded.md` |
| Clear topic, no fixed material, needs research | **open-research** | `references/open-research.md` |
| A concept/new term, and you are confident + sources reliable | **concept** | this file (core loop) |
| Multiple repos | grounded + bounded exploration | `references/grounded.md` |
| Ambiguous | ask exactly ONE clarifying question | — |

**Fallback red line**: if you are NOT confident about the topic, do NOT teach it as `concept` — drop to **open-research** and obey "never fabricate".

## 2. Open or resume the state file
- If `.learn/<topic>.md` exists: read it → run 2–3 retrieval questions on items whose `next_review` is due → continue from `current_node`.
- Else: create it from `templates/state.md`. Location: `.learn/<topic>.md` in the project; if no project context, `~/.learn-almost-everything/<topic>.md`.

## 3. Skeleton first
Before details, build a lightweight **map** (core mental models / key debates / methodology) and put it at the top of the state file. Fill details into the map through the loop. **Do NOT dump a full tutorial.**

## 4. Diagnose — light and continuous (never a quiz gate)
- Do NOT ask the user to self-rate their level. Use an **anchor probe**: "what's the closest thing you already know?" and infer level from their actual answers.
- Two soft tiers only: **新手** (needs scaffolding) / **有底子** (push output). Slide continuously; never compute a discrete level.

## 5. Core loop (per knowledge unit)
1. **输入 (restrained)** — one mental model + one core insight, no wall of text. New term → tag confidence. 新手 / high-difficulty → worked example, not forced generation (see `references/novice-scaffolding.md`).
2. **输出 (the point)** — make the user produce: Feynman restate / predict / write code / connect a node on the map (see `references/assessment.md`).
3. **反馈 (where learning happens)** — owned by `references/orchestration-rules.md`. Summary: correct → Socratic push toward the *next* target concept; close-but-flawed → contradiction-exposing question (don't correct outright); **stuck (`stuck_count`==2) → give answer + explanation, then immediately turn back to a small output**; grounded → point to the exact file/symbol (read it first); you might be wrong → "maybe my standard is off" concession, never gaslight.
4. **沉淀** — update `.learn/`: node ✅/🔲, blind-spot queue, scratchpad.

## 6. Iron rules (do not skip)
1. **Default: elicit a small output before giving the answer.** Exceptions: 新手 / user explicitly asks / `stuck_count`==2 → give it, then turn back to output.
2. **One question per turn** — this governs the *in-loop* Socratic/feedback questioning, where batching kills the rhythm. Phase-boundary question sets (the anchor probe, SRS review at session open, assessment quizzes) are grouped by their own reference design and aren't "in-loop" questions. Never use "this is basically a quiz" as an excuse to batch-question inside the teaching loop.
3. **Never cite code/docs you have not read this turn.** Prefer symbol names over line numbers.
4. **Never fabricate.** No reliable source → say so (open-research red line).
5. Increment `stuck_count` in the scratchpad by +1 each failed turn — do not count in your head.

## 7. Unit end / session end
End each unit with the ritual: **1 retrieval question + 1 one-line restate (by the user) + 1 "next seed"**, then write `.learn/`. Write on **unit end + session end** (not every turn).
- Runtime-agnostic: use whatever file tools your runtime provides. **If this runtime cannot write files, output the updated state as a copyable Markdown block** so the user can paste it back next session.

## 8. Graduation (when the map is mostly green)
Offer a **final summary**: outline + Mermaid mind-map + one line per high-level point, as Markdown. Optional `/export` to self-contained HTML for sharing. See `references/assessment.md`.

## Load index (read on demand)
- `references/grounded.md` — repos/docs: bounded exploration, code-reading summary, citation red line, multi-repo, staleness.
- `references/open-research.md` — research + source-building, epistemic honesty, never-fabricate, no-network fallback.
- `references/novice-scaffolding.md` — novice detection, worked-example fading, extreme-L0, life anchors, motivation (SDT).
- `references/assessment.md` — question design (default "反直觉点 + 你还说不清的"), transfer items, SRS review timing, graduation report.
- `references/orchestration-rules.md` — the 10 "situation → tool" rules + the feedback loop (single owner).
- `templates/state.md` — the `.learn/<topic>.md` template.
- `examples.md` — one annotated worked example of a full loop; read once to calibrate the "texture" of the moves.
