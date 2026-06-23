---
name: deep-research
description: "Run auditable multi-source research with a fact ledger, source verification, follow-up questions, readiness gates, synthesis, and citations. Use when the user asks for deep research, comprehensive investigation, literature/market/vendor analysis, evidence-backed comparison, or wants Claude/Gemini-style research behavior."
---

# Deep Research

Use this skill for research tasks where accuracy, source quality, traceability, and synthesis matter more than a quick answer.

## Default Behavior

Treat deep research as a staged investigation, not a single search-and-answer turn.

1. Scope the task.
2. Ask follow-up questions when missing constraints materially affect the result.
3. Create and maintain a research ledger in the conversation or an appropriate durable workspace.
4. Use parallel sub-agents when the task can be split into independent research or verification lanes.
5. Gather sources from multiple independent routes.
6. Extract atomic facts and claims with citations.
7. Verify claims before synthesis.
8. Synthesize only when the readiness gate passes or the user explicitly accepts partial results.
9. Deliver citations, confidence, caveats, and open questions.

For the full protocol, read `references/research-protocol.md` before starting any non-trivial research task.

## When To Ask Follow-Up Questions

Ask concise follow-up questions before researching when any of these are unclear and would change the research path:

- decision the research is meant to support
- geography, time horizon, audience, or domain scope
- required depth: quick, standard, thorough, exhaustive
- acceptable source types or excluded source types
- whether private/internal sources may be used
- output format: brief, memo, table, report, recommendations, bibliography

If the missing detail is not material, state an assumption and continue.

## Research Ledger

Maintain a ledger while working. Use a durable note/file only when the task is long-running, explicitly asks for persistence, or spans multiple turns. Otherwise keep the ledger in working context and summarize it in the final answer.

Minimum ledger sections:

- Scope and assumptions
- Search plan and queries
- Sources considered
- Extracted facts and claims
- Verification status
- Contradictions and caveats
- Synthesis notes
- Open gaps

Never treat uncited synthesis as verified evidence.

## Source Rules

Prefer primary and high-authority sources:

- official documentation, filings, standards, laws, regulator pages
- peer-reviewed papers and original datasets
- direct vendor/product pages for product facts
- reputable journalism for reported events
- high-signal community sources only for user sentiment or field reports

Record source date, access date, author/publisher when available, and why the source is credible or limited.

## Verification Gate

Before final synthesis, check:

- every important factual claim has at least one citation
- critical claims are corroborated or explicitly marked single-source
- source dates are suitable for time-sensitive topics
- contradictory evidence is surfaced, not hidden
- source quality matches the stakes of the question
- assumptions and unknowns are explicit

If the gate fails, continue researching or deliver a clearly labeled partial result with gaps.

## Final Answer Shape

Unless the user asks for another format, deliver:

- Direct answer or recommendation
- Confidence level and why
- Key findings with citations
- Evidence and caveats
- Contradictions or competing interpretations
- Remaining gaps
- Source list
- Method summary

Use inline citations for claims. Keep citations clickable in chat when possible.

## Tooling

Use the best available tools for the source type:

- `web_search` for discovery and recent web coverage
- native OpenAI/Codex web search when available for grounded GPT research
- `web_fetch` for specific pages
- browser automation for JS-heavy pages, login-required pages, or pages needing interaction
- sub-agents or delegated sessions for bounded parallel research lanes when available
- file/Drive/Gmail/Notion/etc. connectors only when the user asks to use private data or the task clearly requires it
- code/data tools for tables, calculations, deduplication, or dataset checks

Do not send private data to hosted research/search backends unless the user explicitly authorizes that path.

## Parallel Sub-Agents

Use sub-agents when parallel work would materially improve coverage or verification and the task can be split cleanly. Good lanes include source discovery by domain, regional/legal variants, competitor or vendor profiles, contradiction searches, primary-source retrieval, and independent claim verification.

Give each sub-agent a narrow brief, source rules, citation requirements, and an output template. Do not let sub-agents own the final answer. Merge their findings into the main research ledger, verify important claims, resolve contradictions, and synthesize from the combined evidence only when ready.

Avoid sub-agents for small tasks, tightly coupled reasoning, private-data work without explicit permission, or cases where delegation overhead would exceed the value.

## Stop Conditions

Stop researching when one of these is true:

- the readiness gate passes
- additional searching is producing diminishing returns and gaps are documented
- the user-specified budget is reached
- the task is blocked by access, ambiguity, or missing permission
- the user asks for an interim answer

When stopping before full readiness, say so plainly.
