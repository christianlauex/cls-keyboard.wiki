How to source and build the CLS keyboard.

___

## Table of Contents

* **[BOM](#bom)**
* **[Official Kits)](#official-kits)**
* **[Sourcing the PCB](#sourcing-the-pcb)**
* **[Sourcing the Plate](#sourcing-the-plate)**
* **[Sourcing Loose Parts)](#sourcing-loose-parts)**
* **[Sourcing Dampening Material](#sourcing-dampening-material)**
* **[Sourcing Switches](#sourcing-switches)**
* **[Sourcing Keycaps](#sourcing-keycaps)**
* **[Assembling the Keyboard](#assembling-the-keyboard)**

___

## BOM

For a complete build, you will need these items:

| Item            | Qty |
| --------------- | --- |
| PCB             | 1   |
| Plate           | 1   |
| Case            | 1   |
| M2 4mm Screws   | 5   |
| 8mm Rubber Feet | 4   |
| Plate Foam      | 0-1 |
| Case Foam       | 0-1 |
| Switches        | 45  |
| Stabiliser      | 1   |
| Keycap Set      | 1   |

___

## Official Kits

|  | PCB | Barebones | No Switches | Complete | Prebuilt |
| --- | --- | --- | --- | --- | --- |
| Screws and Feet | ✅ | ✅ | ✅ | ✅ | ✅ |
| PCB | ✅ | ✅ | ✅ | ✅ | ✅ |
| Plate | Files only | ✅ | ✅ | ✅ | ✅ |
| Case | Files only | ✅ | ✅ | ✅ | ✅ |
| Foam | Files only | ✅ | ✅ | ✅ | ✅ |
| Keycaps |  |  | ✅ | ✅ | ✅ |
| Stabilisers |  |  |  | ✅ | ✅ |
| Switches |  |  |  | ✅ | ✅ |
| Fully Assembled |  |  |  |  | ✅ |
<!-- | **Price** | $39 | < $199 | < $199 | < $199 | < $199 | -->

___

## Sourcing the PCB

| Item                    | Qty |
| ----------------------- | --- |
| PCB                     | 1   |

### A. Humanworks

> [!TIP]
> I plan to do an in-stock sale of PCBs if there is enough demand. If you're interested, please join the **[Initial Interest Check](https://docs.google.com/forms/d/e/1FAIpQLScfUuUE9FMXJtd4Nlhdzi1KQsgv8SQF635Pv1UQFJ2GWwssOQ/viewform?usp=dialog)** and **[Discord Server](https://discord.gg/7n4hk5pMTZ)**
>
> They'll be cheaper than sourcing one yourself and it'll be a direct way to support me!

### B. JLCPCB

The included production files are already optimised for JLCPCB's PCB and PCBA services.

&emsp;**1. Download files from [official repository](https://github.com/christianlauex/cls-keyboard)**

&emsp;**2. Upload files to the JLCPCB website**

The files work with JLCPCB's default configurations so you can just follow the website's instructions. Although you may want to change the PCB color to "black".

### C. Other PCB houses (e.g., PCBWay)

If you prefer another PCB house (e.g., PCBWay), you may need to export the production files in their format.

&emsp;**1. Download files from [official repository](https://github.com/christianlauex/cls-keyboard)**

&emsp;**2. Open files in KiCAD**

&emsp;**3. Export production files according to their instructions.**

### D. DIY Component Sourcing and Soldering

If you do not want to spend the money on PCBA, the PCB is also handsolder-friendly!

Refer to [`BOM.csv`](/src/pcb/bom.csv) for suggested Aliexpress links for sourcing components.

___

## Sourcing the Plate

| Item                    | Qty |
| ----------------------- | --- |
| Plate                   | 1   |

### A. DIY 3D Printing

> [!NOTE]
> Yout will need a 3D printer with a printable area of at least 235x235

&emsp;**1. Open [`plate3dp.step`](/src/plate/plate_3dp.step) in your chosen slicer (e.g., OrcaSlicer)**

`plate3dp.step` has material added to fill the space between the Plate and PCB for extra rigidity.

&emsp;**2. Fit the model**

![](assets/guide_plate_256.png)

If you are using a printer with a smaller printable area, you can fit the model by rotating it 45 degrees.

![](assets/guide_plate_235.png)

Ensure the flat side of the model is facing the build plate

![](assets/guide_plate_flip.png)

&emsp;**3. Configure slicer and 3D printer**

You may use your own configuration. This is my tried and tested configuration for reference.

| Name          | Value      |
| ------------- | ---------- |
| Printer Used  | Ender 3    |
| Nozzle Size   | 0.4mm      |
| Filament Used | PLA        |
| Layer Height  | 0.2mm      |
| Infil         | 15% Gyroid |
| Walls         | 3          |
| Line Width    | 0.4mm      |
| Supports      | Enabled    |

> [!TIP]
> If you rotated the model 45 degrees, also consider changing the `Sparse Infill Direction` and `Solid Infill Direction` to 0 degrees for best print finish.
>
> ![](assets/guide_infill_direction.png)

### B. JLCPCB

Alternatively, you may also order the plate as a PCB from JLCPCB. Upload the [plate gerbers](/src/plate) to the JLCPCB website.

Ensure the PCB thickness is 1.6mm.

### C. Laser Cutting

You may also use [`plate.dxf`](/src/plate/plate.dxf) to laser cut plates out of your own material.

Ensure the plate thickness is 1.6mm.

___

## Sourcing the Case

| Item                    | Qty |
| ----------------------- | --- |
| Case                    | 1   |

### A. DIY 3D Printing

> [!NOTE]
> You will need a 3D printer with a printable area of at least 235x235

&emsp;**1. Open [`case.step`](/src/case/standard/case.step) in your chosen slicer (e.g., OrcaSlicer)**

&emsp;**2. Fit the model**

![](assets/guide_case_256.png)

If you are using a printer with a smaller printable area, you can fit the model by rotating it 45 degrees.

![](assets/guide_case_235.png)

<!-- ### B. CNC Machining

> [!WARNING]
> Untested!

-->

&emsp;**3. Configure slicer and 3D printer**

Refer to the [configuration used for the plate](#a-diy-3d-printing)

___

## Sourcing Loose Parts

| Item                    | Qty |
| ----------------------- | --- |
| M2 4mm Screws           | 5   |
| 8mm Rubber Feet         | 4   |

Refer to 

___

## Sourcing Dampening Material

| Item                    | Qty |
| ----------------------- | --- |
| Plate Foam              | 0-1 |
| Case Foam               | 0-1 |

Dampening material is completely optional and does not affect the performance of the keyboard. Typing may sound subjectively nicer though.

Common keyboard dampening materials:

* Poron Foam
* EVA Foam
* PE Foam
* Paper Napkins

___

## Sourcing Switches

| Item                    | Qty |
| ----------------------- | --- |
| Switches                | 45  |

> [!TIP]
> You may only need 43 if using a smaller alternative layout.

Most mechanical keyboard switches will work with the CLS.

___

## Sourcing Stabilisers

| Item       | Qty |
| ---------- | --- |
| Stabiliser | 1   |

Most, if not all, regular PCB-mount stabiliser (not plate-mount).

> [!WARNING]
> The Kitsune PCB that the CLS uses has a default thickness of 1.6mm. Ensure your chosen stabiliser isn't made for 1.2mm thick PCBs.

___

## Sourcing Keycaps

| Item                    | Qty |
| ----------------------- | --- |
| Keycap Set              | 1   |

You'll need keys that fit at least the default or alternative layouts of the CLS.

Keycap sets with 40% extension kits often fit an alternative CLS layout.

![](assets/cls_multilayout.png)

> [!TIP]
> Refer to [compatible keycap sets](Compatible%20Keycaps.md) for a few options.

___

## Assembling the Keyboard

Refer to the [Assembly Guide](Assembly-Guide)