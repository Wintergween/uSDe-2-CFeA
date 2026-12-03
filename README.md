# microSD Express to CFexpress Type A Adapter

An open-source hardware adapter that allows the use of **microSD Express** cards in **CFexpress Type A** devices.

> [!CAUTION]
> **Disclaimer:** Use this adapter entirely at your own risk. This is a DIY, open-source hardware project and is not affiliated with or endorsed by Sony, SanDisk, Biwin, or the CompactFlash Association. Inserting custom-built hardware into your camera carries inherent risks—including potential damage to your camera's card slot, your memory card, or loss of data. The author accepts no responsibility for any damage, malfunction, or data loss resulting from the fabrication, assembly, or use of this design.

## 📂 Repository Structure

| Directory | Description | Software / Format |
| ----- | ----- | ----- |
| `PCB/SDE-CFA Adpater` | PCB schematics and layout files | Altium Designer 24 |
| `Gerber/` | Manufacturing Gerber files and Bill of Materials (BOM) | Gerber / BOM |
| `Mechanical/` | Enclosure CAD source files | SolidWorks 2026 |
| `Mechanical/Printables/` | Ready-to-print enclosure files | `.step`, `.3mf` (OrcaSlicer 2.5.0) |

## 📷 Compatibility & Testing

Tested on a **Sony A7 V** using the following cards:

* **SanDisk microSD Express Card for Nintendo Switch 2** (256GB) [SDSQXFN-256G-GR6ZN]
* **Biwin Amber ME300** (256GB)

### Feature Limitations

Because microSD Express cards do not carry V60/V90 or VPG (Video Performance Guarantee) ratings, certain high-bitrate video modes (such as **4K S&Q**) are restricted by the camera. However, **RAW + JPEG continuous bursts** perform similarly to V90 SD cards.

## 📊 Benchmarks

### PC Benchmark (Biwin Amber ME300 256GB)

* **Test Setup:** CrystalDiskMark via USB 3 card reader (`SEQ1M Q1T1`)
* **Read Speed:** `453 MB/s`
* **Write Speed:** `171 MB/s`

### In-Camera Performance (Sony A7 V)

* **Test Setup:** `Hi+` burst mode, 33MP Lossless Compressed RAW + Extra Fine JPEG
* **Result:** A 5-second burst takes **11.5 seconds** to clear the buffer, aligning closely with the PC write speed benchmarks.

## ⚠️ Known Quirks & Usage Notes

* **Quirk 1: Card not recognised on cold boot**
  * *Issue:* The card may not be recognised if it is inserted into the camera whilst powered off, and the camera is then turned on.
  * *Solution:* Power on the camera first, then insert the adapter. Once recognised, the card will continue to work normally across subsequent power and sleep cycles.

* **Quirk 2: Immediate reinsertion failure**
  * *Issue:* Removing the adapter and immediately reinserting it may cause it not to be detected.
  * *Solution:* Wait a few seconds after removal before reinserting the adapter.

> [!NOTE]
> Removing the microSD card on its own whilst leaving the adapter inside the camera is **not recommended**, even though the electrical design accounts for it. Always remove the entire adapter and card as a single unit.

## 🛠️ Manufacturing & Printing

### PCB Ordering (JLCPCB Specifications)

The Gerber and BOM files are located in the `Gerber/` directory. When ordering from **JLCPCB**, use the following settings:

| Parameter | Setting |
| ----- | ----- |
| **PCB Thickness** | `0.6 mm` |
| **Specify Stackup** | Yes (`JLC04061H-3313`) |
| **Impedance Control** | No requirement |
| **Material Type** | FR-4 TG155 |
| **Via Covering** | Plugged |
| **Surface Finish** | ENIG |
| **Gold Thickness** | 1U" |
| **Outer Copper Weight** | 1 oz |
| **Inner Copper Weight** | 0.5 oz |
| **Gold Fingers** | Yes |
| **Beveling** | No |

### 3D Printing (Enclosure)

The printable files are located in `Mechanical/Printables/` in both `.step` and `.3mf` formats.

* **Slicer:** OrcaSlicer 2.5.0 (the `.3mf` files include custom presets)
* **Target Printer:** Bambu Lab A1 mini
* **Filament:** iPCON PC-CF (Polycarbonate Carbon Fibre)
* **Nozzle Size:** 0.4 mm Hardened Steel
* **Build Plate:** Textured PEI with Glue Stick (PVA/PVP) applied

## 🔧 Assembly

Assembly is straightforward and requires no special tools:

1. Print the enclosure using the provided files and settings.
2. Carefully remove the print supports, taking care not to snap the thin walls of the enclosure.
3. Slide the assembled PCB into the enclosure.

> [!TIP]
> The fit may feel slightly loose outside the camera, but it has worked reliably once seated inside the camera slot.

## 📄 Licence

This project is licensed under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0)**. See the `LICENSE` file in this repository for full details.
