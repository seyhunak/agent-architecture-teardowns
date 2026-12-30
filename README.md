# Agent architecture teardowns

Sixteen common industry bottlenecks, each re-engineered as a multi-agent AI workflow. Every post diagrams the manual process beside the agent architecture, then shows the exact agents, models, human checkpoints, failure modes, evaluation plan and **API costs worked out from Claude list prices**.

| process | summary |
|---|---|
| [Adverse event cases](posts/adverse-event-case-processing-agent-workflow.md) | Processing 1,500 adverse event cases a month with six Claude agents costs about $182 a month in API fees, modelled to save around 1,600 pharmacovigilance hours. |
| [AML alert triage](posts/aml-alert-triage-agent-workflow.md) | A six-agent workflow that prepares AML alerts for analyst decision at about 6.5 cents of API cost each, cutting staff time from 60 to a modelled 17 minutes. |
| [Bank reconciliation](posts/bank-reconciliation-agent-workflow.md) | Reconciling 45,000 bank statement lines a month for a UAE group with rules and four Claude agents costs about $361 a month in API fees, modelled to save around 680 hours. |
| [Chargeback disputes](posts/chargeback-dispute-agent-workflow.md) | Handling 4,000 chargebacks a month with deterministic evidence code and four Claude agents costs about $176 a month in API fees, modelled to save around 1,400 analyst hours. |
| [Bank complaint handling](posts/complaint-handling-agent-workflow.md) | Seven agents prepare retail bank complaints for human sign-off at about 16 cents of API cost each, cutting staff time from 84 to a modelled 26 minutes. |
| [Contract review](posts/contract-review-agent-workflow.md) | Reviewing 400 inbound contracts a month against a negotiation playbook with four Claude agents costs about $53 a month in API fees, modelled to save around 440 legal hours. |
| [Expense audit](posts/expense-audit-agent-workflow.md) | Auditing 3,000 employee expense reports a month with four Claude agents costs about $90 a month in API fees, modelled to save around 1,130 hours of shared-service time. |
| [Freight invoice audit](posts/freight-invoice-audit-agent-workflow.md) | Auditing 25,000 carrier invoices a month with deterministic rating code and four Claude agents costs about $292 a month in API fees, modelled to save around 3,000 staff hours. |
| [HS code classification](posts/hs-code-classification-agent-workflow.md) | Classifying 3,000 new product lines a month with four Claude agents costs about $256 a month in API fees, modelled to save around 1,000 specialist hours. |
| [Claims intake (FNOL)](posts/insurance-claims-intake-agent-workflow.md) | Taking first notice of loss on 9,000 motor and home claims a month with five Claude agents costs about $2,517 a month in API fees, modelled to save around 4,200 hours. |
| [LC document checking](posts/lc-document-examination-agent-workflow.md) | Five Claude agents prepare letter of credit presentations for a checker's decision at about 31 cents of API cost each, cutting modelled staff time from 95 to 25 minutes. |
| [Lease abstraction](posts/lease-abstraction-agent-workflow.md) | A four-agent lease abstraction workflow for 120 leases a month costs about $81 a month in API calls and is modelled to save 380 staff hours. |
| [Prior authorization](posts/prior-authorization-agent-workflow.md) | Preparing 3,000 prior-authorization requests a month for a specialty practice with five Claude agents costs about $330 a month in API fees, modelled to save around 1,900 staff hours. |
| [Security questionnaires](posts/security-questionnaire-agent-workflow.md) | Drafting 80 security questionnaires a month from an approved answer library with four Claude agents costs about $118 a month in API fees, modelled to save 600 hours. |
| [SME credit memos](posts/sme-credit-memo-agent-workflow.md) | A six-agent workflow that prepares SME credit memos for committee at about $1.20 in API cost per application, cutting staff time from 13.5 hours to a modelled 2.5. |
| [Submission triage](posts/underwriting-submission-triage-agent-workflow.md) | Triaging 1,200 commercial property submissions a month for a London MGA with five Claude agents costs about $383 a month in API fees, modelled to save around 1,500 hours. |

![Lease abstraction: manual process beside the agent workflow](diagrams/lease-abstraction-agent-workflow.svg)

## What's in here

- `posts/`: the posts in Markdown.
- `diagrams/`: the before/after diagrams, as SVG, plus the JSON spec each one is drawn from.
- `scripts/render-diagrams.mjs`: redraws every SVG from its spec, with no dependencies (`node scripts/render-diagrams.mjs`).
- `BRIEF.md`: the template each post follows, so you can write your own.

## Honesty note

The firms are composites. The volumes are typical for each segment, and every cost is computed from Claude API list prices on 10 November 2026. Labour rates and volumes are stated assumptions. Check prices at https://platform.claude.com/docs/en/about-claude/pricing before you rely on them.

## Run your own numbers

The free tools at https://seyhunakyurek.com/tools are open source too: https://github.com/seyhunak/ai-buyer-tools

## License

Text and diagrams: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Seyhun Akyürek, https://seyhunakyurek.com". Scripts: MIT.

Written by [Seyhun Akyürek](https://seyhunakyurek.com). If you want this done on your own process, [get in touch](https://seyhunakyurek.com/contact).
