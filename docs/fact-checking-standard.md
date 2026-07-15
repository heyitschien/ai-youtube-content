# Fact-checking standard

Viewer trust is the channel’s most valuable asset. Every claim about current AI products, capabilities, research, laws, medical uses, employment trends, or business results must be checked before publication.

## Scope

Requires verification:

- Product features and pricing claims
- Capability statements (“can summarize,” “can diagnose,” etc.)
- Research findings and benchmark numbers
- Laws, regulations, and policy statements
- Medical, legal, and financial use cases
- Employment or wage trend numbers
- Business ROI or productivity statistics
- Safety incident claims

Does not replace judgment for:

- Universal metaphors used as teaching aids (still must not mislead)
- Clearly labeled opinions or host experience notes

## Verification rules

1. **Verify before publication**—not after comments appear.
2. **Prefer primary sources and official documentation.**
3. **Record publication date** of the source.
4. **Record access date** when you checked it.
5. **Separate verified facts from interpretation** in `research.md` and `sources.md`.
6. **Avoid unsupported numerical claims.** If you cannot source a number, cut it.
7. **Do not cite promotional marketing as independent evidence.** Marketing may describe intended features; treat claims as vendor-asserted until corroborated.
8. **Include contradictory evidence** when materially relevant.
9. **Flag information that may become outdated quickly** (models, pricing, UI, policy).

## Source quality ladder

| Rank | Source type | Notes |
|------|-------------|-------|
| 1 | Peer-reviewed papers, official filings, statutes | Best for research and legal facts |
| 2 | Official product docs, company technical blogs with dated changelogs | Good for product features |
| 3 | Reputable journalism with named sources | Useful for events; still verify core claim |
| 4 | Expert explainers from known practitioners | Secondary; cite originals when possible |
| 5 | Vendor marketing, affiliate roundups, anonymous social posts | Not sufficient alone |

## Episode `sources.md` requirements

Every episode must have `sources.md` with entries that include:

- Claim or topic supported
- Source title and URL (or stable identifier)
- Author / organization when available
- Publication date
- Access date
- Notes (fact vs interpretation; outdated risk)

Use the research template patterns in [`../templates/research-template.md`](../templates/research-template.md).

## Handling demos

If the video shows a live demo:

- Record date/time of demo in `research.md`
- Note model / product version if visible
- Say on camera that results vary
- Do not present a lucky demo as typical performance

## Handling medical, legal, financial topics

- Educate at a general level only
- Cite cautious authoritative sources
- Add explicit non-advice language in script and description
- Prefer “prepare questions for a professional” over “use AI to decide”

## Outdated-risk flags

Mark with `OUTDATED-RISK` in research notes when the claim involves:

- Model names and rankings
- Pricing tiers
- UI click paths
- Specific law proposals not yet enacted
- Viral employment stats without multi-year context

For `OUTDATED-RISK` claims, either:

- Soften language (“as of [month year]”), or
- Plan a refresh note in the description after publish

## Escalation

If two credible sources conflict and the claim is central to the episode:

1. Present both briefly, or
2. Narrow the claim, or
3. Delay the episode

Do not resolve by vibes.
