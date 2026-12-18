# Grand Archive Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Grand Archive TCG set (**65 sets**, **7,917 cards**).

**Browse the full [Grand Archive Card Database](https://grandarchive.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Grand Archive TCG set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://grandarchive.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Grand-Archive-Card-CSV/main/sets/Grand-Archive-Mortal-Ambition-First-Edition.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Grand-Archive-Card-CSV/main/sets/Grand-Archive-Mortal-Ambition-First-Edition.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Grand-Archive-Card-CSV/main/sets/Grand-Archive-Mortal-Ambition-First-Edition.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Grand-Archive-Card-CSV/main/sets/Grand-Archive-Mortal-Ambition-First-Edition.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Grand Archive Card Database](https://grandarchive.tradingcarddex.com/database) covers every Grand Archive TCG set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Grand Archive Card Database](https://grandarchive.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Grand Archive Card CSV Index

**Total: 65 sets (7,917 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Event Packs](https://grandarchive.tradingcarddex.com/sets/event-packs-card-list) | 18 | [`sets/Grand-Archive-Event-Packs.csv`](sets/Grand-Archive-Event-Packs.csv) |
| [GenSeCha](https://grandarchive.tradingcarddex.com/sets/gensecha-card-list) | 11 | [`sets/Grand-Archive-GenSeCha.csv`](sets/Grand-Archive-GenSeCha.csv) |
| [Kickstarter Promotional](https://grandarchive.tradingcarddex.com/sets/kickstarter-promotional-card-list) | 8 | [`sets/Grand-Archive-Kickstarter-Promotional.csv`](sets/Grand-Archive-Kickstarter-Promotional.csv) |
| [LGS Demo 2022](https://grandarchive.tradingcarddex.com/sets/lgs-demo-2022-card-list) | 20 | [`sets/Grand-Archive-LGS-Demo-2022.csv`](sets/Grand-Archive-LGS-Demo-2022.csv) |
| [LGS Demo 2023](https://grandarchive.tradingcarddex.com/sets/lgs-demo-2023-card-list) | 29 | [`sets/Grand-Archive-LGS-Demo-2023.csv`](sets/Grand-Archive-LGS-Demo-2023.csv) |
| [Promotional 2022](https://grandarchive.tradingcarddex.com/sets/promotional-2022-card-list) | 13 | [`sets/Grand-Archive-Promotional-2022.csv`](sets/Grand-Archive-Promotional-2022.csv) |
| [Promotional 2023](https://grandarchive.tradingcarddex.com/sets/promotional-2023-card-list) | 30 | [`sets/Grand-Archive-Promotional-2023.csv`](sets/Grand-Archive-Promotional-2023.csv) |
| [Promotional 2024](https://grandarchive.tradingcarddex.com/sets/promotional-2024-card-list) | 176 | [`sets/Grand-Archive-Promotional-2024.csv`](sets/Grand-Archive-Promotional-2024.csv) |
| [Promotional 2025](https://grandarchive.tradingcarddex.com/sets/promotional-2025-card-list) | 136 | [`sets/Grand-Archive-Promotional-2025.csv`](sets/Grand-Archive-Promotional-2025.csv) |
| [Proxia's Vault](https://grandarchive.tradingcarddex.com/sets/proxia-s-vault-card-list) | 9 | [`sets/Grand-Archive-Proxias-Vault.csv`](sets/Grand-Archive-Proxias-Vault.csv) |
| [SquareLive Collaboration](https://grandarchive.tradingcarddex.com/sets/squarelive-collaboration-card-list) | 34 | [`sets/Grand-Archive-SquareLive-Collaboration.csv`](sets/Grand-Archive-SquareLive-Collaboration.csv) |
| [Supporter Pack 1](https://grandarchive.tradingcarddex.com/sets/supporter-pack-1-card-list) | 44 | [`sets/Grand-Archive-Supporter-Pack-1.csv`](sets/Grand-Archive-Supporter-Pack-1.csv) |
| [Supporter Pack 2](https://grandarchive.tradingcarddex.com/sets/supporter-pack-2-card-list) | 64 | [`sets/Grand-Archive-Supporter-Pack-2.csv`](sets/Grand-Archive-Supporter-Pack-2.csv) |
| [Supporter Pack 3](https://grandarchive.tradingcarddex.com/sets/supporter-pack-3-card-list) | 59 | [`sets/Grand-Archive-Supporter-Pack-3.csv`](sets/Grand-Archive-Supporter-Pack-3.csv) |
| [Dawn of Ashes First Edition](https://grandarchive.tradingcarddex.com/sets/dawn-of-ashes-first-edition-card-list) | 554 | [`sets/Grand-Archive-Dawn-of-Ashes-First-Edition.csv`](sets/Grand-Archive-Dawn-of-Ashes-First-Edition.csv) |
| [Dawn of Ashes Prelude](https://grandarchive.tradingcarddex.com/sets/dawn-of-ashes-prelude-card-list) | 119 | [`sets/Grand-Archive-Dawn-of-Ashes-Prelude.csv`](sets/Grand-Archive-Dawn-of-Ashes-Prelude.csv) |
| [Dawn of Ashes Alter Edition](https://grandarchive.tradingcarddex.com/sets/dawn-of-ashes-alter-edition-card-list) | 545 | [`sets/Grand-Archive-Dawn-of-Ashes-Alter-Edition.csv`](sets/Grand-Archive-Dawn-of-Ashes-Alter-Edition.csv) |
| [Dawn of Ashes Starter Decks](https://grandarchive.tradingcarddex.com/sets/dawn-of-ashes-starter-decks-card-list) | 109 | [`sets/Grand-Archive-Dawn-of-Ashes-Starter-Decks.csv`](sets/Grand-Archive-Dawn-of-Ashes-Starter-Decks.csv) |
| [Fractured Crown](https://grandarchive.tradingcarddex.com/sets/fractured-crown-card-list) | 187 | [`sets/Grand-Archive-Fractured-Crown.csv`](sets/Grand-Archive-Fractured-Crown.csv) |
| [Fractured Crown: Armaments](https://grandarchive.tradingcarddex.com/sets/fractured-crown-armaments-card-list) | 26 | [`sets/Grand-Archive-Fractured-Crown-Armaments.csv`](sets/Grand-Archive-Fractured-Crown-Armaments.csv) |
| [Alchemical Revolution](https://grandarchive.tradingcarddex.com/sets/alchemical-revolution-card-list) | 421 | [`sets/Grand-Archive-Alchemical-Revolution.csv`](sets/Grand-Archive-Alchemical-Revolution.csv) |
| [Alchemical Revolution First Edition](https://grandarchive.tradingcarddex.com/sets/alchemical-revolution-first-edition-card-list) | 16 | [`sets/Grand-Archive-Alchemical-Revolution-First-Edition.csv`](sets/Grand-Archive-Alchemical-Revolution-First-Edition.csv) |
| [Alchemical Revolution Starter Decks](https://grandarchive.tradingcarddex.com/sets/alchemical-revolution-starter-decks-card-list) | 111 | [`sets/Grand-Archive-Alchemical-Revolution-Starter-Decks.csv`](sets/Grand-Archive-Alchemical-Revolution-Starter-Decks.csv) |
| [Mercurial Heart](https://grandarchive.tradingcarddex.com/sets/mercurial-heart-card-list) | 377 | [`sets/Grand-Archive-Mercurial-Heart.csv`](sets/Grand-Archive-Mercurial-Heart.csv) |
| [Mercurial Heart First Edition](https://grandarchive.tradingcarddex.com/sets/mercurial-heart-first-edition-card-list) | 15 | [`sets/Grand-Archive-Mercurial-Heart-First-Edition.csv`](sets/Grand-Archive-Mercurial-Heart-First-Edition.csv) |
| [Re:Collection Shadowdancer](https://grandarchive.tradingcarddex.com/sets/re-collection-shadowdancer-card-list) | 34 | [`sets/Grand-Archive-Re-Collection-Shadowdancer.csv`](sets/Grand-Archive-Re-Collection-Shadowdancer.csv) |
| [Re:Collection Slime Sovereign](https://grandarchive.tradingcarddex.com/sets/re-collection-slime-sovereign-card-list) | 35 | [`sets/Grand-Archive-Re-Collection-Slime-Sovereign.csv`](sets/Grand-Archive-Re-Collection-Slime-Sovereign.csv) |
| [Mortal Ambition](https://grandarchive.tradingcarddex.com/sets/mortal-ambition-card-list) | 439 | [`sets/Grand-Archive-Mortal-Ambition.csv`](sets/Grand-Archive-Mortal-Ambition.csv) |
| [Mortal Ambition First Edition](https://grandarchive.tradingcarddex.com/sets/mortal-ambition-first-edition-card-list) | 28 | [`sets/Grand-Archive-Mortal-Ambition-First-Edition.csv`](sets/Grand-Archive-Mortal-Ambition-First-Edition.csv) |
| [Mortal Ambition Starter Decks](https://grandarchive.tradingcarddex.com/sets/mortal-ambition-starter-decks-card-list) | 63 | [`sets/Grand-Archive-Mortal-Ambition-Starter-Decks.csv`](sets/Grand-Archive-Mortal-Ambition-Starter-Decks.csv) |
| [Alchemical Revolution Alter Edition](https://grandarchive.tradingcarddex.com/sets/alchemical-revolution-alter-edition-card-list) | 64 | [`sets/Grand-Archive-Alchemical-Revolution-Alter-Edition.csv`](sets/Grand-Archive-Alchemical-Revolution-Alter-Edition.csv) |
| [Abyssal Heaven](https://grandarchive.tradingcarddex.com/sets/abyssal-heaven-card-list) | 402 | [`sets/Grand-Archive-Abyssal-Heaven.csv`](sets/Grand-Archive-Abyssal-Heaven.csv) |
| [Abyssal Heaven First Edition](https://grandarchive.tradingcarddex.com/sets/abyssal-heaven-first-edition-card-list) | 37 | [`sets/Grand-Archive-Abyssal-Heaven-First-Edition.csv`](sets/Grand-Archive-Abyssal-Heaven-First-Edition.csv) |
| [Re:Collection Heaven's Favored](https://grandarchive.tradingcarddex.com/sets/re-collection-heaven-s-favored-card-list) | 32 | [`sets/Grand-Archive-Re-Collection-Heavens-Favored.csv`](sets/Grand-Archive-Re-Collection-Heavens-Favored.csv) |
| [Re:Collection Idyll Corsage](https://grandarchive.tradingcarddex.com/sets/re-collection-idyll-corsage-card-list) | 41 | [`sets/Grand-Archive-Re-Collection-Idyll-Corsage.csv`](sets/Grand-Archive-Re-Collection-Idyll-Corsage.csv) |
| [Mercurial Heart Alter Edition](https://grandarchive.tradingcarddex.com/sets/mercurial-heart-alter-edition-card-list) | 65 | [`sets/Grand-Archive-Mercurial-Heart-Alter-Edition.csv`](sets/Grand-Archive-Mercurial-Heart-Alter-Edition.csv) |
| [Distorted Reflections](https://grandarchive.tradingcarddex.com/sets/distorted-reflections-card-list) | 425 | [`sets/Grand-Archive-Distorted-Reflections.csv`](sets/Grand-Archive-Distorted-Reflections.csv) |
| [Distorted Reflections First Edition](https://grandarchive.tradingcarddex.com/sets/distorted-reflections-first-edition-card-list) | 32 | [`sets/Grand-Archive-Distorted-Reflections-First-Edition.csv`](sets/Grand-Archive-Distorted-Reflections-First-Edition.csv) |
| [Distorted Reflections Starter Decks](https://grandarchive.tradingcarddex.com/sets/distorted-reflections-starter-decks-card-list) | 62 | [`sets/Grand-Archive-Distorted-Reflections-Starter-Decks.csv`](sets/Grand-Archive-Distorted-Reflections-Starter-Decks.csv) |
| [Mortal Ambition Draft Pack](https://grandarchive.tradingcarddex.com/sets/mortal-ambition-draft-pack-card-list) | 43 | [`sets/Grand-Archive-Mortal-Ambition-Draft-Pack.csv`](sets/Grand-Archive-Mortal-Ambition-Draft-Pack.csv) |
| [Phantom Monarchs](https://grandarchive.tradingcarddex.com/sets/phantom-monarchs-card-list) | 366 | [`sets/Grand-Archive-Phantom-Monarchs.csv`](sets/Grand-Archive-Phantom-Monarchs.csv) |
| [Phantom Monarchs First Edition](https://grandarchive.tradingcarddex.com/sets/phantom-monarchs-first-edition-card-list) | 34 | [`sets/Grand-Archive-Phantom-Monarchs-First-Edition.csv`](sets/Grand-Archive-Phantom-Monarchs-First-Edition.csv) |
| [Phantom Monarchs: Looking Glass Sights](https://grandarchive.tradingcarddex.com/sets/phantom-monarchs-looking-glass-sights-card-list) | 8 | [`sets/Grand-Archive-Phantom-Monarchs-Looking-Glass-Sights.csv`](sets/Grand-Archive-Phantom-Monarchs-Looking-Glass-Sights.csv) |
| [Re:Collection Brilliant Vestige](https://grandarchive.tradingcarddex.com/sets/recollection-brilliant-vestige-card-list) | 40 | [`sets/Grand-Archive-Re-Collection-Brilliant-Vestige.csv`](sets/Grand-Archive-Re-Collection-Brilliant-Vestige.csv) |
| [Mortal Ambition Alter Edition](https://grandarchive.tradingcarddex.com/sets/mortal-ambition-alter-edition-card-list) | 62 | [`sets/Grand-Archive-Mortal-Ambition-Alter-Edition.csv`](sets/Grand-Archive-Mortal-Ambition-Alter-Edition.csv) |
| [Radiant Origins](https://grandarchive.tradingcarddex.com/sets/radiant-origins-card-list) | 628 | [`sets/Grand-Archive-Radiant-Origins.csv`](sets/Grand-Archive-Radiant-Origins.csv) |
| [Radiant Origins First Edition](https://grandarchive.tradingcarddex.com/sets/radiant-origins-first-edition-card-list) | 95 | [`sets/Grand-Archive-Radiant-Origins-First-Edition.csv`](sets/Grand-Archive-Radiant-Origins-First-Edition.csv) |
| [Radiant Origins Pantheon Decks](https://grandarchive.tradingcarddex.com/sets/radiant-origins-pantheon-decks-card-list) | 258 | [`sets/Grand-Archive-Radiant-Origins-Pantheon-Decks.csv`](sets/Grand-Archive-Radiant-Origins-Pantheon-Decks.csv) |
| [Radiant Origins: Armaments](https://grandarchive.tradingcarddex.com/sets/radiant-origins-armaments-card-list) | 21 | [`sets/Grand-Archive-Radiant-Origins-Armaments.csv`](sets/Grand-Archive-Radiant-Origins-Armaments.csv) |
| [Radiant Origins: Pantheon](https://grandarchive.tradingcarddex.com/sets/radiant-origins-pantheon-card-list) | 50 | [`sets/Grand-Archive-Radiant-Origins-Pantheon.csv`](sets/Grand-Archive-Radiant-Origins-Pantheon.csv) |
| [.asphodel/paradise](https://grandarchive.tradingcarddex.com/sets/asphodel-paradise-card-list) | 459 | [`sets/Grand-Archive-asphodel-paradise.csv`](sets/Grand-Archive-asphodel-paradise.csv) |
| [.asphodel/paradise First Edition](https://grandarchive.tradingcarddex.com/sets/asphodel-paradise-first-edition-card-list) | 36 | [`sets/Grand-Archive-asphodel-paradise-First-Edition.csv`](sets/Grand-Archive-asphodel-paradise-First-Edition.csv) |
| [.asphodel/paradise Grimoire](https://grandarchive.tradingcarddex.com/sets/asphodel-paradise-grimoire-card-list) | 21 | [`sets/Grand-Archive-asphodel-paradise-Grimoire.csv`](sets/Grand-Archive-asphodel-paradise-Grimoire.csv) |
| [.asphodel/paradise Starter Decks](https://grandarchive.tradingcarddex.com/sets/asphodel-paradise-starter-decks-card-list) | 63 | [`sets/Grand-Archive-asphodel-paradise-Starter-Decks.csv`](sets/Grand-Archive-asphodel-paradise-Starter-Decks.csv) |
| [.asphodel/paradise: Pantheon](https://grandarchive.tradingcarddex.com/sets/asphodel-paradise-pantheon-card-list) | 14 | [`sets/Grand-Archive-asphodel-paradise-Pantheon.csv`](sets/Grand-Archive-asphodel-paradise-Pantheon.csv) |
| [Distorted Reflections Alter Edition](https://grandarchive.tradingcarddex.com/sets/distorted-reflections-alter-edition-card-list) | 125 | [`sets/Grand-Archive-Distorted-Reflections-Alter-Edition.csv`](sets/Grand-Archive-Distorted-Reflections-Alter-Edition.csv) |
| [.asphodel/cantabile](https://grandarchive.tradingcarddex.com/sets/asphodel-cantabile-card-list) | 356 | [`sets/Grand-Archive-asphodel-cantabile.csv`](sets/Grand-Archive-asphodel-cantabile.csv) |
| [.asphodel/cantabile Event Pack](https://grandarchive.tradingcarddex.com/sets/asphodel-cantabile-event-pack-card-list) | 56 | [`sets/Grand-Archive-asphodel-cantabile-Event-Pack.csv`](sets/Grand-Archive-asphodel-cantabile-Event-Pack.csv) |
| [.asphodel/cantabile First Edition](https://grandarchive.tradingcarddex.com/sets/asphodel-cantabile-first-edition-card-list) | 32 | [`sets/Grand-Archive-asphodel-cantabile-First-Edition.csv`](sets/Grand-Archive-asphodel-cantabile-First-Edition.csv) |
| [.asphodel/cantabile: Opus Spotlights](https://grandarchive.tradingcarddex.com/sets/asphodel-cantabile-opus-spotlights-card-list) | 7 | [`sets/Grand-Archive-asphodel-cantabile-Opus-Spotlights.csv`](sets/Grand-Archive-asphodel-cantabile-Opus-Spotlights.csv) |
| [.asphodel/cantabile: Pantheon](https://grandarchive.tradingcarddex.com/sets/asphodel-cantabile-pantheon-card-list) | 19 | [`sets/Grand-Archive-asphodel-cantabile-Pantheon.csv`](sets/Grand-Archive-asphodel-cantabile-Pantheon.csv) |
| [Pantheon Deck Hemomancer](https://grandarchive.tradingcarddex.com/sets/pantheon-deck-hemomancer-card-list) | 80 | [`sets/Grand-Archive-Pantheon-Deck-Hemomancer.csv`](sets/Grand-Archive-Pantheon-Deck-Hemomancer.csv) |
| [Pantheon Deck Sky’s Cantatrice](https://grandarchive.tradingcarddex.com/sets/pantheon-deck-skys-cantatrice-card-list) | 82 | [`sets/Grand-Archive-Pantheon-Deck-Sky-s-Cantatrice.csv`](sets/Grand-Archive-Pantheon-Deck-Sky-s-Cantatrice.csv) |
| [Re:Collection Master Directive](https://grandarchive.tradingcarddex.com/sets/recollection-master-directive-card-list) | 35 | [`sets/Grand-Archive-Re-Collection-Master-Directive.csv`](sets/Grand-Archive-Re-Collection-Master-Directive.csv) |
| [Re:Collection Sky's Cantatrice](https://grandarchive.tradingcarddex.com/sets/recollection-skys-cantatrice-card-list) | 37 | [`sets/Grand-Archive-Re-Collection-Skys-Cantatrice.csv`](sets/Grand-Archive-Re-Collection-Skys-Cantatrice.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
