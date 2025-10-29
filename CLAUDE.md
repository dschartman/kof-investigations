# KOF Investigations - Usage Guide

## Purpose

This repository is designed for applying the Knowledge Organization Framework (KOF) to analyze articles, news stories, and technical content. The goal is to decompose expressions into their substrate (facts), essence (meaning), and evaluate the completeness and quality of the original content.

## Primary Workflow

### Analyzing URLs

When provided with a URL (typically news stories or tech articles), the workflow is:

1. **Fetch the content** from the provided URL
2. **Apply the KOF framework in memory** to decompose the article:
   - Extract **Substrate**: verifiable facts, quotes, data, sources
   - Identify **Essence**: claims, interpretations, relationships
   - Note the **Expression**: how the article presents information
3. **Evaluate the article in context**:
   - Identify gaps in substrate (missing sources, unverified claims)
   - Assess completeness of evidence for essence claims
   - Note missing perspectives or voices
   - Check if confidence level matches evidence strength
4. **Create a single comprehensive report** saved to `.research/` as markdown

**Important**: All decomposition work (substrate extraction, essence identification, evaluation) happens in memory/context. Do NOT create intermediate files. Only the final comprehensive report gets written to `.research/`.

### Output Structure

Each analysis is saved as a **single comprehensive markdown file** in `.research/` that contains:
- Article metadata (URL, title, date analyzed)
- Complete substrate decomposition (extracted facts with sources)
- Essence layer (claims, interpretations, relationships)
- Gap analysis and evaluation
- Overall assessment

**Example filename:** `.research/2025-10-28-article-title-analysis.md`

The report should be self-contained with all decomposition work visible in the final document.

### Privacy Considerations

The `.research/` directory is **excluded from git** (via `.gitignore`) to maintain privacy of analyzed content. This allows you to:
- Analyze any content without publishing it
- Keep sensitive or proprietary articles private
- Review analyses locally without committing them

## Repository Structure

```
kof-investigations/
├── .claude/
│   └── skills/
│       └── knowledge-organization-framework/
│           └── SKILL.md              # KOF skill definition
├── .research/                         # Analysis outputs (gitignored)
│   └── [article-analyses].md
├── .gitignore                         # Excludes .research/
├── CLAUDE.md                          # This file - usage documentation
└── README.md                          # Public repository description
```

## Using the KOF Skill

The repository includes a local KOF skill that Claude Code will automatically discover and use. When you provide a URL for analysis, simply request:

> "Analyze this article using the knowledge organization framework: [URL]"

Claude will:
1. Invoke the KOF skill
2. Fetch the article content
3. Decompose it into substrate/essence/expression (in memory)
4. Evaluate completeness and quality (in context)
5. Create a single comprehensive report with all findings
6. Save the complete analysis to `.research/`

**Note**: No intermediate files are created. All work happens in memory until the final report is written.

## Analysis Focus Areas

When evaluating articles, pay particular attention to:

- **Missing substrate**: Claims without supporting evidence
- **Unverified assertions**: Statements presented as facts without sources
- **Missing voices**: Perspectives or stakeholders not represented
- **Causal claims**: "X caused Y" statements lacking supporting analysis
- **Gap identification**: What would strengthen the article's claims
- **Completeness vs. confidence**: Does evidence match the strength of claims

## Example Analysis Request

```
Analyze this article using KOF and save to .research/:
https://example.com/tech-article

Focus on:
- Substrate completeness
- Missing perspectives
- Evidence for causal claims
```

## Tips

- **Descriptive filenames**: Use article title or topic in filename for easy reference
- **Date prefixes**: Consider using `YYYY-MM-DD-` prefix for chronological organization
- **Multiple passes**: First pass captures obvious elements; subsequent passes reveal deeper structure
- **Gap focus**: The most valuable output is often identifying what's missing, not just cataloging what's present
