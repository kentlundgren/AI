# AI-repot – övergripande projektkoordinator

Detta är den **enda** CLAUDE.md som ska laddas för hela `/AI/`-repot.  
Den långa originalversionen finns sparad som `Claude-old.md` – den ska **inte** användas som aktiv konfiguration (för lång, sänker följsamhet).

## Aktiva underprojekt
- **ClaudeCode1** – multiperspektivanalys (Danmark–Grönland)
- **DagensDubbel** – självförbättrande prediktionssystem (Firebase + permanenta agenter)  
  Live: https://kentlundgren.github.io/AI/DagensDubbel/
- **Matematik** – interaktiva gymnasieövningar med permanenta agenter  
  Live: https://kentlundgren.github.io/AI/Matematik/

## Obligatoriska regler (alltid)
- Fråga vid minsta tvekan innan du skapar filer, ändrar struktur eller kör Git-kommandon.
- Commit och push görs **alltid** av Kent, om han inte uttryckligen ber dig göra det.
- När ett nytt underprojekt skapas: uppdatera **alltid** rotens `README.md` med beskrivning, live-länk (om den finns), källkodslänk, funktioner och agenter.
- Permanenta agenter ligger i `.claude/agents/` och ska ha **beskrivande namn** (t.ex. `researcher.md`, `math-tutor.md`), aldrig `agent1.md`.
- Agentfiler följer Claude Codes YAML-frontmatter-format (name, description, tools, model).

## Nytt projekt – arbetsflöde
1. Läs denna fil.
2. Fråga om projektnamn, typ, syfte och målgrupp.
3. Föreslå 2–3 alternativa agentuppsättningar (minimal / standard / omfattande).
4. Skapa README.md + index.html när strukturen är klar.
5. Uppdatera rotens README.md och denna CLAUDE.md under "Aktiva underprojekt".

## Dokumentationsstandard
- Varje underprojekt ska ha egen `README.md` och `index.html`.
- Live-demo-länk kontrolleras innan den skrivs in (`https://kentlundgren.github.io/AI/[mapp]/`).
- Använd samma struktur som befintliga projekt för konsistens.

## Vad som flyttats ut
Detaljerade agentmallar, fullständiga exempel, UI/UX-regler, best-practice-exempel från Anthropic och långa checklistor finns i `Claude-old.md` eller i respektive underprojekts egna filer. De laddas inte automatiskt.

---
*Kort version enligt Anthropics riktlinjer. Original: Claude-old.md (avskräckande minne).*
