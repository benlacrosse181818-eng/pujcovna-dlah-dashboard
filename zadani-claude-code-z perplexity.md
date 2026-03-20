# Zadání: Půjčovna dlah — Interaktivní dashboard

## Přehled projektu

Vytvoř webovou aplikaci (fullstack) pro vizualizaci dat z půjčovny motodlah (rehabilitační přístroje). Aplikace čte data z nahraného Excel souboru a zobrazuje dva hlavní přehledy:

1. **Porovnání roků po měsících** — počet zápůjček (lidí) a celkových dnů, absolutně i procentuálně
2. **Přehled motodlah** — statistiky podle výrobního čísla přístroje (kolik dnů byl pryč, kolik zápůjček udělal)

Klíčový požadavek: uživatel musí mít možnost **nahrát nový Excel soubor** (stejný formát, ale s novějšími/většími daty), a dashboard se přepočítá.

---

## Tech stack

- **Frontend:** React + TypeScript + Tailwind CSS + shadcn/ui + Recharts
- **Backend:** Node.js (Express nebo podobný) — parsuje nahraný Excel
- **Excel parsing:** `xlsx` (SheetJS) nebo `exceljs` na backendu
- **Jazyk UI:** čeština (všechny labely, měsíce, popisy)

---

## Struktura Excel souboru

Soubor `Pujcovna-dlahy.xlsx` obsahuje tyto listy:

### Roční listy (pojmenované číslem roku: `2023`, `2024`, `2025`, `2026`, ...)

Každý řádek = jedna zápůjčka. Sloupce (začínají od B, sloupec A je pořadové číslo):

| Sloupec | Header (může se mírně lišit) | Popis |
|---------|------------------------------|-------|
| B | `DLAHA` | Typ přístroje, např. "Artromot K1", "Artromot S4", "TT Tigo" |
| C | `číslo` nebo `VÝROBNÍ ČÍSLO` | Výrobní číslo přístroje (identifikátor) — může být číslo nebo text |
| D | `OD KDY` | Datum začátku zápůjčky (Excel datum) |
| E | `DO KDY` | Datum konce zápůjčky (Excel datum) |
| F | `Počet` nebo `počet` | Počet dnů zápůjčky (číslo, ale může být NULL — v tom případě vypočítat z D a E) |
| G | `Jméno` / `Jméno a příjmení` | Jméno klienta |
| H | `Kč/den` / `Kč/DEN` | Cena za den |
| I | `Vráceno dne` | Datum vrácení |
| J | `Cena` / `Celkem` | Celková cena |
| K | `Kdo doporučil` | Zdroj doporučení |
| L | `Poznámka` | Volný text |

### Ignorované listy

Listy `list1`, `Slovensko`, `List 3` (a jakékoliv další ne-číselné) — **ignorovat**. Zpracovávat pouze listy, jejichž název je číslo (rok).

---

## Logika zpracování dat

### 1. Detekce roků

Projdi všechny listy v Excelu. Pokud je název listu číslo (regex `^\d{4}$`), zpracuj ho jako data za daný rok. Dynamicky — nečekej pevný počet roků.

### 2. Detekce neúplného roku

Aktuální rok (nebo poslední rok) může být neúplný. Poznáš to tak, že nemá data pro všech 12 měsíců. Pokud rok nemá záznamy za všech 12 měsíců, označ ho jako `probíhá` / `neúplný`. U neúplného roku nezobrazuj YoY delta v KPI kartách a v tabulce celkových součtů porovnávej jen úplné roky.

### 3. Přiřazení záznamu k roku

Rok záznamu urči z **názvu listu** (sheet name), ne z data OD KDY. Pokud OD KDY ukazuje na jiný rok než je název listu, záznam přesto patří k roku listu (s výjimkou: pokud OD KDY ukazuje na úplně jiný rok a DO KDY taky, záznam přeskoč — je to chyba v datech).

### 4. Výpočet dnů

- Pokud sloupec F (`Počet`/`počet`) obsahuje kladné číslo → použij ho
- Pokud je NULL/prázdný → vypočítej jako `(DO KDY - OD KDY).days`, minimum 1
- Pokud ani OD KDY/DO KDY nejsou platná data → přeskoč řádek

### 5. Agregace pro "Porovnání roků" (sekce 1)

Pro každý rok a měsíc spočítej:
- **Počet zápůjček (lidí)** = počet řádků (záznamů) v daném měsíci
- **Celkový počet dnů** = součet dnů (sloupec F nebo vypočítaný) v daném měsíci

Měsíc urči z datumu OD KDY.

### 6. Agregace pro "Přehled motodlah" (sekce 2)

Pro každý unikátní výrobní číslo (sloupec C) spočítej:
- **Celkový počet zápůjček** = kolik řádků má dané výrobní číslo
- **Celkový počet dnů pryč** = součet dnů, ale **od každé zápůjčky odečti 2 dny** (1 den doručení + 1 den zpáteční cesta). Minimum 0 dnů na zápůjčku.
- **Roční breakdown** = totéž rozepsané po rocích
- **Typ přístroje** = sloupec B (normalizuj: "Artromot k1" → "Artromot K1", "Artormot K1" → "Artromot K1", "TT Tigo DK"/"TT tigo DK"/"TT Tigo DKHK" → "TT Tigo", "mobi" → "Mobi", "Aktive K" → "Artromot Aktiv")

---

## Funkce nahrávání souboru

### Upload flow

1. V headeru (nebo v nějaké admin/settings sekci) bude **tlačítko "Nahrát nový Excel"**
2. Po kliknutí se otevře file picker (accept `.xlsx`)
3. Soubor se odešle na backend (`POST /api/upload`)
4. Backend ho naparsuje, vypočítá obě agregace, a vrátí zpracovaná data jako JSON
5. Frontend aktualizuje dashboard
6. Backend uloží soubor na disk (nebo do DB) — aby po restartu serveru data zůstala
7. Při startu serveru: pokud existuje uložený soubor, načti ho automaticky. Pokud ne, zobraz prázdný stav s výzvou k nahrání.

### Prázdný stav

Pokud žádný soubor ještě nebyl nahrán, zobraz čistou stránku s:
- Nadpisem "Půjčovna dlah"
- Velkou upload zónou (drag & drop nebo kliknutí) s textem "Nahrajte soubor Pujcovna-dlahy.xlsx pro zobrazení dashboardu"

---

## Sekce 1: Porovnání roků po měsících

### KPI karty (nahoře)

Pro každý rok jedna karta. Dynamický počet karet (ne pevně 4). Každá karta zobrazí:
- Číslo roku + barevný puntík
- Celkový počet zápůjček (bold, velký)
- Celkový počet dnů
- YoY delta (% změna oproti předchozímu roku) — zelená pro +, červená pro −
- Neúplný rok: badge "probíhá", poznámka "Led–Bře (neúplný)" místo delta

Barvy roků (přiděluj dynamicky, cyklicky):
```
hsl(207, 75%, 42%)  // modrá
hsl(150, 50%, 42%)  // zelená
hsl(35, 85%, 55%)   // oranžová
hsl(320, 55%, 48%)  // růžová/magenta
hsl(260, 60%, 50%)  // fialová (pokud je víc roků)
```

### Ovládací panel

Toogly/přepínače:
- **Metrika:** Zápůjčky (lidí) | Dny
- **Zobrazení:** Absolutní | Procentní
- **Typ grafu:** Sloupcový | Čárový
- **Základ (%)** — jen v procentním režimu: výběr roku jako 0% base
- **Roky:** toggle buttony pro zapnutí/vypnutí jednotlivých roků v grafu

### Graf (Recharts)

- Osa X: 12 měsíců (Led, Úno, Bře, Dub, Kvě, Čvn, Čvc, Srp, Zář, Říj, Lis, Pro)
- Osa Y: hodnota metriky
- Sloupcový / čárový dle přepínače
- Barevné série podle roku
- Tooltip s hodnotami
- Procentní režim: % změna oproti zvolenému base roku

### Tabulka "Měsíční přehled"

- Řádky: 12 měsíců (celé názvy) + řádek "Celkem"
- Sloupce: Měsíc, pak každý vybraný rok, pak sloupec "Změna" (% mezi posledními dvěma roky)
- Neúplný rok: měsíce bez dat zobrazit jako "—"
- Celkový řádek: porovnání jen úplných roků

---

## Sekce 2: Přehled motodlah

Oddělená sekce pod sekcí 1, s vlastním nadpisem "Přehled motodlah" a podnázvem "(−2 dny na zápůjčku za doručení)".

### KPI karty

4 karty:
- Počet přístrojů (unikátních výrobních čísel)
- Zápůjček celkem
- Dnů celkem (po odpočtu 2 dnů/zápůjčku)
- Průměr dnů na zápůjčku

### Graf

- **Výchozí:** horizontální bar chart — Top 10 přístrojů podle počtu zápůjček
- **Po kliknutí na řádek v tabulce:** detail konkrétního přístroje — sloupcový graf po rocích, duální osy (zápůjčky vlevo, dny vpravo), tlačítko "← Zpět na přehled"

### Filtry

- **Hledat:** fulltext pole pro výrobní číslo nebo typ
- **Typ:** select box (Artromot K1, Artromot S4, TT Tigo, ...)
- **Rok:** select box — jen přístroje aktivní v daném roce

### Tabulka

Sloupce:
- Výr. číslo (mono font)
- Typ (badge)
- Zápůjčky (celkem, bold)
- Dny celkem
- Prům. dnů (dny / zápůjčky)
- Sloupeček za každý rok: "X / Yd" (X = zápůjčky, Y = dny)

Řazení: kliknutím na hlavičku sloupce (sort asc/desc).
Stránkování: 25 řádků na stránku.
Klikatelné řádky — klik přepne graf na detail.
Filtr: skrýt přístroje s méně než 3 zápůjčkami (aby tabulka nebyla zahlcená).

---

## Design

- Čistý, profesionální look — světlé pozadí, karty se stínem
- Font: General Sans z Fontshare (nebo Inter jako fallback)
- Barvy: cool blue/teal medical theme
- Responsive: funguje na desktopu i tabletu
- Header: sticky, s názvem "Půjčovna dlah" a tlačítkem pro upload
- Čísla formátovat česky (mezera jako oddělovač tisíců, čárka pro desetiny)

---

## API endpointy

```
POST /api/upload          — nahrání .xlsx souboru, vrátí zpracovaná data
GET  /api/data            — vrátí aktuálně zpracovaná data (pokud existují)
```

### Formát odpovědi (JSON)

```json
{
  "years": ["2023", "2024", "2025", "2026"],
  "partialYears": { "2026": "Data k 20. 3. 2026 (březen neúplný)" },
  "monthlyComparison": {
    "2023": {
      "people": { "1": 62, "2": 82, ... },
      "days": { "1": 1010, "2": 1854, ... }
    },
    ...
  },
  "devices": [
    {
      "serial": "42583",
      "name": "Artromot K1",
      "totalRentals": 46,
      "totalDays": 751,
      "yearly": {
        "2023": { "rentals": 14, "days": 249 },
        "2024": { "rentals": 17, "days": 231 },
        ...
      }
    },
    ...
  ]
}
```

---

## Normalizace typů přístrojů

Při parsování Excelu normalizuj typy:

```
"Artromot K1"     → "Artromot K1"
"Artromot k1"     → "Artromot K1"
"Artormot K1"     → "Artromot K1"
"TT Tigo DK"      → "TT Tigo"
"TT tigo DK"      → "TT Tigo"
"TT Tigo DKHK"    → "TT Tigo"
"Tigo"             → "TT Tigo"
"mobi"             → "Mobi"
"Aktive K"         → "Artromot Aktiv"
"Artromot E2 compact" → "Artromot E2 Compact"
```

Ostatní typy nech jak jsou (jen trim whitespace).

---

## Soubor k testování

Přiložený soubor `Pujcovna-dlahy.xlsx` použij pro testování. Očekávané výsledky:

- **2023:** 933 zápůjček, 20 813 dnů
- **2024:** 1 022 zápůjček, 23 856 dnů (+9.5% / +14.6%)
- **2025:** 1 069 zápůjček, 25 414 dnů (+4.6% / +6.5%)
- **2026:** 230 zápůjček, 4 036 dnů (neúplný rok, Led–Bře)
- **Přístrojů s 3+ zápůjčkami:** cca 131
- **Top přístroj:** #42583 (Artromot K1) — 46 zápůjček, 751 dnů (po odpočtu)

---

## Shrnutí klíčových požadavků

1. ✅ Nahrávání Excel souboru přes UI (drag & drop nebo file picker)
2. ✅ Automatický parsing — dynamické roky, ne hardcoded
3. ✅ Možnost přenahrát novější soubor (dashboard se přepočítá)
4. ✅ Persistentní uložení — data přežijí restart serveru
5. ✅ Dvě hlavní sekce: porovnání roků + přehled motodlah
6. ✅ Interaktivní ovládání (přepínače metriky, zobrazení, typu grafu)
7. ✅ Procentuální porovnání s volitelným base rokem
8. ✅ Odpočet 2 dnů na zápůjčku v sekci motodlah
9. ✅ Řazení, filtrování, stránkování v tabulce přístrojů
10. ✅ Kliknutí na přístroj zobrazí detail v grafu
11. ✅ České UI (labely, měsíce, formátování čísel)
