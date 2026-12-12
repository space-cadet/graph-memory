# AGENTS.md — Graph Memory

Trace extracted relationships to source text and check repeated imports for duplicate entities.

## Project Overview

Graph Memory builds a queryable knowledge graph of entities and relationships extracted from OpenClaw session conversation logs and external sources (git, calendar, arXiv).

## Commands

```bash
pnpm embed            # Generate embeddings
pnpm test:embed       # Test embedding pipeline
pnpm ingest:git       # Ingest git activity
pnpm ingest:status    # Check ingestion status
pnpm ingest:calendar  # Ingest calendar data
pnpm ingest:arxiv     # Ingest arXiv data
pnpm ingest:all       # Run full ingestion
pnpm query            # Query the knowledge graph
```

## Memory Bank & Workflow

- **Recordkeeping**: Follow `memory-bank/integrated-rules-v6.12.md`.
- For ongoing work, consult relevant existing task and session records as needed. Missing optional records do not block work.
- **Git**: Commit or push only when explicitly requested by the user.
