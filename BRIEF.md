# Brief: agent-architecture teardown posts

Shared brief for the "How I would design …" series in `content/blog/`. Each post takes one well-known industry bottleneck, diagrams the manual process beside a multi-agent workflow, and shows the exact architecture and API costs.

## Files you write (and nothing else)

1. `content/blog/<slug>.md`: the post.
2. `content/blog/diagrams/<slug>.json`: the before/after diagram spec. Copy the shape of `scripts/diagram-spec.example.json`:
   - `before.steps[]` has `{ actor, task, minutes }`.
   - `after.steps[]` has `{ agent, kind: "agent" | "human" | "system", model?, task }`.
   - `title` and `label` are lowercase.
   - Each side has 5–9 steps.
   - Keep `task` under about 110 characters (it wraps to two lines of 62).
   - `model` is a short name such as "Sonnet 5.5" or "Haiku 5.5".
   - `kind: "system"` is deterministic code (OCR, rules, API calls). `kind: "human"` is a person's checkpoint.
3. Then run `node scripts/render-diagrams.mjs` from the repo root. It writes `public/blog/diagrams/<slug>.svg` and fails loudly if the spec is wrong.

Don't touch any other file.

## Front matter

```yaml
---
title: "How I would design <process> as an agent workflow: the architecture and the API costs"
date: 2026-11-10
summary: <one sentence, under 200 characters: "<Doing N things> a month with <n> Claude agents costs about $X a month in API fees, modelled to save around H hours.">
short_title: "<Process>: agent architecture and API costs"   # 60 characters max: <title>, og:title, the social card
description: "<the summary cut to 125 characters max>"        # meta and social description
tags: [agent-architecture, <industry>, <process>, api-costs]
---
```

## Honesty rule (non-negotiable)

These are reference architectures on a representative workload, not a named client's results.

- Right under the intro, write one plain sentence saying so, for example: "The volumes, minutes and hourly rates are example assumptions, so replace them with your own. API costs are computed from Claude API list prices on 10 November 2026."
- Never describe a company, real or invented ("the firm here is…"). Explain how to design the workflow, and give the volumes as a worked example ("As a worked example, take 1,500 cases a month…").
- End that paragraph with a disclaimer that fits the topic, for example: "This is general information, not legal or compliance advice."
- Never write as if the design is running ("I track", "I rebuilt"), and never call it autonomous.
- If a design tracks results per person, say that this is workplace monitoring and that privacy and employment rules apply.
- If anything is paid or sent without a person's approval, say it is an exception and name the limits.
- Never invent client names, quotes, or "we saved X" claims as fact. Use "modelled" and "expected".
- Labour rates and volumes are stated assumptions, with the region named.

## Structure (use these `##` headings, lowercase)

The post is about 1,800–2,600 words of markdown. No raw HTML: it gets stripped. GFM tables are fine.

1. Intro: 2–3 short paragraphs. Name the bottleneck, who suffers it, and the volume assumption (for example, 120 leases a month).
2. The honesty sentence.
3. `## the process today`
   - The diagram, as `![<descriptive alt text naming both sides>](/blog/diagrams/<slug>.svg)`.
   - A table of the manual steps with columns `step | who | minutes`.
   - One paragraph on where the time and the errors actually come from.
4. `## the agent architecture`
   - One subsection (`###`) per agent. For each: its job, the model and why that tier, its inputs, outputs and tools (which systems or APIs it calls), and its guardrails.
   - Say which steps are deterministic code and not an LLM.
   - The orchestration pattern: a pipeline, an orchestrator with workers, or a router. Say why.
   - Where the human checkpoints sit and what triggers escalation (confidence thresholds, value limits, policy rules).
5. `## the exact flow`: a numbered list, end to end, including retries and failure handling.
6. `## the api costs`
   - A table per unit of work (one lease, one claim, …) with columns `agent | model | input tokens | cached input tokens | output tokens | cost per unit`, ending in a bold `**Total per <unit>**` row. Then the monthly total at the stated volume.
   - Column convention (one meaning across every post):
     - `input tokens` is **uncached input only**, billed at the base input rate. Never include the cached prefix in it.
     - `cached input tokens` is the cached prefix, billed at the cache-read rate, with cache writes amortised into it (for example "one write per 20 calls", an effective blended rate stated in the prose).
     - When a post prices cache writes per call instead of amortising them (a tool loop, or a batch with no assumed hits), show them in the input column as `N + M write`; the cached column then holds cache reads only.
     - Put this line directly under every cost table, word for word: `Columns: *input tokens* is uncached input at the base rate, plus any cache writes shown as "+ N write" at the write rate; *cached input tokens* is the cached prefix at the cache-read rate, with any cache writes not shown in the input column amortised into it.`
   - Show the arithmetic once in prose for one row.
   - Apply prompt caching where a stable system prompt or policy document repeats. Cache reads are billed at the cache-read rate; amortise the cache writes.
   - Apply the Batch API (50% off every token class) only to steps that can wait hours, and say which ones.
   - Then a short table with the header `item | monthly`: `Claude API (all agents)`, other running costs labelled `(estimate)` (OCR, hosting, storage, observability), a bold `**Total running cost**` row, staff time today and after, a bold `**Modelled hours saved**` row in hours, and `Labour value at $N/hour`.
   - OCR is priced at $1.50 per 1,000 pages ($0.0015 a page) unless the post says why it differs.
   - Compute every number with `node -e` before writing it, and make sure totals add up.
7. `## what it will get wrong`: concrete failure modes and how each is caught.
8. `## how you know it works`: an evaluation plan with a golden set, its size, the metrics (field-level accuracy, escalation rate, cycle time), and the acceptance bar before go-live.
9. `## the build plan`: a week-by-week plan, 6–10 weeks, for pilot to production.
10. `## run your own numbers`: link the free tools.
    - Link `/tools/ai-token-cost-estimator` with query params that pre-fill this post's workload: `?model=<model id>&requests=<API calls per month>&input=<avg input tokens>&output=<avg output tokens>&cached=<% of input cached>&batch=<% of calls batched>&writes=<cache writes per month>`. The estimator's `input` is total input per call, including the cached share (unlike the cost table's column).
    - The estimator prices every call at one model. Say which model the link uses and state the figure it shows next to the table's total. If an Opus step is the largest line, add a second link that prices that step alone with `model=claude-opus-5-5`, and give both figures.
    - Link one other relevant tool: `/tools/agent-workflow-fit-scorer`, `/tools/ai-build-vs-buy-calculator`, `/tools/ai-accuracy-proof-calculator`, or `/tools/eu-ai-act-compliance-auditor`.
    - Close with one line pointing to `/contact`.

## Prices (USD per million tokens, Claude API list, checked 2026-11-10)

| model | id | input | 5-min cache write | cache read | output |
|---|---|---|---|---|---|
| Claude Opus 5.5 | claude-opus-5-5 | 4.00 | 5.00 | 0.20 | 20.00 |
| Claude Sonnet 5.5 | claude-sonnet-5-5 | 2.00 | 2.50 | 0.10 | 10.00 |
| Claude Haiku 5.5 (prompts ≤100K tokens) | claude-haiku-5-5 | 0.10 | 0.125 | 0.01 | 0.50 |
| Claude Haiku 5.5 (prompts >100K tokens) | claude-haiku-5-5 | 0.50 | 0.625 | 0.05 | 2.50 |
| Claude Fable 5.2 | claude-fable-5-2 | 8.00 | 10.00 | 0.20 | 40.00 |

The Batch API takes 50% off every token class. Thinking tokens bill as output; include a realistic allowance for them. Use Opus 5.5 for judgement-heavy steps, Sonnet 5.5 for extraction and drafting, and Haiku 5.5 for classification and routing. Use Fable 5.2 only if a step genuinely needs it.

## Style

- Plain, direct, how-to voice. Short sentences. Sentence case in body copy, lowercase headings.
- No hype words: revolutionary, game-changer, unlock, seamless, leverage, cutting-edge.
- No emoji. No em-dash chains.
- Never name a real company, client, vendor or product. Describe systems by category only: "the property management system", "the ERP", "a cloud OCR service", "the card networks", "your licensed catastrophe model". Write to the reader: "your policy", not "the firm's policy". Laws, regulators, public bodies and open standards (GDPR, the EU AI Act, FATF, ISO 20022, X12, HL7 FHIR, MedDRA) may be named. The one product the series is about, the Claude API and its models, stays named. Don't claim integrations that don't exist.
- Regulatory mentions must be accurate and hedged. Name the regulation (for example HIPAA, GDPR, the EU AI Act, or CMS-0057-F for US prior authorization) only where you are confident it applies.
