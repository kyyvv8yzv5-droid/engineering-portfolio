# SOP Workbench — Manufacturing knowledge and BOM planning

**Status:** Local SOP capture prototype; BOM assistant and enterprise integrations are proposed, not production-validated.

## Problem
Manufacturing teams need to preserve operational knowledge, connect process handoffs and reduce repetitive spreadsheet-based material planning.

## Prototype
A Python/FastAPI application with SQLite-backed draft records and a browser interface for process details, walkthrough notes, microphone transcription and image attachment controls. Drafts remain subject to human review. AI summarization was not configured in the documented prototype. No production ERP connection or security certification is claimed.

## Proposed BOM assistant
The original October 2026 planning proposal describes a conversational interface that interprets assembly selections, retrieves approved BOM and inventory records, delegates arithmetic to deterministic tools, and explains component shortages with source references.

```mermaid
flowchart TD
 A[User request] --> B[Resolve scope and scenario]
 B --> C[Approved read-only data connectors]
 C --> D[Deterministic BOM calculation]
 D --> E[Source-linked results and exceptions]
 E --> F[Human review]
```

### Fictional worked example
| Component | 11 assemblies A | 9 assemblies B | Required | Available | Shortage |
|---|---:|---:|---:|---:|---:|
| Bracket | 44 | 18 | 62 | 50 | 12 |
| Cable | 11 | 0 | 11 | 30 | 0 |
| Fastener | 22 | 18 | 40 | 100 | 0 |

Adding three A assemblies increases bracket demand to 74 and shortage to 24. This is illustrative arithmetic from the proposal, not evidence of a running BOM engine.

## Engineering decisions and next steps
- Separate language interpretation from deterministic calculations; preserve source rows, revisions, units and inventory assumptions.
- Ask for clarification on missing BOMs, ambiguous identifiers, revisions and inventory commitments; validate nested BOMs and detect cycles.
- Keep initial ERP access read-only, with authorized connectors and reviewable exports.
- Explore a locally hosted language model and retrieval-augmented generation (RAG) over synthetic or approved SOPs. Local hosting alone does not establish security compliance.
- Validate fictional fixtures first, then approved field mappings and a controlled pilot.

## Portfolio scope
This public case study adapts a private planning proposal using fictional examples. No company records, employee names, credentials, or application source are published. Designed with AI-assisted software engineering tools, including ChatGPT and Codex.
