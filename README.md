# ShopNest Global Support Ticket Analysis System

A 4-stage **n8n** workflow powered by **GPT-4.1** that turns raw, unstructured ShopNest Global support tickets into a clean summary, a policy-grounded customer response, and automated LLM-as-a-Judge quality scores — end to end, no human triage required.

Built for UT Austin's *AI Agents and Generative AI for Business Applications* program. Final submission scored **60/60**.

## Business Context

ShopNest Global is a large-scale e-commerce platform operating in 30+ countries with 50M+ active customers and 2,000+ human support agents working 24/7 across the US, Europe, India, and Southeast Asia. The platform processes 200,000+ orders per day across electronics, fashion, groceries, and home appliances.

**Problem:** Every order carries risk of delivery delay, payment failure, wrong item, or return — and each of those generates a support ticket. Real tickets are messy: some are overloaded with irrelevant emotional detail, some use shorthand/abbreviations, some are a single sparse sentence ("refund not received"). Agents spend 2–3 minutes per ticket just decoding the issue before resolution work even starts. During peak periods (sales events, holidays, logistics disruptions), ticket volume spikes from ~5,000/day to ~15,000/day, amplifying the inefficiency and driving agent fatigue and inconsistent response quality.

**Objective (POC):** An AI ticket-intelligence system that (1) summarizes raw tickets into a clean, factual summary for agents, (2) drafts a professional, empathetic, policy-grounded customer response with a clear next step, and (3) evaluates both outputs automatically against task-specific rubrics — giving the business measurable, auditable quality signal before considering a broader rollout.

## Architecture

Single n8n workflow, sequential 4-stage pipeline, GPT-4.1 throughout:

```
Manual Trigger
    │
    ▼
Load Support Ticket Dataset (support_ticket_data.csv, 30 tickets)
    │
    ▼
Extract Ticket Data
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│ 1. Ticket Summarization                                 │
│    GPT-4.1 · temp 0.2 · max 150 tokens                  │
│    Rules: 2-3 sentences, preserve facts, strip emotional │
│    language, name the order/payment/delivery/refund      │
│    issue explicitly, no hallucination                    │
└─────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│ 2. Summary Evaluation (LLM-as-a-Judge)                   │
│    GPT-4.1 · temp 0.2 · max 150 tokens                  │
│    Scores: Accuracy, Clarity, Completeness (/10 each)    │
│    + short qualitative feedback                          │
└─────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│ 3. Response Generation                                   │
│    GPT-4.1 · temp 0.4 · max 250 tokens                  │
│    Policies embedded in system prompt (see below)        │
│    Rules: empathetic, professional, clear next step,     │
│    no unsupported promises                                │
└─────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│ 4. Response Evaluation (LLM-as-a-Judge)                  │
│    GPT-4.1 · temp 0.1 · max 180 tokens                  │
│    Scores: Professionalism, Empathy, Clarity,             │
│    Policy Compliance, Actionability (/10 each)            │
│    + short qualitative feedback                           │
└─────────────────────────────────────────────────────────┘
    │
    ▼
Prepare Final Output (Set node — assembles all 6 fields)
    │
    ▼
Generate CSV Report → Export Final Results (output_file.csv)
```

## Embedded Business Policies (Response Generation prompt)

| Policy | Terms |
|---|---|
| Refund & Return | Full refund or replacement within 10 days; refunds processed in 5–7 business days; COD refunds via bank transfer |
| Delivery Delay | >3 days late → Rs 100 voucher; >7 days late → may qualify for full refund |
| Wrong Item | Free replacement or refund; pickup arranged within 2 business days; photo evidence may be requested |
| Payment Failure | Failed transactions usually reversed in 3–5 business days; ask for transaction reference if needed |

## Dataset

- `data/support_ticket_data.csv` — 30 raw support tickets (`support_ticket_id`, `support_ticket_desc`), deliberately mixed in quality: emotionally-loaded multi-paragraph complaints, terse one-liners, ALL CAPS, typo-heavy, emoji-laden, and polite low-detail follow-ups
- `data/output_file.csv` — full pipeline output: ticket id, description, summary, summary evaluation, generated response, response evaluation (all 30 rows)

## Evaluation Results (30/30 tickets)

**Summary Evaluation** (LLM-as-a-Judge, /10)

| Criterion | Avg | Min |
|---|---|---|
| Accuracy | 9.83 | 9 |
| Clarity | 10.00 | 10 |
| Completeness | 9.63 | 8 |

20 of 30 tickets scored a perfect 10/10/10 on summarization.

**Response Evaluation** (LLM-as-a-Judge, /10)

| Criterion | Avg | Min |
|---|---|---|
| Professionalism | 9.73 | 9 |
| Empathy | 9.00 | 8 |
| Clarity | 9.37 | 8 |
| Policy Compliance | 9.23 | 7 |
| Actionability | 9.07 | 8 |

**Key finding:** Policy Compliance was the lowest and most variable metric (min 7/10) — the judge repeatedly flagged cases where the response promised a specific outcome (e.g. "you are eligible for a full refund," a Rs 100 voucher) without the ticket containing enough information to confirm eligibility per the stated policy. This is the clearest lever for prompt iteration: constrain the Response Generation prompt to confirm eligibility criteria before offering compensation, rather than offering it proactively.

## Technical Stack

| Component | Technology |
|---|---|
| Orchestration | n8n (no-code) |
| LLM | GPT-4.1 (all 4 stages) |
| Evaluation | LLM-as-a-Judge (GPT-4.1), 2 rubrics (summary + response) |
| Data I/O | CSV in, CSV out (`readWriteFile`, `extractFromFile`, `convertToFile`) |

## Files

| File | Purpose |
|---|---|
| `workflows/AI-Powered Support Ticket Analysis System.json` | Full n8n workflow — import directly into n8n |
| `data/support_ticket_data.csv` | 30 raw input tickets |
| `data/output_file.csv` | Full pipeline output — summaries, evaluations, responses |
| `docs/Business Context - ShopNest Global.docx` | Business context brief given for the assignment |
| `docs/Vipin_Puri_AI_powered ticket intelligence system.pdf` | Final submitted report (60/60) |
| `support-ticket.html` | Portfolio page (mirrored at [vjra.us/support-ticket.html](https://vjra.us/support-ticket.html)) |

## How to Import into n8n

1. Download `workflows/AI-Powered Support Ticket Analysis System.json`
2. In n8n: Menu → Workflows → Import from File
3. Connect your OpenAI credentials on each of the 4 GPT-4.1 nodes
4. Update the `Load Support Ticket Dataset` and `Export Final Results` file paths to your environment
5. Run manually via the trigger node
