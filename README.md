# Wild Arms 2nd Ignition — English Retranslation (PS1)

A new English translation of **Wild Arms 2nd Ignition** (PS1) translated directly from the Japanese script and distributed as `.xdelta` patches for the Japanese **Rev 1** discs.

Dialogue, books and journal entries, menus, battle text, radio lines, names, area titles, boss cards, character select captions, name entry tabs (`Hira` / `Kata` / `ABC`), and graphic text images are translated on both discs.

## Download

Download the patches from the [**Releases**](https://github.com/maliquem/Wild-Arms-2-English-Retranslation/releases/latest) page:

- `Wild Arms - 2nd Ignition (Retranslation) Patch.zip` (both discs in one archive)
- `wildarms2_en_disco1.xdelta` (Disc 1 patch)
- `wildarms2_en_disco2.xdelta` (Disc 2 patch)

## How to Apply

1. Provide your own legal dump of the Japanese **Rev 1** discs (`.bin`/`.cue`).
2. Apply each `.xdelta` patch to its matching `.bin` file using [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) or `xdelta3`.
3. Keep the original filenames so the `.cue` sheets continue to reference the patched `.bin` files.
4. Open the `.cue` file in your emulator (tested in DuckStation).

### Verified SHA-1 Checksums

| Disc | Original (JP Rev 1) | Patched (EN) |
| :--- | :--- | :--- |
| **Disc 1** | `524a462dcbc5052a370da3eab1ad34aea135cf97` | `012cb6a52c67edd6ba50b90483fac1d930b255e6` |
| **Disc 2** | `54e22e8ced10b7a337b1a6adf775e234a6a753fe` | `20b32b81fff7c2a5b1e3c8be27b46cbbaf0c3665` |

## What's Included in This Repository

This repository intentionally contains **only the final translation data**, comparison screenshots, and documentation.

| File | Entries | Description |
| :--- | ---: | :--- |
| `textos/traducao_revisada/saida/traducao_final.jsonl` | 9,549 | Main dialogue, events, radio, and system text |
| `textos/traducao_revisada/saida/textos_novos.jsonl` | 85 | Books, journal entries, and narrations |
| `textos/traducao_revisada/saida/menus_novos.jsonl` | 281 | Additional menu strings and event prompts |
| `textos/traducao_revisada/saida/nomes_en.tsv` | 223 | Item, skill, and entity names |
| `textos/traducao_revisada/saida/curtos_en.tsv` | 84 | Short UI labels, commands, and battle prompts |
| `textos/traducao_revisada/saida/titulos_en.tsv` | 68 | Location/area titles |
| `textos/traducao_revisada/saida/chefes_en.tsv` | 50 | Boss intro card names |

## Known Limits

- **Still untranslated / out of scope:**
  - Japanese subtitle on the title logo graphic (`OPENING.EXE`).
  - Ending credits FMV on Disc 2 (`STR/WA2ED2.STR`).
  - PS1 Memory Card BIOS save title and anti-modchip boot warning.
  - Odessa katakana password (`b039.044F6`, `util.62244`) — kept intentionally.
- **Minor cosmetic issue:** Battle banners with repeated enemies currently lack a space before the enemy letter (e.g. `AngolmoisB's`).
- **Testing status:** Opening sequences, character select, name entry, Withered Ruins field, main menu, Items, Equip, System, Button Setup, and Disc 1/Disc 2 boot/load screens were verified in DuckStation. A full start-to-finish playthrough (radio conversations, shops, late-game battles, disc swap, and real hardware) has not been completed yet. Reports are welcome.

## Official US Localization vs. New Retranslation

Same scenes, same moments. **Left:** official US release (2000). **Right:** this retranslation.

> *Note: These comparison screenshots were captured from an earlier build running in the PC recompilation, so the current disc patch may differ slightly (for example, the character select captions and name entry tabs are now translated in the latest release).*

### Character Select
![Character Select comparison](comparativo/01_character_select.png)

### Name Entry
![Name Entry comparison](comparativo/02_name_entry.png)

### Withered Ruins
![Withered Ruins comparison](comparativo/03_withered_ruins.png)

### New Unit
![New Unit comparison](comparativo/04_new_unit.png)

### Chances
*Official: "If this mission isn't active, I probably won't get chosen." — New: "Word is, if you stand out on this mission, you might get picked..."*
![Chances comparison](comparativo/05_chances.png)

### Liability
![Liability comparison](comparativo/06_liability.png)

### Don't Get in the Way
![Don't Get in the Way comparison](comparativo/07_dont_get_in_the_way.png)

### Mission
![Mission comparison](comparativo/08_mission.png)

### Main Menu
![Main Menu comparison](comparativo/09_menu.png)

### Items
![Items comparison](comparativo/10_items.png)

## Tools

- **[GameTrans](https://github.com/maliquem/gametrans)** — used to manage the translation workflow, glossary consistency, editorial checks, lint, and full-script quality review.

## Disclaimer

This is a non-commercial fan translation patch. No game ROMs, ISOs, or copyrighted binary assets are hosted in this repository or its releases. You must own the original Japanese PlayStation discs to use the patches.
