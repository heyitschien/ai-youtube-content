# Episode 001 — Research

## Episode

- Number / slug: 001 / what-ai-actually-is
- Central question: What is AI, really, beyond the chatbot window?
- Research completed on (date): 2026-07-15 (initial pass)
- Status: `draft` (claims ledger started; deepen before `researched`)

## Key concepts to explain

| Concept | Plain-language definition | Metaphor candidate |
|---------|---------------------------|--------------------|
| Artificial intelligence (practical) | Software that performs tasks that once seemed to need human judgment—especially pattern recognition and generation | A versatile apprentice that has studied many examples |
| Model | The learned pattern system that produces predictions | A compressed library of patterns |
| Chatbot | The conversation interface people type into | A window, not the whole building |
| Tokens | Small pieces of text the system processes | Tiles / puzzle pieces of language |
| Context window | How much recent conversation/content the system can consider at once | Temporary worktable |
| Tools | External actions a system may call (search, code, apps) | Extra hands |
| Human review | Person checking and deciding | Steering wheel and brakes |

## Claims ledger

| # | Claim (draft wording) | Type | Verdict | Source IDs | Outdated risk? |
|---|-----------------------|------|---------|------------|----------------|
| 1 | Popular chat apps are interfaces to underlying AI models | fact / interpretation | supported (phrased carefully) | S1, S2 | Yes — product UIs change |
| 2 | Modern language models generate responses by predicting plausible continuations from learned patterns | fact / interpretation | supported at teaching level | S3, S4 | Low |
| 3 | These systems do not “understand” the way people do and are not conscious | interpretation + scientific consensus teaching | supported for channel framing | S4, S5 | Low |
| 4 | Models can produce fluent answers that are wrong | fact | supported | S6 | Low |
| 5 | What a model can see in one go is limited (context limits) | fact | supported; avoid hard numbers unless sourced at record time | S2, S7 | Yes |

## Contradictions and uncertainties

| Topic | Conflict summary | How the script will handle it |
|-------|------------------|-------------------------------|
| “AI is just autocomplete” vs richer tool-using systems | Simplifying too far under-explains tool use | Teach window → model → optional tools; stay at pattern level |
| Broad term “AI” includes robotics, classic algorithms | Viewers usually mean chatbots/generative AI | Say we’re focusing on the AI people meet daily |

## Demo notes (if any)

- Optional: show a blank chat window and label layers; no benchmark claims
- Avoid branding the episode as a review of one vendor

## Audience misconceptions to address

1. The chatbot *is* the AI
2. Fluent answers mean human-like understanding
3. You must learn dozens of apps to “understand AI”

## Risk and ethics research

- Harm scenarios: Overtrusting fluent answers; pasting private data
- Required disclaimers: Not medical/legal/financial advice
- Scam / misuse angles: Light tease that Episode series will cover scams later

## Numbers audit

| Number | Meaning | Source ID | Keep? |
|--------|---------|-----------|-------|
| Specific parameter counts / ranking stats | Often marketing-skewed | — | no for this episode |

## Open questions remaining

- Confirm soft wording for “predict next tokens” that stays accurate without lecture tone
- Decide whether to name specific products on screen or keep generic “chat app”

## Research sign-off

- [ ] Primary sources preferred for key claims
- [x] Publication + access dates started in `sources.md`
- [x] Marketing pages not used as sole evidence
- [x] Contradictions considered
- [ ] Ready to mark episode `researched`
