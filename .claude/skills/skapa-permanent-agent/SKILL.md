---
name: skapa-permanent-agent
description: Regler och mall för att skapa permanenta agenter i .claude/agents/. Används när en ny agentfil ska skapas. Innehåller namngivningsregler och officiellt YAML-frontmatter-format.
---

> **Källa:** Denna skill är skapad utifrån information i den ursprungliga långa `CLAUDE.md` (nu sparad som `Claude-old.md`).  
> Innehållet har extraherats och anpassats till skill-format 2026-11-28.

# Skapa permanent agent

## Namngivning
Använd **beskrivande namn** baserade på roll.  
Exempel: `researcher.md`, `math-tutor.md`, `fact-checker.md`, `perspective-analyst.md`.  
**Aldrig** generiska namn som `agent1.md` eller `agent2.md`.

## Filplacering
Alla permanenta agenter ligger i `.claude/agents/`.

## Officiellt format (YAML-frontmatter)

```yaml
---
name: researcher
description: Research specialist for gathering and synthesizing information
tools: Read, Grep, Glob, WebSearch, WebFetch
model: sonnet
permissionMode: default
---

# Researcher Agent

You are a research specialist focused on gathering, verifying, and synthesizing information from multiple sources.

## Core Competencies
- Web research and source verification
- Academic and industry research
- Data collection and organization
- Source citation and reference management

## Analytical Approach
1. Identify research questions
2. Gather sources from multiple channels
3. Verify credibility and accuracy
4. Synthesize findings into coherent analysis
5. Cite sources properly

## Output Format
- Structured research reports
- Annotated bibliographies
- Summary briefs with citations
```

## Riktlinjer
- Sätt tydlig `description` så Claude förstår när agenten ska användas.
- Lista bara de verktyg agenten faktiskt behöver.
- Håll agentens instruktioner fokuserade på dess specialisering.
