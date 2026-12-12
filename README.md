# Klockstigen – läs klockan, ställ visarna, räkna tiden (åk 4–6)

Klockstigen – läs klockan, ställ visarna, räkna tiden (åk 4–6) is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://klockstigen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/klockstigen

> Läs analoga och digitala klockor, ställ visarna på rätt tid och räkna ut vad klockan visar om en stund. Tre nivåer, 15 uppgifter, talad instruktion.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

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

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
