# Fonts shipped with the extension

Every file here is embedded in the packaged `.vsix` (`.vscodeignore` does not
exclude `fonts/`), so each one needs its licence beside it. Read this before
adding, replacing or removing a font.

| File | Source | Licence | Text |
| -- | -- | -- | -- |
| `martian-mono-variable.woff2` | Evil Martians, <https://github.com/evilmartians/mono> | SIL Open Font License 1.1 | [`OFL.txt`](OFL.txt) |
| `martian-grotesk-variable.woff2` | Evil Martians, <https://github.com/evilmartians/grotesk> | SIL Open Font License 1.1 | [`OFL.txt`](OFL.txt) |
| `clash-display-600.woff2` | Indian Type Foundry, published on Fontshare, <https://www.fontshare.com/fonts/clash-display> | ITF Free Font Licence | published at <https://www.fontshare.com/licenses/itf-ffl> |

`OFL.txt` carries one copyright line per Martian family it covers. Adding a
third OFL font means adding its copyright line there too, not a note here.

## Decision on Clash Display (2026-12-07, NIK-592)

**Kept, documented.** The file is embedded in the extension package rather
than handed out as a font archive, and the publisher ships the same face for
free commercial use. Two facts the decision rests on, so a later reader can
check them instead of trusting this line:

- the face is published by the Indian Type Foundry on Fontshare with the ITF
  Free Font Licence, the same licence the rest of that catalogue carries;
- the packaged surface is the `.vsix`, which the licence page's "embedding"
  case covers, not a standalone font redistributor.

Two gaps stay open and are the reason a later review may reverse this:
the licence page is a JavaScript app, so its terms are not transcribed here,
and the engine does not redistribute the same face (its film README calls it
a proprietary freeware). If either changes, prefer removing the file and
switching the display face to a Martian family this repo already licenses.
