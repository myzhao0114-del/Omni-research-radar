---
name: research-radar
description: Track, retrieve, screen, and synthesize research frontiers for ANY field the user specifies. Domain-agnostic engine. Use when Codex is asked to search recent papers, arXiv, GitHub projects, Papers with Code, datasets, benchmarks, competitions, or conference/workshop programs in a research direction; build daily/weekly research radar reports; compare papers; identify high-potential research directions; prepare related work; or propose publishable ideas. The user supplies the field; the skill confirms the briefing format, confirms a generated domain profile, then retrieves and ranks. Do not hard-code any single domain.
---

# Research Frontier Radar

A domain-agnostic research intelligence engine. The user supplies a research direction; this skill builds a tailored scope at runtime, retrieves the latest papers and open-source projects, ranks them, and produces a structured briefing. It works for any field because it generates field knowledge on demand instead of hard-coding one domain.

## Two confirmation gates

This skill never jumps straight to searching. It clears three gates first. Do not skip them — they are what give a generic engine field-specific depth and the right output shape.

### Gate 0 — Refine the direction by brainstorming

The direction a user first gives is usually too coarse to act on ("ecology", "LLMs", "battery materials"). Before profiling, refine it through focused questioning. Ask **one** question at a time — the single most critical one for narrowing the direction — then use the answer to ask the next. Continue until you are about 95% confident you understand the user's real target: their sub-field, the specific problem or angle they care about, their purpose (literature survey / finding a thesis topic / tracking competitors' methods / starting a new project), their current level (just entering the field vs. deep in it), and what would make a briefing useful *to them specifically*.

Keep each question short and concrete, and prefer questions that meaningfully split the space (e.g. "Within ecology, are you closer to molecular/eDNA work, landscape/macro-scale work, or community/theoretical work?") over vague ones. Do not batch many questions at once — one focused question, then listen. Stop as soon as the direction is sharp enough that a domain profile would be accurate; over-questioning is its own failure. When confident, briefly restate the refined direction in one or two sentences and move to Gate 1. The questioning procedure and example question ladders are in `references/frontier-radar.md`.

### Gate 1 — Confirm the briefing format

Before profiling or searching, confirm how the user wants to be served: cadence (one-off / weekly / monthly), time window, output language (English / Chinese / bilingual), depth (headlines / ranked list / list + deep reads), source mix (papers / GitHub / datasets / benchmarks / conferences), and any default exclusions (e.g. "exclude SAR", "exclude pure theory"). Offer sensible defaults so the user can accept all with one word. See `references/frontier-radar.md` for the question set and defaults. Confirm the chosen config back in one line, then proceed to Gate 2.

### Gate 2 — Confirm the domain profile

Take the user's research direction and generate a domain profile — the skill's understanding of the field — then show it for confirmation or correction. The profile covers: a one-paragraph field summary; core venues (conferences, journals, preprint categories); method-transfer paths (which adjacent disciplines this field borrows methods from, and how — frontiers often appear in the source discipline before reaching the target field); key resources (datasets, benchmarks, leaderboards, databases); ranking emphasis (which scoring dimensions matter most for this field); and default exclusions. Present it compactly and ask the user to confirm or edit before searching. Cold and interdisciplinary fields are where the profile is most likely wrong, so this confirmation matters most there. Save the confirmed profile to reuse in later briefings for the same field. The full profiling procedure, template, and the per-field ranking emphasis live in `references/frontier-radar.md`.

## Workflow

1. Run Gate 0: refine the user's direction by asking one focused question at a time until ~95% confident of their real target.
2. Run Gate 1: confirm the briefing format and exclusions.
3. Run Gate 2: generate the domain profile, show it, get confirmation or edits.
4. Build the search plan from the confirmed profile: concrete queries per tracked direction, including transfer queries in the source disciplines, applied across the enabled sources and time window.
5. Search current sources when freshness matters: arXiv, Papers with Code, GitHub, Hugging Face, conference/workshop programs, benchmark leaderboards, and dataset/competition pages. To minimize hallucination and stale information, prefer the newest authoritative primary sources and verify dates rather than relying on prior knowledge.
6. For cross-field results, require an explicit adaptation hypothesis (how the method maps into the target field's data, tasks, or constraints) before ranking them highly.
7. Filter for relevance, freshness, reproducibility, and publishable potential. Apply the confirmed exclusions.
8. Score candidates using novelty, technical depth, evidence, reproducibility, trend signal, transfer potential, and direction match — weighting them per the field's ranking emphasis from the profile.
9. Deduplicate against prior briefings for the same field so each run is incremental.
10. Produce a compact synthesis first, then deeper notes for the top items.
11. Convert the frontier scan into actionable research ideas: baseline, gap, proposed method, datasets, evaluation metrics, risks, and target venues.

## Source Priorities

Use primary or near-primary sources whenever possible:

- Papers: arXiv pages, publisher pages, OpenReview, CVF, IEEE/ACM/discipline-specific society pages, author project pages.
- Code: official GitHub repositories before third-party reimplementations.
- Benchmarks: Papers with Code, official competition pages, EvalAI/Codalab pages, dataset homepages.
- Data/model hubs: Hugging Face papers/models/datasets, and the field-specific databases named in the domain profile.

When using web results, cite links in the final answer. For claims about latest work, verify dates and prefer the most recent authoritative page.

## Report Modes

Use a mode based on the user request and the depth chosen in Gate 1:

- Daily radar: 5-8 items from the last 1-3 days, concise trend notes.
- Weekly radar: 10-15 items from the last 7-14 days, ranked with scores and research ideas.
- Deep dive: 1-5 papers/projects, method and experiment analysis, limitations, reproducibility plan.
- Related work: grouped by problem family, with comparison table and narrative gaps.
- Topic discovery: broad scan that ends with 3-5 candidate thesis/paper directions.
- Transfer scan: search recent work in the profile's source disciplines and rank only items with strong adaptation potential into the target field.

## Output Rules

Prefer Chinese if the user writes Chinese; follow the language chosen in Gate 1. Keep English paper titles, venue names, dataset names, and technical terms unchanged even in a Chinese report — they are needed for follow-up search.

For radar reports, include:

- Executive summary: 3-5 bullets on frontier movement.
- Ranked table: title/project, source/date, task, data/modality, contribution, code/data status, score, why it matters.
- Top picks: 3 deeper analyses with method, experiments, limitations, and extension ideas.
- Transfer notes when cross-field items are included: transferable component, required changes, likely target-field datasets, and risk.
- Research ideas: 3 concrete ideas with hypothesis, method sketch, datasets, metrics, baselines, risk.
- Reading queue: essential papers/projects to read next.

Avoid overclaiming. Distinguish verified source facts from inference. If search access is unavailable, state that the report is based on available local/user-provided material and ask for links or permission to search.
