# Koza Zahradník — aktualizace

Odsud si aplikace stahuje novou verzi sama sebe. V Nastavení je tlačítko
**Aktualizovat**: aplikace se podívá do `verze.json`, a když je tam vyšší
číslo než to, které běží, nabídne stažení `index.html`.

## Co tu je

| soubor | k čemu |
|---|---|
| `verze.json` | co je k dispozici — tohle aplikace čte jako první |
| `index.html` | celá aplikace, jeden soubor |

## verze.json

```json
{
  "cislo": 42,
  "verze": "v4.2 · 28. 10. 2026",
  "soubor": "index.html",
  "popis": "Krátce, co je nového. Tohle se ukáže uživateli."
}
```

`cislo` je celé číslo `major*10 + minor` — v4.2 je `42`. Aktualizace se
nabídne jen tehdy, když je vyšší než číslo běžící verze. Totéž číslo musí
být v `index.html` (`const CISLO_VERZE`).

## Jak vydat novou verzi

1. Do `index.html` dát nový soubor aplikace s vyšším `CISLO_VERZE`.
2. Ve `verze.json` zvednout `cislo`, upravit `verze` a napsat `popis`.
3. Commitnout do větve `main`. Hotovo — telefony to uvidí hned.

## Dvě věci, na které pozor

- **Kdo může psát sem, může změnit aplikaci na telefonu.** Nepouštěj sem
  nikoho dalšího a repozitář nech veřejný jen pro čtení.
- Aplikace stažený soubor zběžně ověří: musí obsahovat značku `KOZA_APP`
  a mít rozumnou velikost. Když se nová verze třikrát po sobě nerozjede,
  telefon se sám vrátí k verzi zabudované v APK.

Zdroják aplikace: [Jedn0ta/KozaZahradnik](https://github.com/Jedn0ta/KozaZahradnik)
