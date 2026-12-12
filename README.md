# Kotten och påsen

Titta i påsen: är det säkert, kanske eller omöjligt att Kotten drar en röd nöt? Frågan läses upp.

![Kotten och påsen](public/kort.png)

**Spela:** https://kottenpase.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenpase](https://www.skolappar.org/app/kottenpase) · öppen källkod (MIT)

## Om appen

Kotten har en påse full med röda och blå nötter. Han drar en nöt utan att titta – och barnet ska
avgöra om det är säkert, kanske eller omöjligt att nöten har en viss färg. Svaret finns alltid i
påsen, aldrig i en gissning.

- Nivå 1: påsen har bara en färg. Frågar Kotten efter den färgen är det säkert, frågar han efter den
  andra är det omöjligt.
- Nivå 2: påsen har oftast båda färgerna (kanske), men ibland bara en – barnet måste alltså titta i
  påsen varje gång i stället för att gissa utifrån föregående svar.
- Nivå 3: två påsar med lika många nötter men olika många av den frågade färgen. Barnet trycker på
  den påse där chansen är störst, vilket kräver en jämförelse och inte bara en räkning.

Frågan skrivs ut och läses upp på svenska. De tre svarskorten har egen form och färg: grön bock för
säkert, gult frågetecken för kanske och rött kryss för omöjligt. Stämmer svaret lyser kortet och
påsen visar hur många nötter av varje färg den innehöll ("4 röda · 2 blå"), och Kotten förklarar
varför. Är det fel händer inget farligt: Kotten funderar, frågan läses om, och efter två försök
lyser rätt kort och spelet går vidare.

Åtta uppgifter per runda, ungefär 3–5 minuter. Prickar visar hur många som är kvar och stjärnorna
hur många som blev rätt; resultatrutan säger "8 av 8 rätt" och erbjuder en runda till, med svårare
nivå vid 6 rätt. Högtalarknappen läser om frågan och ljudknappen stänger av både tal och ljud.

Spelet tränar Lgr22 MA.1-3.4.1: "Slumpmässiga händelser i konkreta situationer." och MA.1-3.1.1:
"Naturliga tal och deras egenskaper samt hur talen delas upp och används för att ange antal och
ordning." – barnet måste hålla reda på antal och jämföra mängder för att avgöra chansen.

## Läroplanen

Kotten och påsen följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** Naturliga tal och deras egenskaper samt hur talen delas upp och används för att ange antal och ordning. (MA.1-3.1.1)
- **Matematik, åk 1–3 – Sannolikhet och statistik:** Slumpmässiga händelser i konkreta situationer. (MA.1-3.4.1)

## Om Skolappar

Kotten och påsen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och påsen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Filer

```
public/index.html      appen (startskärm med läroplansruta, spel, överlägg)
public/app.js          uppgiftsgenerator (ren funktion) + SVG-ritning + ljud
public/styles.css      Kotten-familjens färger
public/kort.png        1200×900 spelmoment (kortbild till katalogen)
kit.py                 appikoner, favicon, og.png, manifest, robots, sitemap
verify.mjs             räknar om 90 000 uppgifter mot påsens egen data
```

## Test

```
node verify.mjs     # 0 fel = varje svar stämmer med påsens innehåll
```

Rikt browser-test: `python3 -m http.server` i `public/`, sedan touch-events på korten och påsarna
(se KONCEPT.md, testplanen). 0 px scroll i 1024×768, 768×1024, 390×844 och 1440×900.

## Iteration efter test

1. Nivå 3 ritade först även de tre korten (säkert/kanske/omöjligt) under påsarna – de var både
   överflödiga och farliga, eftersom ett tryck på "Säkert" råkade välja påse ett. Nu ritas inga kort
   i nivå 3; påsarna är svarsknapparna.
2. Påsen var nästan vit mot pappret och gick inte att se som en behållare. Nu är den
   kraftpappersfärgad med tydlig kant.
3. I stående läge blev två påsar sida vid sida 246 px breda med 714 px höjd (tom påse, små nötter).
   Nu staplas de i stället, 528 px breda och 349 px höga var.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
