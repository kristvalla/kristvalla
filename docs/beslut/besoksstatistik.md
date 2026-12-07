# Besöksstatistik med GoatCounter

> **Status: beslutat av kassören 2026-12-07**, inom mandatet för hemsidan (2026-11-29).
> AGENTS.md sa tidigare att styrelsen ska besluta om besöksstatistik. ⚠️ Anmäl beslutet till
> styrelsen: [datum, protokoll §].

## Beslut

Sidan räknar besök med [GoatCounter](https://www.goatcounter.com), på adressen
`kristvalla.goatcounter.com`. Kontot ska tillhöra föreningen och registreras med
kristvallabgf@asamla.com.

## Varför GoatCounter

Kraven i AGENTS.md är att verktyget ska fungera utan cookies och köras i EU. Enligt GoatCounters
integritetspolicy och sida om GDPR (lästa 2026-12-07):

- Inga cookies, och inget sparas i besökarens webbläsare.
- IP-adresser och hela webbläsarens identifiering sparas inte. Bara summor sparas: antal besök
  per sida, varifrån besökarna kom, land, webbläsare, operativsystem, språk och skärmbredd.
- Data lagras hos Hetzner i Finland och Tyskland. Tjänsten drivs av Martin Tournoij på Irland.
- Ingen data delas med tredje part. Kontot och all data går att radera i inställningarna.
- Gratis för en liten sida som vår, och koden är öppen källkod. Tjänsten kan köras på en egen
  server om föreningen vill det senare.

GoatCounter menar att samtycke inte behövs, eftersom inga personuppgifter sparas. Sidan säger ändå
i sidfoten att besök räknas, och förklarar det på sidan *Om föreningen*.

## Hur det är byggt

- `js/count.js` är GoatCounters skript, version 4, hämtat från https://gc.zgo.at/count.v4.js
  2026-12-07. Det ligger på sidan själv, så att inget skript hämtas från någon annan.
- Varje sida har raden
  `<script data-goatcounter="https://kristvalla.goatcounter.com/count" src="js/count.js" async></script>`
  sist före `</body>`. Nya sidor ska ha samma rad.
- Räkneanropet går till GoatCounter. Då ser GoatCounter besökarens IP-adress, men sparar den inte.
- Utan JavaScript räknas inget, och sidan fungerar som vanligt.

## Att göra

- [ ] Skapa kontot på goatcounter.com med koden `kristvalla` och föreningens e-post.
- [ ] I kontots inställningar: överväg att stänga av insamling av skärmstorlek och land, om de
      inte behövs.
- [ ] Lägg till två eller tre personer i styrelsen som kan läsa statistiken, så att kontot går
      att ärva.
