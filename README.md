# Korsord

Korsordsäventyr för barn: dra bilden till rätt ord eller skriv bokstäverna själv. Fyra teman – djur, skolan, rymden och historia – med svenska ledtrådar. Rutnätet skapas i webbläsaren, så appen fungerar utan nät och utan konto.

![Korsord](public/kort.png)

**Spela:** https://korsord.skolappar.org · **På Skolappar:** [skolappar.org/app/korsord](https://www.skolappar.org/app/korsord) · öppen källkod (MIT)

## Läroplanen

Korsord följer Lgr22 och tränar det här centrala innehållet:

- **Svenska, åk 1–3 – Läsa och skriva:** Gemensamt och enskilt skrivande. Strategier för att skriva ord, meningar och olika typer av texter med anpassning till deras uppbyggnad och språkliga drag. Skapande av texter där ord och bild samspelar, såväl med som utan digitala verktyg. (SV.1-3.1.3)

## Om Skolappar

Korsord är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Korsord körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Vad du kan göra

- **Fyra åldersnivåer** med olika spelsätt:
  - 6–8 år (Nybörjare, tema Djur): dra hela ord.
  - 8–10 år (Upptäckare, tema Skolan): lägg bokstäver.
  - 10–12 år (Expert, tema Rymden) och 12+ (Mästare, tema Historia): skriv in bokstäverna.
- **Tre svårighetsgrader** – Lätt, Medel och Svår – som styr hur många ord rutnätet får.
- **Ett nytt korsord varje gång**: orden slumpas ur ordbanken och flätas ihop till ett rutnät.
- **Fungerar på iPad**: tryck på ett ord och sedan på rutan där det ska ligga.
- **Ledtrådar** för 10 mynt: fyller i ett ord eller nästa saknade bokstav.
- **XP och mynt** för varje löst korsord (mer på svårare nivå).
- **Fortsätt där du slutade**: ett påbörjat korsord sparas.

## Kom igång

```bash
npm install
npm run dev      # utvecklingsserver på port 3000
npm run build    # produktionsbygge till dist/
npm run preview  # förhandsgranska bygget
```

Docker-bygget använder Node 22.

## Docker

```bash
docker build -t korsord .
docker run --rm -p 8080:8080 korsord
```

Servern ligger bakom nginx med `deploy/nginx.conf`.

## Integritet

- Ingen inloggning, inga kakor, ingen analys, inga AI-tjänster.
- Inga anrop till externa servrar. Orden ligger i `data/wordBank.ts`, bilderna är emojis och
  typsnittet Fredoka ligger i `public/fonts/`.
- XP, mynt och klarade korsord sparas i `localStorage` under `korsord_progress`, ett påbörjat
  korsord under `korsord_saved_game`.

## Struktur

```
App.tsx                     menyer, spelsätt, ledtrådar, XP och mynt, sparning
data/wordBank.ts            ordbanken: sju teman med ord, ledtråd och emoji
lib/crossword.ts            bygger rutnätet av orden
services/wordService.ts     väljer tema och antal ord
components/Grid.tsx         rutnätet
components/DraggableWord.tsx ordkort att dra eller trycka på
deploy/nginx.conf           nginx-konfiguration
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
