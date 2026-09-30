# UX Skill Matrix

Interactieve skill-assessment, losjes op het [NN/g UX Skill Mapping
template](https://www.nngroup.com/articles/skill-mapping/) (Rachel Krause). Deelnemers scoren
zichzelf per as twee keer — waar ze nu staan en waar ze heen willen — en de facilitator ziet het
teamprofiel, de kloof per as en wie iets kan overdragen.

**Live:** https://dspbrg.github.io/ux-skill-matrix/

- **Frontend** — React + Vite, statisch, hash-routing, draait op GitHub Pages.
- **Backend** — Supabase Postgres. RLS staat aan zónder policies: de publieke anon-key kan
  niets rechtstreeks lezen of schrijven. Alles loopt via `security definer` functies.

## Het model

**Elf assen**, van Strategie & planning tot Presenteren & overtuigen. Elke as heeft twee ankers:
waar je instapt en waar díe as heen groeit — onderzoek groeit langs repertoire, toegankelijkheid
langs diepte, faciliteren langs schaal. Eén generieke ladder kan dat niet zeggen.

**Vijf benoemde treden**, als werkwoorden: Nog niet · Meewerken · Uitvoeren · Bepalen ·
Overdragen. De grens die ertoe doet ligt tussen Uitvoeren en Bepalen, en die gaat over of de
vraag al scherp was toen je begon.

**Negen posities.** De treden staan op 1, 3, 5, 7 en 9; de even posities zijn "hier tussenin".
In de database staan posities (1–9), op elk scherm staan treden (1–5). Dat rekent
`Admin.tsx` om — de deelnemer heeft nooit een getal gezien, die klikte een woord aan.

Assen, ankers en schaal worden **gekopieerd op het moment dat een sessie wordt aangemaakt** en
zijn daarna per sessie aanpasbaar onder **Instellingen**. Een wijziging in `schema.sql` raakt
dus alleen sessies die je daarna aanmaakt.

## Twee soorten toegang, en ze lijken niet op elkaar

| Rol | Route | Toegang |
| --- | --- | --- |
| Deelnemer | `#/p/<token>` | de link, verder niets |
| Facilitator | `#/admin?s=<code>` | ingelogd GitHub-account dat eigenaar is van de sessie |

De deelnemer heeft geen account. Wie op locatie staat in te vullen moet niet eerst een wachtwoord
hoeven bedenken. De facilitator logt in met GitHub; `sessions.owner` is een `auth.users`-id en de
adminfuncties kijken naar `auth.uid()`.

Dat was tot 14 september 2026 een adminsleutel — acht tekens, door een mens verzonnen, ingetypt op
een publieke pagina. Die is weg: `p_admin_key` bestaat niet meer als parameter en
`admin_key_hash` niet meer als kolom.

## Thema's

Twee tokenlagen over dezelfde app: `eigen` (dspbrg) en `coa` (het COA design system). Het thema
hoort bij de **sessie** — een deelnemer krijgt wat de facilitator heeft ingesteld, niet wat er
toevallig in zijn browser staat van een andere opdrachtgever.

| In de adresbalk | Doet |
| --- | --- |
| `?thema=coa` / `?thema=eigen` | overrulet de sessie, ook achter de hash — om te testen |
| `?licht` / `?donker` | dwingt de modus af; anders volgt hij het apparaat |

Licht of donker is in het COA-systeem een expliciete keuze, geen mediaquery: `?licht` voor een
beamer in een verlichte zaal, `?donker` voor een avondsessie.

## Aan de praat

```bash
npm install
cp .env.example .env.local     # vul URL en anon-key in
npm run dev
```

| Commando | Doet |
| --- | --- |
| `npm run dev` | dev-server (pakt 5173, of de eerste vrije poort daarboven) |
| `npm run build` | maatcontrole → `tsc --noEmit` → `vite build` |
| `npm run controleer` | alleen de maatcontrole |
| `npm run voorbeeld` | bouwt de werkbank tot één los HTML-bestand |

De **maatcontrole** (`scripts/controleer-maat.mjs`) laat de build falen zodra er een ruimtemaat
in een `.tsx` staat die niet uit de schaal komt (4 · 8 · 12 · 16 · 24 · 32). Een systeem dat
alleen in de stylesheet staat terwijl de componenten er eigen getallen naast zetten is geen
systeem maar een suggestie.

### De werkbank

`voorbeeld.html` draait de hele app op verzonnen data: hij onderschept de fetch naar PostgREST en
beantwoordt hem uit het geheugen. Geen database, geen inlog, klikken doet echt iets.

```
npm run dev                                   # dan:
  http://localhost:5173/voorbeeld.html#/p/demo         invullen, één as open gelaten
  http://localhost:5173/voorbeeld.html#/p/t1           de eindstaat na indienen
  http://localhost:5173/voorbeeld.html#/admin?s=DEMO   het facilitatorscherm

npm run voorbeeld                             # of: één los bestand om te delen
```

Dat losse bestand krijgt onderin een balk om tussen de drie schermen en de twee thema's te
wisselen, en opent zonder server. Handig om iemand iets te laten zien zonder dat hij iets
installeert. Hij zit **niet** in de productiebuild — Vite bouwt alleen `index.html`.

## Eenmalige setup

### 1. Supabase

1. Maak een project op [supabase.com](https://supabase.com); de gratis tier volstaat ruim.
2. **SQL Editor → New query**, plak heel [`supabase/schema.sql`](supabase/schema.sql), **Run**.
   Dat bestand is de volledige, actuele definitie en is idempotent: opnieuw draaien kan geen
   kwaad en is ook de manier om bij te werken.
3. **Authentication → Providers → GitHub**: aanzetten, en de client-id en secret invullen van een
   GitHub OAuth App waarvan de callback-URL naar je Supabase-project wijst.
4. **Authentication → URL Configuration**: zet de Pages-URL bij de toegestane redirect-URL's,
   anders komt de facilitator na het inloggen op localhost terecht.
5. Noteer uit **Project Settings → API** de **Project URL** en de **anon public** key.

### 2. GitHub Pages

- **Settings → Pages → Source**: `GitHub Actions`.
- **Settings → Secrets and variables → Actions → Variables**: `VITE_SUPABASE_URL` en
  `VITE_SUPABASE_ANON_KEY` als *repository variables*, geen secrets. De anon-key hoort publiek te
  zijn, en secrets zijn niet leesbaar tijdens een Pages-build.

Elke push naar `main` bouwt en publiceert. Hash-routing, dus geen 404-rewrite nodig.

### 3. De database wakker houden

`.github/workflows/wakker.yml` tikt de database elke drie dagen aan. Een gratis Supabase-project
pauzeert na zeven dagen zonder verkeer, en bij het herstellen kwam de database een keer leeg
terug.

Let op: **GitHub zet geplande taken zelf uit in een repository waar zestig dagen niets is
gebeurd.** Er komt dan een mail; één druk op *Enable workflow* zet hem weer aan. Ga je hier
maanden niet meer heen, exporteer dan eerst de CSV.

## Een sessie draaien

1. Log in met GitHub. Heb je één sessie, dan opent die meteen; heb je er meer, dan krijg je een
   lijst; heb je er geen, dan vraagt hij om een naam.
2. **Instellingen** — pas assen, ankers, schaal en thema aan *voordat* mensen gaan invullen.
3. **Deelnemers** — voeg iedereen toe en deel de persoonlijke links. Er is een knop die alle
   links in één keer als naam-tab-link kopieert, handig voor een mailmerge of Slack.
4. **Overzicht** — tijdens de sessie live het teamprofiel, de kloof per as en wie kan overdragen.
   Exporteren kan naar CSV, PNG en PDF.

De sessiecode van zes tekens is de interne identifier: hij staat in de admin-URL en in de
sessielijst, handig om iemand naar een specifieke sessie te verwijzen.

## Datamodel

```
auth.users ─── sessions ─┬─ skills        (label, description, anchor, anchor_senior, sort_order)
              (owner,    ├─ participants  (name, role, token, submitted_at)
               theme,    └─ ratings       (participant × skill × {current|future} → 1..9)
               scale)
```

Een as hernoemen behoudt de al gegeven scores; een as verwijderen verwijdert ze.

## Beveiliging in het kort

- Deelnemerstokens zijn 96 bits random en geven alleen toegang tot de eigen invulling. Een
  deelnemer kan de scores van collega's niet opvragen.
- "Bestaat niet" en "niet van jou" geven hetzelfde antwoord. Verschil maken zou van dat scherm
  een manier maken om te ontdekken wélke sessiecodes bestaan.
- De adminfuncties zijn ingetrokken bij `anon`. Ze controleren zelf al `auth.uid()`, maar een
  functie die zonder account niet aanroepbaar is, is één laag minder om je in te vergissen.
- Interne helpers (`_skills_json`, `new_token`, `default_skills`, `default_scale`) zijn
  ingetrokken bij `public`, `anon` én `authenticated`. Alleen `revoke` bij de twee rollen was
  niet genoeg: Postgres geeft `EXECUTE` op een nieuwe functie standaard óók aan `PUBLIC`, en
  langs die weg erfden ze het recht weer terug.
- Wie een deelnemerslink heeft kan invullen. Dat is bewust. Deel links dus persoonlijk, niet in
  een openbaar kanaal.
- Er zit geen rate limiting op `create_session`. Voor één facilitator met een account is dat
  prima.

## Wat er nog niet is

- Geen manier om een sessie over te dragen aan een ander account.
- Geen import; een sessie vullen gaat met de hand of niet.
- De migratiebestanden in `supabase/migraties/` zijn **geschiedenis, geen gereedschap** — zie
  [`supabase/migraties/LEESMIJ.md`](supabase/migraties/LEESMIJ.md). Bijwerken doe je met
  `schema.sql`.

---

Het NN/g-template zelf (`NNg_Skill_Mapping_Template.xlsx`) zit bewust niet in deze repo: dat is
auteursrechtelijk beschermd materiaal van Nielsen Norman Group. Zie
[nngroup.com/articles/skill-mapping](https://www.nngroup.com/articles/skill-mapping/).
