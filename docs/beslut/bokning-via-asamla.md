# Bokning via Asamla

> **Status: beslutat av den som sköter hemsidan, 2026-11-23.** ⚠️ Styrelsen behöver bekräfta att
> föreningen använder Asamla för bokning: [datum, protokoll §].

Styrelsen beslutade 2026-11-22 (§ 8.1) att Asamla är föreningens system och medlemsregister. Det
gäller medlemskapet. Beslutet om bokning i Asamla är inte taget av styrelsen än.

## Beslut

Föreningen behåller sin egen hemsida. Bokningen av bygdegården sköts i Asamla
(asamla.se), som föreningen redan använder för medlemskap. Sidan *Hyr bygdegården* länkar dit.

Den egna bokningstjänsten i [tjanst/](../../tjanst/README.md) utvecklas inte vidare. Förslaget i
[tjanst-for-bokning.md](tjanst-for-bokning.md) och valet i [atkomst-utifran.md](atkomst-utifran.md)
gäller inte längre.

## Varför

Den egna tjänsten består av många delar: PocketBase på en dator, en tunnel ut till internet,
mejlflöden och ett skript som skriver kalendern. Det är mycket att sköta, och svårt att lämna
över till nästa person. Med Asamla sköter en leverantör driften. Föreningen behöver bara hålla i
innehållet.

Hemsidan behålls, eftersom den är föreningens egen och går att flytta. Den fungerar även om
Asamla ligger nere: den som vill hyra kan alltid mejla.

## Inbäddning

Bokningen visas inbäddad direkt på *Hyr bygdegården* (ändrat 2026-11-23). Asamla kan då se
besökarens IP-adress. Det är godtaget, eftersom Asamla är föreningens leverantör för medlemsregister
och bokning. Undantaget står i [AGENTS.md](../../AGENTS.md), och sidan säger det med
standardtexten där. Det finns ett personuppgiftsbiträdesavtal, se nedan.

- Alla hyresalternativ finns i en ruta, och besökaren väljer alternativ i den (ändrat
  2026-12-07, se [halvdag-heldag.md](halvdag-heldag.md)). Koden finns i [js/boka.js](../../js/boka.js).
- Rutan visas i kompakt läge: adressen slutar med `?compact=1` (besked från Asamlas support,
  2026-11-24). Utan det börjar rutan med en stor banner och en beskrivning, och formuläret
  ligger långt ner (1 250 px i stället för 525–630 px). Rutan får också `allow="payment"`, som
  supporten angav i sin inbäddningskod, för förskottsbetalningen.
- Supportens kod använder också `https://www.asamla.se/embed.js`. Det skriptet laddas inte här.
  Det skulle köra Asamlas kod på hela vår sida, och `js/boka.js` gör samma sak (ändrar rutans
  höjd) med en kontroll av avsändaren.
- En liten länk under valen till Asamlas egen sida lades in 2026-11-23 som tillfällig lösning,
  och togs bort 2026-11-24 när kompakt läge fanns.
- Utan JavaScript visas en länk till bokningen på Asamlas egen sida, och en hänvisning
  till e-post.
- Vi använder inte Asamlas eget skript `embed.js`. `js/boka.js` gör samma sak, att ändra rutans
  höjd, och godtar bara svar från Asamla.

Provat 2026-11-23: bokningssidorna går att öppna utan konto, och Asamla tillåter inbäddning på
andra sidor. Rutan gav inga cookies och ingen lagring i webbläsaren, och inga anrop till andra än
www.asamla.se.

## Att ta reda på

- Provat 2026-11-23: de tre alternativen (vardag kväll, heldag lördag eller söndag, helg) går att
  öppna utan konto, och Asamla säger att föreningen godkänner bokningen innan den gäller.
  ⚠️ verifiera med en provbokning: att förfrågan går fram, att föreningen får den, godkännande,
  svar till den som bokar och att en redan bokad tid inte går att boka igen.
- Personuppgiftsbiträdesavtal: Asamlas standardavtal, version 2026-11-12, gäller mellan föreningen
  (personuppgiftsansvarig) och Asamla AB (biträde), enligt
  https://www.asamla.se/personuppgiftsbitradesavtal, läst 2026-11-23. Databas, filer och
  säkerhetskopior finns i Stockholm. Några underbiträden finns i USA under EU–US Data Privacy
  Framework. Efter uppsägning kan föreningen ladda ner sina uppgifter inom 30 dagar.
  ⚠️ Kontrollera att styrelsen har godkänt avtalet i kontot, om Asamla kräver det.
- ⚠️ verifiera vad bokning kostar i Asamla, och vad gratisnivån innehåller.
- ⚠️ verifiera att uppgifterna går att exportera, så att föreningen kan byta lösning.
- Kontot ska tillhöra föreningen, och minst två personer ska ha åtkomst.
- Hur länge bokningsuppgifterna sparas: ⚠️ [enligt föreningens beslut].

## Det här ändras på sidan

- *Hyr bygdegården* har en knapp till bokningen i Asamla. Knappen för e-post finns kvar.
- Kalendern med bokade dagar på sidan tas bort. Lediga dagar visas i Asamla, så att ingen behöver
  uppdatera två kalendrar.
- Länkarna till de tre bokningsalternativen är inlagda. Priserna kommer från beskrivningarna i
  Asamla, 2026-11-23. ⚠️ verifiera mot det undertecknade protokollet.

## Texten om bokningen på sidan (2026-12-01)

- *Hyr bygdegården* börjar med en kort sammanfattning (pris, tider, plats, stegen). *Så går det till*
  ligger före valen, så att stegen läses innan man börjar.
- Stegen är fem: skicka förfrågan, bekräfta e-post (länk från Asamla), föreningen godkänner och svarar
  (kod till låset), betala med Swish, städa. Det är en förfrågan tills föreningen har godkänt den.
- Ändrat 2026-12-29: städningen är inte längre ett steg i bokningen. Den står i en egen punkt under
  *I korthet* och under *Rabatt, städning och villkor*.
- Beslutat 2026-12-29 (kassören): koden till låset skickas när hyran är betald, inte redan när
  förfrågan godkänns. Det är nu det femte och sista steget. Asamla skickar ingen kod, så
  föreningen måste mejla den själv när betalningen har kommit in.
- Hyresavtalet har inga avbokningsregler, så sidan lovar inte längre att det har det.
- Beslutat 2026-12-01 (kassören): samma villkor för alla alternativ. Bokas minst 1 timme före start och
  högst 30 dagar före. Avbokning senast 24 timmar före start, hela helgen 7 dagar. Swish betalas
  efter att föreningen har godkänt förfrågan, inte vid ett visst datum. Hyresavtalet har en ny punkt 3
  om avbokning. Asamla-inställningarna är ändrade av kassören via förslag.
- Ändrat 2026-12-29 (kassören): bokningsavgiften är borttagen, och hela hyran betalas tillbaka vid
  avbokning före start. Gränsen på 24 timmar finns kvar i Asamla. Den som avbokar senare mejlar.
- Ändrat 2026-12-04 (kassören): bokas senast en dag före start, i stället för 1 timme. Högst 30 dagar
  före gäller som förut. ⚠️ Asamla måste ställas in på samma sätt (minsta framförhållning 1 dag).
- Asamla kan inte begränsa helgen till exakt fre–sön (alla spann inom fre–sön går att boka).
  Beskrivningen säger "hela helgen" och hänvisar till heldag för en dag. Föreningen avvisar övriga.
- Beslutat 2026-12-01: hyran återbetalas vid avbokning i tid. Medlemspriset är 90 % och visas i
  parentes på sidan: 450, 720 och 1 350 kr. Medlemmen skriver i förfrågan att hen är medlem och föreningen
  tar det beloppet vid godkännandet.
- Priset: hemsidan är källan. Asamlas beskrivningar (vardag kväll, heldag, helg) har samma belopp, även
  medlemspriset, och ändras samtidigt som sidan. Kontrollerat i Asamla 2026-12-01.
