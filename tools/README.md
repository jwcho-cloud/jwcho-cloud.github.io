# IR Materials Explorer

Interactive companion to:

> J.-W. Cho, T. Kumar, H. Mei, R. Hamid, and M. A. Kats, "Material selection for mid-infrared thin-film coatings and windows," arXiv:2605.29079 (2026). In revision, *Laser & Photonics Reviews*.

Live page: <https://jwcho-cloud.github.io/tools/>

## Files

| File | Contents |
|---|---|
| `index.html` | The tool (authors' final version) wrapped in the website's sidebar, plus the site's analytics tag and Inter web font |
| `README.md` | This document |

The tool is a single self-contained HTML file: data, styles and code are all inline, with no external libraries.

### What the website adds around the tool

`index.html` = the authors' final `IR_Materials_Explorer.html` + a site shell. Between the markers `IR Materials Explorer (author's final version, unchanged)` and `end of IR Materials Explorer`, the tool's markup, its `<style>` block and its `<script>` are byte-for-byte the authors' file, except for one line: the tagline below the title (item 4). The site adds only:

1. In `<head>`: the Google Analytics 4 tag (`G-VYWPE2W68X`), the Inter font link, the page title suffix " · Jin-Woo Cho", and a second `<style>` block whose rules are all scoped to `site-*` classes.
2. Around the tool: the homepage sidebar (desktop) or the mobile header and menu (≤ 820 px), with navigation back to the homepage.
3. Two layout overrides from the site stylesheet, which do not change the tool's code:
   - ≤ 1500 px wide: the two charts are stacked, because the sidebar takes 220 px.
   - ≤ 820 px wide: the wall-chart download line may wrap. In the tool it is `nowrap`, which made it 31 px wider than a 390 px phone screen.
4. A tagline under the tool title, "Infrared-transparent materials for optical designers", added at the author's request (marked `site edit` in the HTML). The page title now carries the same tagline.

To update the tool, replace everything between the two markers (plus the tool's `<style>` and `<script>` blocks) with the new file's contents, and keep the site additions.

## Tool summary (final version, Nov 2026)

- **33 materials** in 9 groups:
  - Fluoride insulators: c-MgF₂, poly-MgF₂, poly-CaF₂, poly-BaF₂, poly-YF₃
  - Oxide insulators: a-SiO₂, a-Al₂O₃, c-Al₂O₃ (sapphire), poly-Y₂O₃, a-HfO₂, a-TiO₂, c-TiO₂ (rutile)
  - Nitride insulator: a-SiN
  - Chalcogenide semiconductors: poly-ZnS, a-As₂S₃, poly-ZnSe, a-Ge₂₈Sb₁₂Se₆₀, c-CdTe, a-As₂Se₃, a-Sb₂Se₃, poly-PbTe
  - III-V semiconductors: c-GaP, c-GaAs
  - IV semiconductors: c-Si, a-Si:H, a-Ge, c-Ge
  - Complex oxide/nitride insulators: poly-MgAl₂O₄ (spinel), poly-ALON
  - Halide insulators: c-NaCl, c-KBr, c-KRS-5
  - Diamond: c-Diamond
- **Transparency threshold:** 0.1 ≤ α < α<sub>th</sub> cm⁻¹, default 10, with presets 1 / 10 / 100 / 1000. The page states the paper's criteria: α < 10 cm⁻¹ for thin films (Fig. 1) and α < 1 cm⁻¹ for windows (Fig. 2). The lower bound of 0.1 cm⁻¹ is explained in the panel (κ below ~10⁻⁵ is hard to measure; T. Kumar et al., *ACS Photonics* 2025).
- **Wavelength:** a min/max range (lin/log axis) and band presets: Full 0.2–25, Solar 0.3–2.5, NIR 0.7–1.0, SWIR 1.0–3.0, MWIR 3.0–5.0, LWIR 8–14 μm. Several bands can be combined. The `?band=` URL parameter preselects bands, e.g. `?band=mwir,lwir`.
- **Optional shading** of the NIR / SWIR / MWIR / LWIR bands.
- **Left chart, "Refractive index n in the transparency window":**
  - solid line: ordinary or isotropic n
  - dashed line: extraordinary n of birefringent crystals
  - dotted line: poly-ZnS bulk (multispectral grade)
- **Right chart, "Absorption coefficient α / Extinction coefficient κ across the full spectrum":**
  - log axis from 0.1 cm⁻¹
  - bold where α is below the threshold
  - smaller values, including κ = 0, run along the bottom
  - the dashed threshold line can be dragged
- **Hover:** shows λ, n, κ and α, and whether each value is *tabulated*, *modeled* or *recalculated*:
  - tabulated: taken from a published table or measurement
  - modeled: calculated by a dispersion formula, interpolation or extrapolation
  - recalculated: k recalculated from a transmittance measurement
- **Per-material download:** an Excel (.xlsx) file with the n, k data, sources and notes on which ranges are tabulated, modeled or recalculated.
- **Wall chart:** a one-page, 600-dpi PDF or PNG with the transparent range and refractive index of every selected material, for the current threshold and wavelength range. Printing the page also prints this chart.
- **Footer notice:** "This tool is provided as a supplementary resource to our publication. Any modified version must be clearly identified as such and must not be represented as the original version released by the authors."

## Change log

### 2026-12-01: tagline

- Added the tagline "Infrared-transparent materials for optical designers" under the title and to the page title, so the page states the tool's purpose. The homepage News item now uses the same tool name.

### 2026-12-01: authors' final version

- Replaced the tool with the authors' final `IR_Materials_Explorer.html`, wrapped in the site sidebar as described above. Removed `ir-materials-data.js`: the final file carries its own data.
- Compared with the 2026-09-25 site version:
  - 33 materials instead of 25. Added: c-MgF₂, poly-YF₃, c-Al₂O₃, c-TiO₂, a-As₂S₃, a-Ge₂₈Sb₁₂Se₆₀, a-As₂Se₃, a-Sb₂Se₃, poly-PbTe. Removed: a-AlN. a-Si is now a-Si:H.
  - New:
    - lower bound of 0.1 cm⁻¹ on α
    - band presets and band shading
    - extraordinary-index and ZnS-bulk line styles
    - tabulated / modeled / recalculated labels on hover
    - draggable threshold line
    - .xlsx download (instead of CSV)
    - 600-dpi wall chart
  - The cited paper's title and authors are updated: "thin-film" added to the title, R. Hamid added as an author.

### 2026-09-25: first site version

- Moved the original single-file tool into the website at `/tools/`, with the data in a separate file.
- Added the α / κ chart with a threshold line and linked hover, the homepage sidebar, and 1-2-5 linear axis ticks.
