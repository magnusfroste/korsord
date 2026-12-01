# Korsord

Korsord på svenska för åk 1 till 6. Barnet löser korsord med emoji-bilder och ledtrådar – de
yngsta drar hela ord till rätt rad, de lite äldre lägger bokstäver och de äldsta skriver som i ett
vanligt korsord.

**Spela:** https://korsord.skolappar.org · En del av [Skolappar](https://www.skolappar.org) – pedagogiska appar av föräldrar · öppen källkod (MIT)

![Korsord](public/kort.png)

Började som ett Google AI Studio-projekt och körs nu fristående. Korsorden byggdes först av
Gemini; nu skapas de lokalt från en egen ordbank.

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

## Licens

MIT – se [LICENSE](LICENSE).

## Play it

**https://korsord.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/27320409-9544-4814-a55c-cb6585327155

> Korsordsäventyr för barn: dra bilden till rätt ord eller skriv bokstäverna själv. Fyra teman – djur, skolan, rymden och historia – med svenska ledtrådar. Rutnätet skapas i webbläsaren, så appen fungerar utan nät och utan konto.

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

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
