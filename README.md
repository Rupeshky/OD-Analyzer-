# PlateScope

A self-contained tool for visualizing plate reader OD (optical density) growth curves. Open `PlateScope.html` in any browser — nothing to install, nothing to upload anywhere. Your data never leaves your computer.

## Quick start

1. Open `PlateScope.html` in Chrome, Edge, Firefox, or Safari.
2. Drag your OD export onto the page, or click **Choose file**.
3. The plate grid, growth threshold, and plate format are filled in automatically. Adjust anything that needs it.

## Supported file formats

PlateScope reads `.xlsx`, `.xls`, and `.csv` exports and auto-detects the layout, so you don't need to reformat anything first. It currently handles:

- **Long format, wells in column A** — one row per well, one column per time point, well IDs starting in the first column.
- **Long format, wells offset** — the same row-per-well layout, but with an instrument metadata block above it (software version, protocol path, plate type, etc.), so the well-ID column isn't column A. PlateScope finds the real header wherever it is.
- **Transposed ("wide") format** — one row per time point, one column per well. Common when exporting from Gen5 with the transpose option on.

In all three cases, if there's a second "Results" summary table elsewhere in the sheet (Max V, R-Squared, lag time, etc.), PlateScope recognizes it as a different block and ignores it, so it won't get mixed in with your raw OD readings.

If a file doesn't parse, the most likely cause is that no cell containing the word "Time" has a real run of time values next to it (at least 3 in a row or column) — that's the anchor PlateScope looks for. Exporting straight from the instrument software without extra edits should always work.

## Reading the grid

- Each cell is one well, drawn in its true plate position with row letters and column numbers along the edges.
- **Teal lines** are wells classed as actively growing. **Grey, dimmed lines** are flat or below the growth threshold. **Hatched, empty cells** are wells with no data at all (never read by the instrument).
- Click any well with a curve to open it full-size, with hover tooltips, computed stats, and prev/next arrows to page through the plate.

## Growth threshold

Wells are classed "flat" if the difference between their lowest and highest OD reading (ΔOD) is below the threshold slider. PlateScope suggests a starting threshold based on the natural gap in your own data between flat and growing wells — drag the slider to tighten or loosen it, and the grid updates live. Toggle **Show flat / empty wells** to hide them from the grid entirely instead of just dimming them.

## Plate format

Auto-detected from the well IDs found in your file, but you can override it with the **Plate format** dropdown — 6, 12, 24, 48, 96, 384, or 1536-well, or a custom row/column count. This only changes how the grid is *shaped*; it doesn't touch your data. If you force a smaller format than your data actually has, a note under the controls tells you how many wells got hidden.

## Renaming wells

Open a well and click the pencil icon next to its ID to give it a label (e.g. "Control" or "10 mM AMR") instead of just a plate coordinate. Renamed wells get a small amber dot in the grid, show their name on hover, and appear by name in comparisons and search. Names live only in the browser tab for that session — they aren't written back into your spreadsheet, and they clear when you load a new file, since they're tied to a specific plate layout rather than the instrument data itself.

## Comparing wells

Click the star icon on any well cell (or **Add to comparison** inside the enlarged view) to add it to the comparison tray at the bottom of the page. Once you've picked a few, click **Compare** to see them overlaid on one chart with a legend.

## Updating data

Edit your spreadsheet, save it, and drag it onto the page again (or use **Replace file**). Browsers can't watch a local file for changes automatically, so this manual refresh is the fastest way to pull in updates — it re-parses and redraws instantly.

## Notes on the analysis

- **Growth onset / plateau markers** (the dashed red and green lines in the enlarged view) are computed per well as the first time OD crosses 10% and 90% of that well's own range. They're a starting reference, not a fitted lag-phase or growth-rate model.
- All computation happens locally in your browser via JavaScript — nothing is uploaded, logged, or sent anywhere.
