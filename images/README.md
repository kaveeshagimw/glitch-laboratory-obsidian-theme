# Images

| File | Purpose |
| --- | --- |
| `screenshot.png` | **512x288.** The community directory listing image. Regenerate it with `scripts/screenshot.ps1`. |
| `gallery-reading.png` | Dark: title, properties, links, highlight, H2. Source of `screenshot.png` (cropped to the note column, not by `screenshot.ps1`). |
| `gallery-lists.png` | Dark: heading levels, rule, blockquote, lists. |
| `gallery-tables.png` | Dark: table, code block, callouts. |
| `gallery-graph.png` | Dark: graph view with the scanning beam. |
| `gallery-light-reading.png` | Light (photocopy): title, properties, links, highlight, H2. |
| `gallery-light-lists.png` | Light: heading levels, rule, blockquote, lists. |
| `gallery-light-tables.png` | Light: checklist, table, code block, callouts. |
| `gallery-light-graph.png` | Light: graph view with the scanning beam. |

Raw captures (`Screenshot *.png`) are git-ignored; only renamed copies are
committed.

## Taking them

1. Copy `docs/showcase.md` into a vault and open it in Obsidian with this theme.
2. Switch to Reading view with `Ctrl+E`.
3. Capture the window with `Win+Shift+S` and save the capture in this folder.
   The interference burst lasts under half a second, so screenshots show the
   steady hover split rather than the burst.
4. Rebuild the listing image:

   ```powershell
   .\scripts\screenshot.ps1 -Source images/gallery-reading.png -Top 50
   ```
