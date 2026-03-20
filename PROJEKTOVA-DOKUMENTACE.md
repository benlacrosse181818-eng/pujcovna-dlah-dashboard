# Projektová dokumentace: Půjčovna dlah — Interaktivní dashboard

## 1. Základní informace

| Položka | Hodnota |
|---------|---------|
| **Název projektu** | Půjčovna dlah — Dashboard |
| **Typ** | Fullstack webová aplikace |
| **Jazyk UI** | Čeština |
| **Stav** | Zahájení projektu |
| **Datum zahájení** | 2026-03-20 |

## 2. Popis projektu

Webová aplikace pro vizualizaci dat z půjčovny motodlah (rehabilitační přístroje). Uživatel nahraje Excel soubor s daty o zápůjčkách a aplikace zobrazí dva hlavní přehledy:

1. **Porovnání roků po měsících** — počet zápůjček a celkových dnů, absolutně i procentuálně
2. **Přehled motodlah** — statistiky podle výrobního čísla přístroje

## 3. Tech stack

| Vrstva | Technologie |
|--------|-------------|
| **Frontend** | React + TypeScript + Tailwind CSS + shadcn/ui + Recharts |
| **Backend** | Node.js (Express) |
| **Excel parsing** | xlsx (SheetJS) nebo exceljs |
| **Build** | Vite (předpoklad) |

## 4. Architektura

```
┌─────────────────────────────────────────┐
│              Frontend (React)            │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ │
│  │ Upload  │ │ Sekce 1  │ │ Sekce 2  │ │
│  │  zóna   │ │ Porovnání│ │ Přehled  │ │
│  │         │ │  roků    │ │ motodlah │ │
│  └─────────┘ └──────────┘ └──────────┘ │
└──────────────────┬──────────────────────┘
                   │ REST API
┌──────────────────┴──────────────────────┐
│           Backend (Express)              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐│
│  │ Upload   │ │ Parser   │ │ Storage  ││
│  │ endpoint │ │ Excel    │ │ (disk)   ││
│  └──────────┘ └──────────┘ └──────────┘│
└─────────────────────────────────────────┘
```

## 5. API endpointy

| Metoda | Endpoint | Popis |
|--------|----------|-------|
| `POST` | `/api/upload` | Nahrání .xlsx souboru, vrátí zpracovaná data |
| `GET` | `/api/data` | Vrátí aktuálně zpracovaná data (pokud existují) |

## 6. Hlavní funkce

### 6.1 Nahrávání souboru
- Drag & drop nebo file picker (.xlsx)
- Persistentní uložení na disk
- Automatické načtení při startu serveru
- Prázdný stav s výzvou k nahrání

### 6.2 Sekce 1: Porovnání roků po měsících
- KPI karty s YoY delta (dynamický počet roků)
- Přepínače: metrika (zápůjčky/dny), zobrazení (absolutní/procentní), typ grafu (sloupcový/čárový)
- Procentuální porovnání s volitelným base rokem
- Měsíční tabulka s celkovými součty
- Detekce neúplného roku

### 6.3 Sekce 2: Přehled motodlah
- KPI karty (počet přístrojů, zápůjčky, dny, průměr)
- Top 10 graf + detail přístroje po rocích
- Filtry: fulltext, typ, rok
- Tabulka se řazením, stránkováním (25/strana), min. 3 zápůjčky
- Odpočet 2 dnů na zápůjčku (doručení)

### 6.4 Zpracování dat
- Dynamická detekce roků (listy s číselným názvem)
- Normalizace typů přístrojů (překlepy, varianty)
- Výpočet dnů z dat pokud chybí
- České formátování čísel

## 7. Očekávané výsledky (testovací soubor)

| Rok | Zápůjčky | Dny | YoY zápůjčky | YoY dny |
|-----|----------|-----|--------------|---------|
| 2023 | 933 | 20 813 | — | — |
| 2024 | 1 022 | 23 856 | +9,5 % | +14,6 % |
| 2025 | 1 069 | 25 414 | +4,6 % | +6,5 % |
| 2026 | 230 | 4 036 | neúplný | neúplný |

- Přístrojů s 3+ zápůjčkami: cca 131
- Top přístroj: #42583 (Artromot K1) — 46 zápůjček, 751 dnů

## 8. Design

- Čistý, profesionální look — světlé pozadí, karty se stínem
- Font: General Sans (Fontshare) / Inter (fallback)
- Barvy: cool blue/teal medical theme
- Responsive: desktop + tablet
- Sticky header s názvem a upload tlačítkem
- České formátování čísel (mezera jako tisíce, čárka pro desetiny)

## 9. Struktura projektu (plánovaná)

```
pujcovna-dlah/
├── client/                # React frontend
│   ├── src/
│   │   ├── components/    # UI komponenty
│   │   ├── hooks/         # Custom hooks
│   │   ├── types/         # TypeScript typy
│   │   └── utils/         # Pomocné funkce
│   └── package.json
├── server/                # Express backend
│   ├── src/
│   │   ├── routes/        # API endpointy
│   │   ├── services/      # Excel parser, agregace
│   │   └── storage/       # Uložené soubory
│   └── package.json
├── PROJEKTOVA-DOKUMENTACE.md
├── PROJEKTOVY-DENIK.md
└── README.md
```
