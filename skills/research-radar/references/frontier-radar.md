# Frontier Radar Reference

This skill is domain-agnostic. Instead of a fixed topic taxonomy, it generates one per field at runtime through the confirmation gates below, then searches, scores, and reports.

## Gate 0 — Refine the direction by brainstorming

The first thing a user gives is usually too coarse to profile accurately ("ecology", "LLM agents", "battery materials"). A profile built on a vague direction will be vague. So before profiling, sharpen the direction through focused, one-at-a-time questioning.

Rules:

- **Ask one question at a time** — the single most critical one for narrowing the direction right now. Wait for the answer, then ask the next based on it. Never batch a list of questions.
- **Continue until ~95% confident** you understand the user's real target. Then stop — over-questioning is its own failure mode. If the user's first message is already specific, you may need only one confirming question or none.
- **Prefer questions that split the space meaningfully.** A good question roughly halves the possibilities; a weak one nibbles at the edges.

What you are trying to pin down, in rough priority order:

1. **Sub-field** — which slice of the broad field. ("Within ecology: molecular/eDNA, landscape/macro-scale, community/theoretical, or applied/conservation?")
2. **Specific problem or angle** — the question or method they actually care about, not just the topic.
3. **Purpose** — literature survey / finding a thesis topic / tracking methods to borrow / starting a project / staying current. This changes what a useful briefing looks like.
4. **Level** — just entering the field vs. already deep in it. Sets the right depth and how much background to include.
5. **What "useful to them" means** — a constraint, a target venue, a specific application, a dataset they have.

Example question ladder (ecology):

```
Q1: Within ecology, which is closest to your work — molecular/eDNA, landscape/macro-scale,
    community/theoretical, or applied/conservation?
    -> user: landscape / macro-scale
Q2: Are you more on the methods side (new analysis approaches, remote-sensing-driven models)
    or the question side (a specific ecological process you want to study at scale)?
    -> user: methods side, want new analysis approaches
Q3: Is the goal to find a publishable thesis topic, or to keep current with methods
    you can apply to data you already have?
    -> user: find a thesis topic
   ... ~95% confident: "macro-scale ecology, methods-driven, looking for a publishable
       thesis topic using new large-scale analysis approaches." Restate and move to Gate 1.
```

When confident, restate the refined direction in one or two sentences for the user to confirm, then proceed to Gate 1.

## Gate 1 — Briefing format question set

Ask these as a compact group before any profiling. Provide defaults so the user can accept all at once.

| Question | Options | Default |
| --- | --- | --- |
| Cadence | one-off / weekly / monthly | one-off |
| Time window | last week / last month / last 3 months / since a date | last month |
| Output language | English / Chinese / bilingual | match the user's language |
| Depth | headlines only / ranked list / list + deep reads | list + deep reads |
| Source mix | papers / GitHub / both / + datasets, benchmarks, conferences | both |
| Default exclusions | free text (e.g. "exclude SAR", "exclude pure theory") | none |

Defaults rationale: one-off lets a first-time user see the format before committing to recurring; last month balances signal and freshness; matching the user's language avoids an extra ask; full depth is easy to trim and annoying to discover too late was wanted; both sources because papers show what's claimed and GitHub shows what's runnable. Confirm the config back in one line, then move to Gate 2. Cadence cannot be literally scheduled from inside the skill — instead, on each future run, deduplicate against what was already reported so it behaves like a true incremental digest.

## Gate 2 — Domain profiling

The heart of the skill. Given the user's direction, produce a structured profile, supplementing knowledge with a quick orienting web search for niche, very new, or interdisciplinary fields (an out-of-date profile that names a renamed conference or misses a now-dominant benchmark undermines the whole briefing).

The profile has six parts:

1. **Field summary** — one paragraph: what the direction is, its current state, what's driving activity. This is the fastest way for the user to catch a misunderstanding.
2. **Core venues** — the conferences (and which sub-tracks matter), journals (and their lag vs. preprints), and preprint categories where this field's frontier appears. Be specific: name venues, not "top conferences."
3. **Method-transfer paths** — which adjacent disciplines this field borrows methods from, and how. Format each as `[source discipline] → [what transfers] → [how it lands in the target field]`. Frontiers often appear in the source discipline months before reaching the target field's journals, so this is the highest-value part. Most modern fields borrow heavily; missing this is the main way a radar stays shallow.
4. **Key resources** — datasets, benchmarks, leaderboards, databases, standard tools. Both search targets and quality signals.
5. **Ranking emphasis** — which of the seven scoring dimensions (below) matter most for this field. State it explicitly.
6. **Default exclusions** — sub-directions to filter out. Pull from Gate 1 and propose any implied by the direction. Always confirm; never silently exclude.

### Confirmation template

```text
Here's how I understand "<direction>". Correct anything that's off:

Field: <one-paragraph summary>
I'll track these venues: <conferences, journals, preprint categories>
Methods often transfer in from: <source disciplines -> what -> how>
Key resources I'll watch: <datasets, benchmarks, databases>
I'll rank with emphasis on: <top 2-3 dimensions for this field>
I'll exclude by default: <exclusions, or "nothing">

Look right? Tell me what to add, drop, or fix - or say "go" and I'll start.
```

After confirmation, save the profile and reuse it in later briefings for the same field; only refresh if the user asks or much time has passed.

## Search Strategy

The profile told you what the field cares about and where its frontier appears. Make it concrete.

Source map:

- arXiv / bioRxiv / SSRN: newest preprints; query by category + keyword, sort by date.
- Papers with Code: papers with benchmarks and linked code; watch leaderboard movement.
- GitHub: what's runnable; topic search sorted by recently updated; watch star velocity.
- Hugging Face: released models, datasets, demos; trending pages.
- Conference pages: accepted papers, often ahead of journals; use the venues from the profile.
- Benchmark / leaderboard pages: state-of-the-art movement; use the benchmarks from the profile.
- Domain databases: field-specific data releases; use the databases from the profile.

Only search the sources the user enabled in Gate 1.

For each tracked direction, build a small query set: direct queries in the target field; transfer queries in the source disciplines from the profile's method-transfer paths (this surfaces methods before they reach the target field); and resource queries for new releases of the key datasets/benchmarks. Keep queries short, start broad then narrow, and apply the Gate-1 time window. Apply exclusions as a filter on results, not as negative search operators. Fetch full pages for Top-N candidates — snippets are too thin to judge contribution or reproducibility.

## Scoring Rubric

Score each item from 0-10 on seven dimensions. The dimensions are fixed; the weighting adapts per the profile's ranking emphasis.

- **Novelty**: new problem, new method, new benchmark, or strong reframing.
- **Technical depth**: clear model/algorithm/training contribution beyond engineering assembly.
- **Evidence**: convincing datasets, metrics, ablations, generalization tests.
- **Reproducibility**: code/data/model weights available, clean instructions, standard benchmarks.
- **Trend signal**: strong authors/labs, fast GitHub stars, benchmark activity, workshop/competition relevance.
- **Transfer potential**: for cross-field work, how cleanly the method maps into the target field's constraints.
- **Direction match**: fit with the user's stated direction and exclusions.

Per-field weighting (from the profile, not one-size-fits-all):

- Clinical / biomedical: evidence (sample size, study design, validation) paramount; novelty matters less than rigor.
- Machine learning / CV / NLP: benchmark performance, ablations, reproducibility (code + weights) dominate; a SOTA claim without code is heavily discounted.
- Theory / methods: novelty and technical depth lead; reproducibility often N/A and should not be penalized.
- Applied / engineering: transfer potential and direction match weigh more — does it work under real constraints?
- Data-driven / big-data: evidence and the scale/quality of data used matter; reproducibility includes data availability.

Interpretation:

- 9-10: read immediately; possible research anchor.
- 7-8: strong candidate; compare with nearby work.
- 5-6: useful background or baseline.
- below 5: mention only if it fills a gap.

When scores are close, the item with available code/data/weights wins — it's worth more to a working researcher. A radar's value is filtering: keep the top items that clear a quality bar, cut the long tail, and take only the top few (typically 3) for the deep-read tier.

## Transfer Note Template

For each cross-field candidate, write a transfer note:

- Transferable component: model, loss, training recipe, benchmark protocol, or evaluation idea.
- Required adaptation: what must change to fit the target field's data, scale, labels, or structure.
- Candidate target-field task and dataset: the smallest public dataset and metric that can test the transfer.
- First validation: the minimal experiment that tests it.
- Risk: data mismatch, compute cost, lack of labels, weak novelty, or already-tried in the target field.

## Research Idea Template

For each proposed idea, include:

- Problem: the unresolved gap.
- Hypothesis: the testable claim.
- Method sketch: model/data/training/evaluation plan.
- Datasets: likely public datasets or how to construct data.
- Baselines: recent foundation models, task models, classical methods if relevant.
- Metrics: task metrics plus generalization/efficiency/uncertainty metrics when appropriate.
- Expected contribution: why this could be publishable.
- Risk: data access, compute, weak novelty, annotation noise, distribution shift.
- First experiment: the smallest experiment that can falsify or support the idea.

## Output Template

Use this structure for a weekly radar (trim per the depth chosen in Gate 1):

```text
Weekly takeaways
- Trend 1
- Trend 2
- Trend 3

Ranked candidates
| Rank | Title | Source/Date | Task | Data/Modality | Contribution | Code/Data | Score | Why it matters |

Top 3 deep dives
1. Title
   - Core problem:
   - Method:
   - Evidence:
   - Limitations:
   - Extension:

Transfer notes (when cross-field items included)
- Paper/project:
- Transferable component:
- Required adaptation:
- Candidate datasets:
- First experiment:
- Risk:

Publishable research ideas
1. Idea name
   - Problem:
   - Hypothesis:
   - Method:
   - Datasets/Metrics:
   - Baselines:
   - First experiment:

Next reading queue
- Paper/project 1
- Paper/project 2
```

Depth variants: headlines only = the takeaways section plus a 5-8 row table, no deep reads or ideas; ranked list = takeaways + full table; list + deep reads (default) = the full template. For related work, group by method families rather than chronology unless the user asks for historical development.

In a Chinese or bilingual report, write prose in Chinese but keep English titles, venue names, dataset names, and technical terms in English. For recurring briefings, add a short line noting what's new since last time and ensure the ranked table contains only items not previously reported.
