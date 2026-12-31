# Nabat distributed fonts — notices and license terms

This notice and the two license files in `licenses/` cover the two exact WOFF2
font files distributed with the Joint-R1 portable package and identical copies
located in the local evidence tree:

| File | Bytes | SHA-256 |
|---|---:|---|
| `fonts/philosopher-regular.woff2` | 17,208 | `f7ab76eabae9906f1ed2838b64118ed13f1516c4fa50cf4c72fb871091e1a92f` |
| `fonts/nabat-sans-regular.woff2` | 15,904 | `7bba4b3db26ba3539cee560840275c2274ff520686ac9a3c41e4bfd6fd17fee4` |

Both are Modified Versions of fonts originally published in the
`https://github.com/google/fonts` repository, snapshot commit
`d50d12f162efc7bde4ce60f64b03949c56c9f317` (2026-12-26T03:01:53Z). Both are
licensed under the **SIL Open Font License, Version 1.1** (OFL 1.1) and are not
sold by themselves. The full, byte-identical upstream OFL texts are shipped in
`licenses/`:

- `licenses/Philosopher-OFL.txt` — 4,393 bytes, SHA-256 `f1e511c19c29907ff2e7a3a575e7fa4cbbf5cedf551a0044db74cf4dc52fde89`
- `licenses/PT-Sans-OFL.txt` — 4,425 bytes, SHA-256 `2758cf7a872827f39661cf8cc24188113c030447aefb5ca7145993650076ca8c`

Each distributed copy must include this notice (or equivalent human-readable
attribution), the applicable copyright notice, and the full OFL 1.1 text. The
license files are not fetched at runtime.

## Philosopher Regular (subset with authored symbols)

- **Distributed file:** `fonts/philosopher-regular.woff2` (17,208 bytes,
  SHA-256 `f7ab76eabae9906f1ed2838b64118ed13f1516c4fa50cf4c72fb871091e1a92f`).
- **Upstream file:** `ofl/philosopher/Philosopher-Regular.ttf` in
  `google/fonts` at commit `d50d12f162efc7bde4ce60f64b03949c56c9f317`
  (111,676 bytes, SHA-256
  `e1cba0b5003b5694f1d6cc0fbe629f78362ad38a9ffd4d0cb7abfd9698a575ed`).
- **Upstream project metadata:** `METADATA.pb` / `upstream_info.md` record
  `https://github.com/googlefonts/philosopher` commit
  `9983715d443b6be727d886cd16bce241cf9ad0b7` (developed upstream at
  `https://github.com/alexeiva/philosopher`).
- **Copyright notice:** `Copyright 2011 The Philosopher Project Authors (https://github.com/alexeiva/philosopher)`
- **License:** SIL Open Font License 1.1.
- **Reserved Font Name:** none declared in the upstream OFL text or
  `METADATA.pb`.
- **Modifications:** WOFF2 glyph subset (printable ASCII, basic Cyrillic and
  selected UI punctuation); TrueType hinting removed; layout features kept;
  27 newly authored vector glyphs added for 23 preview UI symbols
  (`↑ → ↔ ⇄ ▣ ▲ ◀ ◆ ○ ◎ ● ★ ☠ ☰ ♛ ⚒ ✓ ✕ ✗ ✶ 🎲 🔒 🔔`, rendered as simple
  monochrome shapes) and four math signs (`− ≈ ≤ ≥`). The original family,
  full name and PostScript name (`Philosopher`, `Philosopher Regular`,
  `Philosopher-Regular`) are retained. Embedded copyright/trademark/license
  records are preserved (name IDs 0, 7, 13, 14).

## Nabat Sans Regular (modified subset of PT Sans Regular)

- **Distributed file:** `fonts/nabat-sans-regular.woff2` (15,904 bytes,
  SHA-256 `7bba4b3db26ba3539cee560840275c2274ff520686ac9a3c41e4bfd6fd17fee4`).
- **Upstream file:** `ofl/ptsans/PT_Sans-Web-Regular.ttf` in `google/fonts` at
  commit `d50d12f162efc7bde4ce60f64b03949c56c9f317` (442,960 bytes, SHA-256
  `9cc831490532009bae2b3ce0d39c62adfc889060beb421593bfd9d2396d0f10a`).
- **Upstream project metadata:** `METADATA.pb` / `upstream_info.md` record
  `https://github.com/googlefonts/ptsans` commit
  `bcb93f7b9b2c39cf3c75d87be570444f91d0f0b6`; `upstream_info.md` states that
  Google Fonts ships these TTF binaries and that this commit is functionally
  equivalent to them.
- **Copyright notices (both retained):**
  - Upstream font name ID 0: `Copyright © 2009 ParaType Ltd. All rights reserved.`
  - Upstream OFL text header (also font name ID 13): `Copyright (c) 2010, ParaType Ltd. (http://www.paratype.com/public), with Reserved Font Names "PT Sans", "PT Serif" and "ParaType".`
- **License:** SIL Open Font License 1.1.
- **Reserved Font Names:** `PT Sans`, `PT Serif`, `ParaType` (the OFL header
  lists `PT Sans` and `ParaType`; the upstream font name ID 13 additionally
  lists `PT Serif`; all three are respected).
- **Modifications:** WOFF2 glyph subset (printable ASCII, basic Cyrillic and
  selected UI punctuation); TrueType hinting removed; layout features kept;
  23 newly authored vector glyphs added for the preview UI symbols
  `↑ → ↔ ⇄ ▣ ▲ ◀ ◆ ○ ◎ ● ★ ☠ ☰ ♛ ⚒ ✓ ✕ ✗ ✶ 🎲 🔒 🔔` (simple monochrome
  shapes; the overlay CSS does not map the three emoji codepoints onto this
  font). To comply with OFL condition 3 (Reserved Font Names), the primary
  name records were changed to family/typographic family `Nabat Sans`, full /
  compatible full `Nabat Sans Regular`, PostScript / WWS PostScript
  `NabatSans-Regular`, and unique ID `NabatSans-Regular;OFL-1.1;2026`. The
  original copyright (ID 0), trademark (ID 7), license (ID 13), license URL
  (ID 14), designer/manufacturer/description/vendor records remain upstream
  text. None of `PT Sans`, `PT Serif` or `ParaType` appears in the primary
  name fields.

The two WOFF2 files are derivatives created with fontTools 4.60.2 from the
pinned local upstream TTFs. The added symbol glyphs are simple authored
geometry; no system font, other font, or downloaded outline was used for them.
The upstream TTFs themselves are not modified or redistributed here.
