---
name: agent-mallar
description: Fördefinierade agentuppsättningar för olika typer av projekt i /AI/-repot. Används när man ska föreslå eller välja agenter för ett nytt underprojekt. Innehåller fem standarduppsättningar med roller och användningsfall.
---

> **Källa:** Denna skill är skapad utifrån information i den ursprungliga långa `CLAUDE.md` (nu sparad som `Claude-old.md`).  
> Innehållet har extraherats och anpassats till skill-format 2026-11-28.

# Fördefinierade agentuppsättningar

Använd dessa mallar när du föreslår agenter för ett nytt underprojekt. Anpassa namn och antal efter behov.

## 1. Forsknings- och analysprojekt
**Typ:** Akademisk forskning, policyanalys, marknadsanalys

```
.claude/agents/
├── researcher.md
├── data-analyst.md
├── report-writer.md
└── fact-checker.md
```

## 2. Multiperspektivanalys
**Typ:** Komplexa frågor med flera perspektiv (ex. ClaudeCode1)

```
.claude/agents/
├── perspective-1.md
├── perspective-2.md
├── perspective-3.md
├── historical-researcher.md
├── synthesizer.md
└── debate-moderator.md
```

## 3. Innehållsproduktion
**Typ:** Artiklar, bloggar, dokumentation, böcker

```
.claude/agents/
├── content-researcher.md
├── writer.md
├── editor.md
└── seo-optimizer.md
```

## 4. Kod- och teknisk dokumentation
**Typ:** API-dokumentation, kodguider, tekniska manualer

```
.claude/agents/
├── code-analyzer.md
├── documentation-writer.md
├── example-generator.md
└── technical-reviewer.md
```

## 5. Dataanalys och visualisering
**Typ:** Datadriven analys med visualiseringar

```
.claude/agents/
├── data-collector.md
├── statistician.md
├── visualizer.md
└── insights-writer.md
```

## Riktlinjer
- Använd alltid **beskrivande namn** (aldrig `agent1.md`).
- Föreslå 2–6 agenter beroende på komplexitet.
- Referera till skillen `skapa-permanent-agent` när filerna ska skapas.
