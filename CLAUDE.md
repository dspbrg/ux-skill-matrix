# Werken in deze repo

Lees eerst `README.md` voor wat de app is en hoe hij in elkaar zit. Dit bestand
gaat over hoe er hier geschreven wordt.

## Taal

Alles in het Nederlands: de interface, de code-commentaren, de bestandsnamen
(`controleer-maat.mjs`, `bouw-voorbeeld.mjs`, `thema.ts`) en de
commit-boodschappen. Variabelen mogen Nederlands zijn waar dat leest
(`ringen`, `gaNaar`, `perTrede`); React-API's en Supabase-velden houden hun
eigen namen.

## Commentaar legt uit waaróm

Niet wat de regel doet, maar welke fout hem heeft veroorzaakt, met het gemeten
feit erbij. Zo staat het er nu overal, en zo hoort een toevoeging er ook uit te
zien:

```ts
// Niet 'smooth'. Gemeten in Chrome: daarmee blijft de pagina staan waar hij
// stond -- dezelfde onbetrouwbaarheid als bij de knop naar stap 2 hieronder.
rij.scrollIntoView({ block: 'center' })
```

Een commentaar dat alleen herhaalt wat de code zegt, kan weg.

## Commits

Titel in het Nederlands, beschrijvend, geen `feat:`/`fix:`-prefix. De body
vertelt wat er misging en hoe je het weet, met concrete getallen. Kijk naar
`git log` voor de toon. Eén commit mag meerdere dingen bevatten als ze uit
dezelfde werkronde komen; zet iets dat apart weggegooid moet kunnen worden in
een eigen commit.

Werk gaat rechtstreeks op `main`. Pushen alleen als het gevraagd wordt: elke
push naar `main` deployt naar GitHub Pages.

## Regels die de build afdwingt

- `npm run build` draait eerst `scripts/controleer-maat.mjs`. Ruimtematen in een
  `.tsx` moeten uit de schaal komen: 4, 8, 12, 16, 24, 32. Wijk je af in CSS,
  zet er dan bij waarom (`button.sm` is 5/10, en wat daarop moet aansluiten
  neemt die maat over).
- `tsconfig.json` staat op `strict` met `noUnusedLocals` en
  `noUnusedParameters`. Een variabele die je niet meer gebruikt breekt de build.

## Geen bibliotheken erbij

Geen router, geen UI-framework, geen PDF-pakket, geen chart-pakket. De radar,
de PDF-export en de routing zijn met de hand geschreven omdat ze klein zijn en
precies moeten doen wat ze doen. Voeg pas iets toe als het echt niet anders kan,
en zeg erbij waarom.

## Kijken of het werkt

Gebruik de werkbank, niet de echte database:

```
npm run dev
  localhost:5173/voorbeeld.html#/p/demo          invullen, één as open gelaten
  localhost:5173/voorbeeld.html#/p/t1            de eindstaat na indienen
  localhost:5173/voorbeeld.html#/admin?s=DEMO    het facilitatorscherm
```

`src/voorbeeld.tsx` onderschept de fetch naar PostgREST en antwoordt uit het
geheugen. Maak daar nepdata bij als je een nieuwe toestand wil zien; schrijf
niets in het echte Supabase-project om iets te testen.

Thema en modus zet je met `?thema=coa`, `?thema=eigen`, `?licht`, `?donker`,
ook achter de hash.

## Twee eenheden, niet door elkaar halen

De database slaat **posities** op (1 tot 9). Elk scherm toont **treden**
(1 tot 5), want dat is wat de deelnemer aanklikt. `Admin.tsx` rekent om met
`trede()` en `perTrede`; `Radar.tsx` doet hetzelfde met `naarTrede()`. Zet nooit
een ruwe positie op het scherm.

## De database

`supabase/schema.sql` is de bron en is idempotent: dat bestand opnieuw draaien
is zowel de installatie als de bijwerking. `supabase/migraties/` is geschiedenis
en mag niet meer gedraaid worden, zie de LEESMIJ daar.

Assen en schaal worden gekopieerd bij het aanmaken van een sessie. Een wijziging
in `default_skills()` raakt dus alleen nieuwe sessies.

## Toegankelijkheid is geen sluitpost

De radar heeft een verborgen datatabel omdat `role="img"` de aslabels uit de
boom snoeit. De schaal is een `radiogroup` met pijltjesbediening. Er is een
skip-link. Wat je toevoegt houdt dat niveau vast: focus zichtbaar, live-gebieden
die er al staan voordat ze iets te melden hebben, en geen kleur als enige drager
van betekenis.
