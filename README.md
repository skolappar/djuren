# Mata djuren

Mata djuren is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://djuren.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/djuren

> Sex hungriga djur i gläntan och tre saker i korgen. Dra rätt mat till rätt djur – hare, ekorre, igelkott, fågel, räv och björn.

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

Lek för barn 4–7 år: ett hungrigt djur i taget kommer in i gläntan och i korgen längst ner ligger
tre saker. Barnet drar rätt mat till djuret (haren–morot, ekorren–nöt, igelkotten–snigel, fågeln–mask,
räven–fisk, björnen–honung). Rätt mat ger tugg, läte och en stjärna; fel mat ger ett vänligt nej och
efter två försök lyser rätt sak i korgen. Sex rundor, sedan fri lek med alla djuren.

- Live: https://djuren.shipholm.dev
- Källa: `spel/djuren/` i monorepot, publiceras med `bash verktyg/publicera.sh djuren`
- Skal: `index.html` + `app.js` (allt ritas i canvas), `kotten.js` (maskoten), `sw.js` (offline),
  `manifest.webmanifest`, två ikoner och `delningsbild.png` (1200×630).
- Ikoner: `python3 verktyg/ikon-djuren.py`
- Rösten är inspelade mp3-filer (Shipholm TTS); djurens läten är WebAudio-oscillatorer.
- Testkrok: `window.__d` (`state()`, `hits()`, `chips()`, `start()`, `tapMat(id)`, `next()`, `free(id)`).
- Tränar: djur och deras mat i närmiljön (Lgr22 naturvetenskap), ordförråd, orsak–verkan och finmotorik.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
