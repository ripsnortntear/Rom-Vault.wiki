# 🗂️ 1G1R Curation, MAME/Neo Geo Split & Metadata

---

## 1. 1G1R (1 Game 1 ROM) Archive Policy

* `scripts/cleanup-1g1r.mjs` (`npm run audit-1g1r`, `npm run cleanup-1g1r`) enforces a strict 1G1R catalog across all 18 platforms:
  * **Arcade Clones:** Bootlegs and regional clones are isolated to `clones_backup/` rather than deleted.
  * **Missing Parent Fallback:** When a canonical parent ROM is absent, the highest-ranking English/regional clone (e.g., `sf2ceub`, `gapluse`, `daytona93`) is retained so no playable game is lost.
  * **Console Safeguards:** Multi-disc titles, BIOS processors, and distinct same-name titles by different developers are preserved.

---

## 2. MAME vs. Neo Geo (`fbneo`) & BIOS Separation

* **MAME (`mame/roms/`) vs. Neo Geo (`neogeo/roms/`):**
  * Neo Geo MVS/AES titles run under `fbneo` in `neogeo/roms/` with `EJS_biosUrl = "/roms/api/bios/neogeo.zip?system=neogeo"` wired in `MobileEmulatorView.tsx`.
  * Hyper NeoGeo 64 (`snk/hng64.cpp`) titles (`bbust2.zip`, `buriki.zip`, `fatfurwa.zip`, `roadedge.zip`, `sams64.zip`, `sams64_2.zip`, `xrally.zip`) require MAME and remain in `mame/roms/`.
* **BIOS Exclusion:** `neogeo.zip`, `v4bios.zip` (MPU4 Video Firmware), and `hng64.zip` remain on disk for emulator dependencies while being excluded from the playable catalog in `src/lib/scanner.ts`.

---

## 3. Metadata & Sequel Matching

* **MAME `gamelist.xml`:** `readGamelistXmlMap()` parses canonical arcade titles, release dates, developers, publishers, and descriptions.
* **IGDB Sequel Protection:** `findBestIgdbMatch()` and `extractSequelNumber()` prevent numbered sequels (e.g. *Dark Cloud 2*, *Devil May Cry 2*) from colliding with unnumbered prequels.
