# Klockstigen – läs klockan, ställ visarna, räkna tiden (åk 4–6)

Läs analoga och digitala klockor, ställ visarna på rätt tid och räkna ut vad klockan visar om en stund. Tre nivåer, 15 uppgifter, talad instruktion.

![Klockstigen – läs klockan, ställ visarna, räkna tiden (åk 4–6)](public/kort.png)

**Spela:** https://klockstigen.skolappar.org · **På Skolappar:** [skolappar.org/app/klockstigen](https://www.skolappar.org/app/klockstigen) · öppen källkod (MIT)

## Om appen

Klockstigen tränar tre saker som hör ihop men ofta övas var för sig: att läsa av en klocka, att ställa visarna själv och att räkna ut tiden en stund senare. Nivå 1 visar en klocka och fyra tidskort att välja mellan. Nivå 2 säger en tid och barnet drar minutvisaren till rätt läge – timvisaren följer med, så barnet ser att den flyttar sig en tolftedel per timme. Nivå 3 ger en starttid och en förändring (”Klockan är 14.20. Vad visar den om 35 minuter?”) och kräver att barnet hoppar över timslaget. Varje uppgift har en talad instruktion på svenska (förinspelad röst, fungerar även med ljudet av), en pulserande ring som visar var nästa drag ska göras och ett förlåtande fel-flöde: första felet ger en ny chans, andra felet visar svaret med en förklaring i ord. Ingen tidspress, inga liv, inga poäng som kan förloras – bara stjärnor att samla. Allt ritas i kod (SVG), inga externa filer förutom ljudet, inga konton, ingen reklam, inga länkar ut. Källa för tidsbegreppen: Skolverkets kursplan i matematik (Lgr22), centralt innehåll åk 4–6, geometri och problemlösning.

## Läroplanen

Klockstigen följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 4–6 – Geometri:** Jämförelse, uppskattning och mätning av längd, area, massa, volym, tid och vinkel med standardiserade måttenheter samt enhetsbyten i samband med detta. (MA.4-6.3.2)
- **Matematik, åk 4–6 – Problemlösning:** Strategier för att lösa matematiska problem i elevnära situationer. (MA.4-6.6.1)

## Om Skolappar

Klockstigen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Klockstigen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
