# Deep Research Protocol

Use this reference for substantial deep research tasks. The goal is to mimic high-quality research behavior: clarify the task, gather evidence, store facts, verify claims, and synthesize only when ready.

## Depth Levels

Use the user's requested depth when given. Otherwise choose the smallest depth that fits the stakes.

- Quick: 5-15 minutes, 3-6 sources, answer narrow factual or low-stakes questions.
- Standard: 30-60 minutes, 8-15 sources, compare options or summarize a field.
- Thorough: 2-4 hours, 20-40 sources, support decisions, strategy, or technical choices.
- Exhaustive: multi-session, 50+ sources, high-stakes or broad reviews.

If scope and depth are mismatched, propose a narrower research question.

## Phase 1: Scope

Capture:

- question to answer
- decision/use case
- audience
- geography/time horizon
- included and excluded source types
- freshness requirement
- source authority requirement
- desired output format
- budget or stopping condition

Ask follow-ups only when missing answers change the research path. For low-risk omissions, record an assumption and continue.

## Phase 2: Search Plan

Create a short plan before searching:

- source categories to check
- primary-source targets
- likely query terms and synonyms
- languages/regions if relevant
- expected contradictions or known debates
- ways to verify claims independently

Use multiple discovery routes. Do not rely on one search query or one search provider for non-trivial tasks.

### Parallel Work And Sub-Agents

Use sub-agents or delegated sessions when the research question naturally splits into independent lanes and parallel work improves coverage, speed, or verification quality.

Good parallel lanes:

- source discovery by source type: official, academic, news, community, vendor
- geography or jurisdiction splits
- competitor/vendor profiles
- pro/con or contradiction searches
- primary-source retrieval from citations found in secondary sources
- data extraction from separate reports or datasets
- independent verification of key claims

Avoid delegation when:

- the task is small enough for one pass
- the work requires a single tightly coupled reasoning chain
- private/internal data would be exposed without explicit permission
- sub-agent setup would cost more time than it saves
- the main agent cannot inspect the delegated outputs

Sub-agent prompt requirements:

- give one narrow question or lane
- state the source quality rules
- request source URLs and access dates
- request atomic claims, not a polished final answer
- ask for contradictions, weak evidence, and gaps
- require citations beside claims
- set a clear stopping condition

The main agent remains responsible for the research ledger, source evaluation, verification gate, and final synthesis. Treat sub-agent output as evidence to inspect, not as verified truth. Merge useful findings into the ledger with source ids and verification status.

## Phase 3: Source Ledger

For each useful source, record:

- id: short stable label, e.g. S1
- title
- URL or locator
- publisher/author
- publish/update date if available
- access date
- source type: primary, official, academic, journalism, community, vendor, secondary, dataset
- credibility notes
- relevant excerpts or paraphrased findings
- limitations or bias

For sources rejected after inspection, record the reason when it matters: stale, low authority, paywalled, duplicate, SEO/spam, unsupported claims, irrelevant.

## Phase 4: Fact And Claim Ledger

Extract atomic claims. Each claim should be small enough to verify.

Recommended fields:

- id: C1, C2, C3
- claim text
- supporting source ids
- contradicting source ids
- status: unverified, supported, corroborated, contradicted, stale, inference, rejected
- confidence: low, medium, high
- notes

Rules:

- Do not promote a claim to high confidence from one weak source.
- Mark analysis or extrapolation as inference even if based on cited facts.
- For current facts, check dates explicitly.
- For numbers, preserve units, geography, period, and methodology.

## Phase 5: Verification

Run these checks before synthesis:

1. Citation coverage: important factual claims have citations.
2. Corroboration: decision-critical claims have more than one source or are marked single-source.
3. Primary-source check: secondary claims have been traced to primary sources when possible.
4. Recency check: date-sensitive claims use current enough sources.
5. Contradiction check: opposing evidence is represented.
6. Scope check: answer matches the user's actual question.
7. Leakage/privacy check: private data was used only with permission.

If verification fails, research the gap or mark it explicitly.

## Phase 6: Synthesis Readiness Gate

Synthesize only when:

- scope is clear enough
- source ledger has enough high-quality sources for the requested depth
- key claims are supported or caveated
- contradictions have been resolved or explained
- remaining gaps are known
- output format is clear

If not ready, say what is missing and ask for permission to continue or deliver a partial answer.

## Phase 7: Final Report

Default structure:

1. Direct answer or recommendation
2. Confidence and rationale
3. Key findings with citations
4. Evidence detail
5. Contradictions and caveats
6. Gaps and unanswered questions
7. Source list
8. Method summary

Citation style:

- Use inline citations immediately after supported claims.
- Use source ids only if a source list maps ids to links.
- Make source links clickable when possible.
- Do not bury all citations at the end.

## Handling Follow-Up Turns

On follow-up questions:

- reuse the existing ledger if the topic is the same
- add new claims and sources instead of overwriting old ones
- mark changed facts as updated rather than silently replacing them
- say when a prior answer should be revised

## Failure Modes To Avoid

- writing a polished answer before checking sources
- citing sources only after the narrative is written
- treating snippets as full-page evidence
- collapsing contradiction into false certainty
- overusing blogs or SEO pages when primary sources exist
- forgetting access dates for fast-moving topics
- using private connectors without user authorization
- continuing indefinitely after returns diminish
