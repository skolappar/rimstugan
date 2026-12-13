# Rimstugan

Rimstugan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://rimstugan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/rimstugan

> Kotten sitter i stugan och frågar vad som rimmar på sol. Bland tre kort ska barnet hitta det ord som låter lika — sol och stol, katt och hatt — och paret hamnar på hyllan. Sex rim, alltid hörda tillsammans med bild och svensk röst.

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

Kotten sitter i stugan med en tavla på väggen: *Vad rimmar på sol?* Under tavlan ligger tre kort
med bild och ord. Barnet trycker på det kort vars ord låter lika — sol och stol, katt och hatt,
mus och hus. Rätt kort ger en stjärna och paret hamnar på hyllan; efter sex par blir det fest där
varje par kan tryckas på och läsas upp.

- Tränar: fonologisk medvetenhet — rim (Lgr22: lek med språket, sambandet ljud och bokstav).
- Nio riktiga rimpar: sol–stol, katt–hatt, mus–hus, ko–sko, boll–troll, bil–pil, tåg–våg,
  häst–väst, cykel–nyckel. Sex av dem slumpas per omgång; distraktorerna kommer alltid från andra par.
- Ingen förlust: fel kort skakar vänligt, efter två försök lyser rätt kort och orden sägs ihop.
- Röst: färdiga mp3 från Shipholm (`ljud/`), webbläsarens talsyntes som reserv.
- Allt ritas i canvas; inga beroenden, inget CDN. `?ord=1` ritar alla ord i ett rutnät (testläge).

Texten i `ljud/roster.txt` är sanningen för rösterna: ändrar du en mening i `app.js` måste raden
finnas i roster.txt och `python3 verktyg/rost.py rimstugan` köras om (och cache-namnet i `sw.js`
bumpas).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
