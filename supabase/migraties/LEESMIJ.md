# Migraties

> **Draai hier niets van.** Deze map is geschiedenis, geen gereedschap.
>
> `../schema.sql` is de volledige, actuele definitie en is idempotent. Dat
> bestand draaien is zowel de installatie op een leeg project als de manier om
> een draaiend project bij te werken — het ruimt ook zijn eigen verleden op, zoals
> de `admin_key_hash`-kolom en `_session_by_admin`.

## Waarom ze niet meer werken

Deze bestanden komen uit de tijd dat een facilitator inlogde met een
adminsleutel. Sinds 14 september 2026 is dat een GitHub-account: `sessions.owner`
verwijst naar `auth.users`, de adminfuncties kijken naar `auth.uid()`, en
`p_admin_key` bestaat niet meer als parameter.

Wat er gebeurt als je ze alsnog draait:

| Bestand | Wat er misgaat |
| --- | --- |
| `BIJWERKEN.sql` | maakt `create_session(text, text)` opnieuw aan, náást de huidige met één argument. Twee overloads, en de app raakt de verkeerde |
| `01`, `02`, `03` | definiëren adminfuncties met `p_admin_key`, die niemand meer aanroept |
| `07` | trekt rechten in op `_session_by_admin(text,text)`, een functie die niet meer bestaat |

De losse stappen `04`, `05` en `06` raken alleen `default_scale()` en
`default_skills()` en zijn daarmee ongevaarlijk, maar ook zinloos: `schema.sql`
bevat de nieuwste versie van allebei.

## Wat er ooit in stond

Voor als je wil weten waar een beslissing vandaan komt. De commit-boodschap bij
elk bestand vertelt meer dan de tabel.

| | Wat het destijds deed |
| --- | --- |
| `01-sessie-verwijderen.sql` | `admin_delete_session`, zodat een sessie met alles eronder weg kon |
| `02-inloggen-met-alleen-de-sleutel.sql` | `admin_list_sessions`, zodat de sleutel alleen genoeg was om in te loggen |
| `03-nederlandse-terminologie.sql` | Tien Nederlandse assen incl. WCAG, en een ankerpunt per as |
| `04-schaallabels.sql` | Vriendelijkere niveaulabels |
| `05-schaal-zonder-betutteling.sql` | De schaal gaat over het werk, niet over de persoon |
| `06-een-tekst-per-as.sql` | Eén tekst per as in plaats van twee |
| `07-interne-helpers-echt-dicht.sql` | Interne helpers waren aanroepbaar met de anon-key: een `revoke` bij `anon` haalt maar één van de twee wegen weg, want Postgres geeft `EXECUTE` standaard óók aan `PUBLIC` |
| `BIJWERKEN.sql` | Negen posities, twee ankers per as, en de doel-≥-huidig-regel op de server |

## Eén ding dat altijd geldt

Assen, ankers en schaal worden **gekopieerd op het moment dat een sessie wordt
aangemaakt**. Wat je ook aan `default_skills()` of `default_scale()` verandert,
het raakt alleen sessies die je daarna aanmaakt. Een bestaande sessie pas je bij
onder **Instellingen**, of je maakt hem opnieuw zolang er nog niets is ingevuld.
