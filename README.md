# 3D-Printed Lenticular Sheet (Bambu Lab A1 Mini)

Print files and Bambu Studio presets to 3D-print a glasses-free 3D lenticular lens sheet in **2 layers of clear PETG** (`~1.23 mm` lens pitch).

<p align="center">
  <img src="./lenticular_Calibration_Test.gif" alt="3D-Printed Lenticular Display Test" width="400" />
</p>

## Files

* `Lenticulaire_171x171x0.80mm_V10_A1Mini_95pct.stl` — `171 × 171 × 0.80 mm` sheet (95% of the A1 Mini bed)
* `0.56mm_Lenticulaire_08mm_V10_GlossyDomes_A1M_Process.json` — Process preset
* `Bambu_PETG_Translucent_08mm_V10_GlossyDomes_A1M_Filament.json` — Filament preset

## Requirements

* **Printer:** Bambu Lab A1 Mini with a **`0.8 mm` nozzle**
* **Filament:** **Dried** Bambu PETG Translucent (moisture causes micro-bubbles and haze—dry it well first)
* **Build plate:** Smooth PEI plate (`70 °C`) with a thin, fully dried coat of glue stick

## How It Works (The 2-Layer Trick)

* **Layer 1 (`0.24 mm` — Clear Base):** Solid `alignedrectilinear` layer (`0.96 mm` width, `240 °C`, `25 mm/s`, `0%` fan) for an optically flat bottom.
* **Layer 2 (`0.56 mm` — Glossy Domes):** `zig-zag` sparse infill at `75%` density (`1.04 mm` width, `245 °C`, `20 mm/s`, `20–25%` fan, `0.99` flow). Low cooling lets surface tension round and glaze each line into a cylindrical micro-lens (`~1.23 mm` pitch).

## Quick Start (Bambu Studio)

1. Select **`Bambu Lab A1 mini 0.8 nozzle`** as your active printer.
2. Import both JSON files via **`File → Import → Import Configs...`**
3. **Manually select both presets** in the **Process** and **Filament** dropdowns (importing adds them to your list without activating them).
4. Load the `.stl`. You can scale **X / Y** to fit smaller displays, but **keep Z strictly locked at `0.80 mm`**.
5. Uncheck **Flow Dynamics Calibration** before printing so the front calibration line doesn't clip the `171 mm` edge.
6. Let the plate cool below **`30 °C`** before peeling gently from the corners, then rinse the flat bottom with warm soapy water.

## Screen Calibration Starting Point

With a `~1.23 mm` physical lens pitch, calibrate your multi-view interlacer at **1:1 native physical pixels** (disable OS scaling):

* **~254 PPI display** (e.g., MacBook Pro): start around **`12.3 px`** per lens
* **~428 PPI OLED phone** (e.g., Pixel 8): start around **`20.6 px`** per lens (keep RGB subpixel interlacing OFF on PenTile OLEDs)
