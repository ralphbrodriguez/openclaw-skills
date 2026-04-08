---
name: llm-wiki
description: >
  Build and maintain a persistent LLM-powered wiki knowledge base from raw source documents,
  following Andrej Karpathy's LLM Wiki pattern. Use this skill whenever the user wants to:
  create a personal knowledge base, ingest documents/articles/papers into a wiki, compile
  knowledge from raw sources, maintain interlinked markdown pages, run wiki health checks
  or linting, query a knowledge base, set up an LLM Wiki from scratch, or mentions
  "llm-wiki", "knowledge base", "personal wiki", "wiki ingest", "wiki lint", or
  "compile knowledge". Also trigger when the user drops raw documents and wants them
  synthesized into structured, cross-referenced markdown pages rather than just summarized.
---

# LLM Wiki Skill

An OpenClaw skill implementing Andrej Karpathy's LLM Wiki pattern — a system where the LLM
incrementally builds and maintains a persistent, interlinked markdown wiki from raw source
documents, replacing throwaway RAG with compounding knowledge.

## Overview

Instead of re-deriving knowledge on every query (like RAG), you maintain a structured wiki
that the LLM writes and updates. Raw sources go in, compiled knowledge comes out as
interlinked markdown pages. The wiki compounds over time — cross-references, contradictions,
and synthesis are built up once and kept current.

**Key mental model:** Obsidian is the IDE, the LLM is the programmer, the wiki is the codebase.

## Directory Structure

When initializing a new wiki, create this layout:

\`\`\`
<wiki-root>/
├── SCHEMA.md          # Rules for how the LLM operates the wiki
├── raw/               # Immutable source documents (user adds these)
│   └── assets/        # Downloaded images referenced by sources
├── wiki/              # LLM-maintained markdown pages
│   ├── index.md       # Content catalog — every page with link + one-line summary
│   ├── log.md         # Chronological record of operations
│   ├── overview.md    # High-level synthesis of the entire knowledge base
│   ├── entities/      # Pages about specific people, orgs, products, etc.
│   ├── concepts/      # Pages about ideas, techniques, patterns
│   ├── sources/       # Summary pages for each ingested source
│   └── analyses/      # Comparisons, deep dives, query results worth keeping
└── tools/             # Optional CLI helpers (search, lint scripts)
\`\`\`

## Operations

### 1. Initialize (\`wiki init\`)

When the user wants to start a new wiki:

1. Ask for a root directory path (default: \`./wiki\` in current workspace)
2. Ask for the domain/topic (e.g., "AI research", "home brewing", "competitor analysis")
3. Create the directory structure above
4. Generate a starter \`SCHEMA.md\` tailored to their domain, including:
   - Folder structure conventions
   - Page naming rules (kebab-case, descriptive)
   - Wiki-link format: \`[[page-name]]\` for Obsidian compatibility
   - Citation rules: every claim traces back to a source in \`raw/\`
   - Frontmatter template (title, tags, sources, created, updated)
   - Ingest workflow steps
   - Query workflow steps
   - Lint checklist
5. Create empty \`wiki/index.md\` and \`wiki/log.md\`
6. Log the initialization in \`log.md\`

### 2. Ingest (\`wiki ingest <source>\`)

When the user adds a new source document:

1. Read the source document from \`raw/\`
2. Discuss key takeaways with the user (unless batch mode)
3. Create a summary page in \`wiki/sources/\`
   - Include: title, author, date, key claims, relevance to existing wiki
   - Add YAML frontmatter with tags and source metadata
4. Update existing pages across the wiki:
   - Update entity pages with new information
   - Update concept pages with new perspectives or data
   - Flag contradictions with existing content explicitly
   - Add new wiki-links where connections exist
5. Create new entity/concept pages if the source introduces them
6. Update \`wiki/index.md\` with new and modified pages
7. Update \`wiki/overview.md\` if the source shifts the big picture
8. Append to \`wiki/log.md\`

### 3. Query (\`wiki query <question>\`)

When the user asks a question against the wiki:

1. Read \`wiki/index.md\` to find relevant pages
2. Read the relevant pages
3. Synthesize an answer with inline citations to wiki pages and original sources
4. If the answer produces valuable new analysis:
   - Offer to save it as a page in \`wiki/analyses/\`
   - If saved, update \`index.md\` and \`log.md\`

Output formats (choose based on question type):
- **Prose** — default for explanations and summaries
- **Table** — for comparisons
- **Timeline** — for chronological questions
- **List** — for enumerations

### 4. Lint (\`wiki lint\`)

Run a health check on the wiki:

1. **Contradictions** — scan for conflicting claims across pages
2. **Stale content** — claims superseded by newer sources
3. **Orphan pages** — pages with no inbound wiki-links
4. **Missing pages** — concepts referenced via \`[[wiki-link]]\` but lacking their own page
5. **Missing cross-references** — pages that should link to each other but don't
6. **Data gaps** — topics mentioned but under-sourced; suggest sources to find
7. **Frontmatter hygiene** — missing tags, dates, or source references

Present findings as a checklist. Offer to fix issues automatically or one at a time with user review.

### 5. Status (\`wiki status\`)

Quick overview:
- Total pages, total sources ingested
- Last ingest date, last lint date
- Top 5 most-connected pages (by inbound link count)
- Recent log entries (last 5)

## Page Templates

### Source Summary (\`wiki/sources/\`)

\`\`\`markdown
---
title: "<Source Title>"
author: "<Author>"
date: <YYYY-MM-DD>
tags: [tag1, tag2]
type: source
---

# <Source Title>

**Author:** <Author> | **Date:** <Date> | **Source:** \`raw/<filename>\`

## Summary
<2-3 paragraph summary of key content>

## Key Claims
- Claim 1 — relates to [[concept-page]]
- Claim 2 — contradicts [[other-source]] on X

## Relevance
<How this source connects to the broader wiki>
\`\`\`

### Entity Page (\`wiki/entities/\`)

\`\`\`markdown
---
title: "<Entity Name>"
tags: [entity, tag1]
sources: [source1, source2]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
type: entity
---

# <Entity Name>

<Overview paragraph>

## Key Facts
<Bullet points with source citations>

## Connections
- Related to [[other-entity]] via ...
- Central to [[concept-page]]

## Open Questions
<What's still unknown or contradictory>
\`\`\`

### Concept Page (\`wiki/concepts/\`)

\`\`\`markdown
---
title: "<Concept Name>"
tags: [concept, tag1]
sources: [source1, source2]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
type: concept
---

# <Concept Name>

## Definition
<Clear definition>

## Details
<Expanded explanation with source citations>

## Related Concepts
- [[related-concept-1]] — how they connect
- [[related-concept-2]] — how they differ

## Sources
- [[source-summary-1]] — provides X perspective
- [[source-summary-2]] — provides Y data
\`\`\`

## Wiki-Link Conventions

- Use \`[[page-name]]\` syntax (Obsidian-compatible)
- Use \`[[page-name|Display Text]]\` when the link text should differ from the page name
- Every page should have at least one inbound link (no orphans)
- Prefer linking to existing pages over creating new ones for minor mentions

## Tips for the User

- **Obsidian** is the recommended viewer — graph view shows wiki structure
- **Obsidian Web Clipper** converts web articles to markdown for easy ingest
- **Download images locally** into \`raw/assets/\` so they survive link rot
- The wiki is just markdown files — version it with git for free history
- **Marp** (Obsidian plugin) can generate slide decks from wiki pages
- **Dataview** (Obsidian plugin) can query page frontmatter for dynamic tables

## Attribution

This skill implements the LLM Wiki pattern described by Andrej Karpathy
in his GitHub gist (April 2026): https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
