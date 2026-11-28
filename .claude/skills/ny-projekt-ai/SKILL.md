---
name: ny-projekt-ai
description: Arbetsflöde för att starta ett nytt underprojekt i /AI/-repot. Används när användaren vill skapa ett nytt projekt, underprojekt eller mapp. Frågar om projekttyp, syfte och målgrupp, föreslår agentuppsättningar och ser till att README.md + index.html + rot-README uppdateras.
---

> **Källa:** Denna skill är skapad utifrån information i den ursprungliga långa `CLAUDE.md` (nu sparad som `Claude-old.md`).  
> Innehållet har extraherats och anpassats till skill-format 2026-11-28.

# Ny projekt – arbetsflöde

När ett nytt underprojekt ska skapas i `/AI/`-repot:

## Steg 1 – Samla information
Fråga alltid om:
- Projektnamn
- Projekttyp (forskning/analys, kod, dataanalys, innehållsproduktion, annat)
- Huvudsyfte
- Målgrupp

Valfritt: datakällor, output-format, speciella krav.

## Steg 2 – Föreslå agentuppsättningar
Föreslå **3 alternativ** (minimal / standard / omfattande) baserat på svaren.  
Använd skillen `agent-mallar` för de fördefinierade uppsättningarna.

## Steg 3 – Skapa struktur
- Skapa mappen
- Skapa projektspecifik `README.md` och `index.html`
- Skapa `.claude/agents/` med permanenta agenter (använd skillen `skapa-permanent-agent`)
- Eventuell projektspecifik `CLAUDE.md` om projektet är komplext

## Steg 4 – Uppdatera rotens README.md (obligatoriskt)
Uppdatera alltid `/AI/README.md` med:
- Kort beskrivning
- Live-demo-länk (kontrollera att den fungerar) + källkodslänk
- 3–6 huvudfunktioner
- Teknisk stack
- Permanenta agenter (namn + kort roll)
- Status om relevant

## Steg 5 – Uppdatera rotens CLAUDE.md
Lägg till det nya projektet under “Aktiva underprojekt” i den korta `CLAUDE.md`.

## Checklista
- [ ] Projektmapp skapad
- [ ] Egen README.md + index.html
- [ ] Agenter skapade (om relevant)
- [ ] Live-demo kontrollerad
- [ ] Rotens README.md uppdaterad
- [ ] Rotens CLAUDE.md uppdaterad
