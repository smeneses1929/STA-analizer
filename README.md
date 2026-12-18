# STA 449 F3 Analyzer

A **quick viewer** for **simultaneous thermal analysis (TG / DTG / DTA)** files exported from the **NETZSCH STA 449 F3** (Proteus ASCII export). It is meant for the moments when you have the exported `.txt` files but not Proteus, Origin or any other analysis software at hand, and no installer or admin rights to get one.

Open one HTML file in a browser, drop the files in, and you get:

- the three curves plotted together;
- a first pass at the thermal events, with a possible interpretation for each;
- side-by-side comparison of several samples;
- CSV export to keep working in Excel or Origin.

There is nothing to install and no server. **Your data never leaves your computer**: everything runs in the browser.

> **Scope.** This is a visualization and screening aid, not a validated analysis package. Event temperatures, mass changes and interpretations come from automatic, approximate algorithms and have not been benchmarked against reference materials or against NETZSCH Proteus. For quantitative results (reportable onsets, enthalpies, mass-loss steps), use the instrument software and proper calibration.

![Comparison view](docs/comparison.png)

> All screenshots use **synthetic example data** built into the tool (button *Synthetic examples*). They are not real measurements.

---

## Getting started

1. Open the tool online at **https://smeneses1929.github.io/STA-analizer/** (when GitHub Pages is enabled), or download `index.html` and open it in any modern browser (Chrome, Edge, Firefox, Safari). The downloaded file also works offline.
2. In NETZSCH Proteus, export the curves as ASCII text (*Extras → Export data*, semicolon separator). One file per curve (TG, DTG, DTA) is the usual setup; a single file holding several columns also works.
3. Drop the `.txt` files onto the page, or use **Load files**. Files belonging to the same run are grouped automatically from their header (`#FILE`, `#SAMPLE`, `#DATE/TIME`, `#SEGMENT`).
4. To explore the tool without your own data, click **Synthetic examples**.

Loaded samples stay in the browser (local storage) until you remove them.

## Input files

The tool reads the Proteus ASCII export format (`#FORMAT:NETZSCH5`) of the STA 449 F3:

| Header field | Used for |
|---|---|
| `#SAMPLE`, `#FILE`, `#DATE/TIME`, `#SEGMENT` | Grouping the TG, DTG and DTA files of one run |
| `#SAMPLE MASS /mg` | Sample information; converting mg to % if the TG is exported in mg |
| `#EXO` | Which direction is exothermic in the stored DTA signal (usually `-1` on the STA 449 F3) |
| `#DECIMAL`, `#SEPARATOR` | Decimal point or comma; `;`, `,` or tab separators |
| `#RANGE`, `#PURGE GAS`, `#TYPE OF CRUCIBLE`, `#OPERATOR`, … | Shown as run metadata |
| Column line `##Temp./°C;Time/min;…` | Curves: `Mass/%` (TG), `DTG/(%/min)`, DTA in µV/mg (`_unknown_`) or DSC in mW/mg |

Both UTF-8 and Windows-1252 files are accepted. If a DTG file is missing, the DTG is computed from the TG.

## Plotting

### Single sample

TG, DTG and DTA are stacked on a shared temperature axis.

- **Linked zoom**: drag across any plot to zoom into a temperature range on all three; double-click to reset.
- **Readout**: hover to read the value of every curve at that temperature.
- **TG** as mass % or as **Δm from a reference temperature**.
- **DTA** raw with its fitted baseline overlaid, or **baseline-corrected**.
- Detected events are drawn as shaded bands with their peak temperature.
- A side panel gives the key figures: onset of mass change, T at Δm = ±0.5 / 1 / 2 / 5 %, Δm at 800 and 1000 °C, DTG maximum, mass loss below 650 °C, event counts and the run metadata.

![Single-sample view](docs/single-sample.png)

### Comparison

The same three plots overlay any selection of samples, one color per sample. Click the sample chips to include or exclude them. An **offset** slider separates curves that overlap. Zoom, Δm and baseline correction work as in the single-sample view.

## Curve corrections

| Correction | What it does |
|---|---|
| Smoothing | Savitzky–Golay (quadratic) on every curve, adjustable window |
| DTA baseline | A robust local baseline (weighted linear fit in a moving window that iteratively ignores peaks) is subtracted, giving a flat corrected DTA. The window width is adjustable. |
| Δm reference | Mass changes are measured from the mass at a reference temperature (default 200 °C). This removes the apparent gain of the first minutes, caused by buoyancy and balance stabilization in runs without a blank correction. The tool detects that start-up gain and says so. |
| DTG start-up spike | The DTG axis is scaled from the reference temperature, so the start-up spike of the balance does not flatten the rest of the curve |
| Exo direction | Read from `#EXO`. It can be flipped per file, and plots can show exo up or down. |
| Analysis range | Events can be restricted to a temperature window |

![Raw DTA vs baseline-corrected DTA](docs/corrected-dta.png)

## Event detection

**TG / DTG events** are peaks of the DTG. For each one the tool reports:

- gain or loss, with start, extrapolated onset, peak and end temperatures;
- mass change Δm between the limits;
- maximum rate (%/min).

**DTA events** are peaks of the baseline-corrected DTA, selected by prominence relative to the signal's typical deviation from its baseline. For each one the tool reports:

- exo or endo, with start, extrapolated onset, peak and end temperatures;
- peak height and area;
- the mass change that happens in the same interval.

Each event gets a **possible interpretation** from simple rules that combine the peak type, the simultaneous mass change and the temperature. For example:

- exotherm with mass loss → burn-off of organics;
- endotherm without mass change → phase transformation or melting;
- exotherm during an accelerating mass gain → oxidation;
- low-temperature loss → moisture.

Endotherms are also matched against an **editable list of reference temperatures** (melting points, allotropic transformations, Curie points…).

Any event can be **unticked** to discard it. Discarded events are struck through and left out of comparisons and exports.

![Detected events table](docs/events-table.png)

> The interpretations are **suggestions**, not a diagnosis. Confirm them with XRD, SEM/EDS or other techniques.

## Comparing samples

In comparison mode, two tables sit under the plots:

- **Characteristic values**: mass, onset of mass change, T at Δm = +0.5 / +1 / +5 %, Δm at 1000 °C, final Δm, T of the DTG maximum and the list of DTA peaks, one row per sample.
- **Aligned DTA events**: peaks of the same type from different samples are grouped when their peak temperatures fall within a tolerance (default 15 °C). This makes it easy to see which events all samples share and which are unique.

![Comparison tables](docs/comparison-tables.png)

## Settings

Every detection parameter can be changed under **Detection settings**:

- smoothing window and DTA baseline width;
- DTA and DTG thresholds;
- reference temperature for Δm and the negligible-Δm limit;
- analysis range and exo direction;
- the reference-temperature list.

![Detection settings](docs/settings.png)

## Export

- **CSV** of events, of processed data (T, t, TG, Δm, DTG, DTA, baseline, corrected DTA) and of the comparison tables. An option writes decimal commas with `;` separators for Excel in Spanish, French or German locales.
- **PNG** of the three plots, single sample or comparison.
- **Copy** buttons place any table on the clipboard, ready to paste into Excel.

## Measurement tips

- Export with a 1–2 °C step. At 5 °C, narrow events get flattened, sometimes into a single point.
- Run a **blank** (empty crucible, same program) to correct buoyancy. Without it, the apparent gain of the first ~200 °C hides small mass changes.
- When comparing samples, use similar masses in the same crucible type. The depth of a powder bed changes how much air reaches it, and with it the oxidation.

## License and trademarks

Released under the [MIT License](LICENSE). Use it, modify it and share it freely.

This is an independent project. It is not affiliated with, endorsed by or supported by NETZSCH-Gerätebau GmbH. NETZSCH, STA 449 F3 and Proteus are trademarks of their respective owners and are named here only to describe the file format the tool reads.
