# CMB CL650 WXR v1.1.1

An unofficial weather radar and lightning plugin for the **Hot Start Challenger 650 in X-Plane 12**, for Windows and Linux x86-64. Zink operation is confirmed with X-Plane 12.4.5.

[Download the Windows and Linux plugin](https://raw.githubusercontent.com/CMBelite-FR/Hot-Start-Challenger-650-WXR-Public/V1.1.1/downloads/CMB_CL650_WXR_v1.1.1.zip) · [Technical guide (PDF)](docs/CMB_CL650_WXR_v1.1.1_Technical_Guide.pdf) · [Changelog](CHANGELOG.md)

![Cockpit radar at 100 NM over south Florida](images/cover-radar-south-florida.png)

*At 100 NM over south Florida: green, yellow and red mark precipitation returns. Magenta inside the nearest red echo marks simulated wet turbulence.*

## New in v1.1.1

Open **RDR MENU** on the captain’s or first officer’s DCP. **MENU ADV** moves between radar fields and **DATA** changes the selected value. You can adjust the radar while PRESET NAV keeps its selected field, source, course and frequency. Press **ESC** or **RDR MENU** again to return the knobs to the aircraft. The menu also closes after 20 seconds of inactivity.

The cockpit and standalone popup on each side control the same radar menu. In the popup, left-click **RDR MENU** and use the knobs directly. If you opened the menu from the cockpit, the plugin can recognise the popup when its DCP number is visible. The Plugins menu also offers **Locate 2D DCP 1 knob** and **Locate 2D DCP 2 knob**. Select the matching side, then click the centre of **RDR MENU** followed by the centre of **PUSH SELECT**.

**DCP test coverage.** In-simulator testing of the DCP fix covered only DCP 1 and DCP 2 in the 3D cockpit and their standalone 2D popups inside X-Plane.

**Replay.** In Reflectivity or Attenuation, select **Log replay**. Select **Current flight log**, or enter the path to a saved WXR log and choose **Open log**. Flight recordings stay on your computer.

**Official updates.** SkunkCrafts Updater 4.0 can check, update or repair this plugin. The add-on’s **Changelog** tab shows the release notes.

## Highlights from v1.1.0

Changes since v1.0.0 RC4 include:

- **Cockpit and native popups.** Click a cockpit PFD or MFD to open its native in-simulator window. Echoes, lightning and status text stay aligned when you drag or resize it. Each popup uses its own display data and pixel size. Panning the camera no longer leaves a duplicate overlay. Active WX/LX lettering follows the local cyan on each 3D MFD.
- **RDR MENU and airframe state.** The compact PFD menu also opens in TR and STANDBY. The 3D knobs advance one step per detent. Each airframe restores its control, product, tilt and gain. A new airframe starts in STANDBY, which hides cockpit and popup lightning.
- **Weather processing.** GCS suppresses simulated terrain clutter and preserves precipitation and wet-turbulence samples. In AUTO with WX or WX+TURB and NORM gain, aircraft SAT adds up to 10 dB to received weather. The model interpolates from 0 dB at 0 °C to +10 dB at −40 °C. Overview shows the applied gain.
- **Reflectivity and attenuation.** Inspect the source weather from above and in an altitude section along the same bearing. Set fractional contour levels and compare the estimated column with wet and dry SDK samples. Inspect an acquired gate to see beam weighting, distance loss, rain, PAC, temperature gain and the colour that reached the display.
- **Numbered sweep history and replay.** Freeze one of the last eight live passes recorded for the selected display. Step between passes and compare upper and lower beam edges as the cockpit continues scanning. Open Log replay in the plugin to inspect your recorded flights.

## Contents

- [Features](#features)
- [Installation](#installation)
- [Quick start in the cockpit](#quick-start-in-the-cockpit)
- [Antenna sweep and tilt](#antenna-sweep-and-tilt)
- [How returns are modelled](#how-returns-are-modelled)
- [Diagnostic window](#diagnostic-window)
- [Wet turbulence and PAC](#wet-turbulence-and-pac)
- [Lightning](#lightning)
- [Testing and bug reports](#testing-and-bug-reports)
- [Release notes](#release-notes)
- [Scope and limitations](#scope-and-limitations)
- [References](#references)

---

## Features

- Radar overlay on both PFD lower maps and both MFDs, each with its own overlay and range
- Products: **WX**, **WX+TURB**, **TURB**, plus a **TEST** pattern
- **AUTO** (two-beam) and **MANUAL** tilt control, with left/right coupling
- Rain attenuation with path compensation and a **PAC alert arc**
- **WX+LX** lightning overlay modelled on the optional Stormscope, 360° out to 200 NM
- Plugin window with plan view, vertical profile and lightning map for diagnostics
- Cockpit selections keep working with the plugin window closed

## Installation

1. Download the installable ZIP linked above, then close X-Plane.
2. Move any previous CMB WXR folder out of `Resources/plugins/`.
3. Extract `CMB_CL650_WXR` into `Resources/plugins/`. The folder should directly contain `64/`, `assets/` and `targets.txt`.
4. Start X-Plane and check Plugin Admin for **CMB CL650 WXR v1.1.1**.

The Linux build requires glibc 2.38 or newer and includes its C++ runtime.

The plugin window is under **Plugins → CMB CL650 WXR v1.1.1 → Weather radar**.

### Updates with SkunkCrafts Updater 4.0

- **New installation.** Extract the official ZIP into `X-Plane 12/Resources/plugins/`. The configuration is included in `CMB_CL650_WXR/`.
- **Already on v1.1.0.** Save [skunkcrafts_updater.cfg](https://raw.githubusercontent.com/CMBelite-FR/Hot-Start-Challenger-650-WXR-Public/V1.1.1/downloads/skunkcrafts_updater.cfg) directly in your existing `Resources/plugins/CMB_CL650_WXR/` folder, next to `targets.txt`. This small file identifies your installed version as 1.1.0 for the first check.
- **Update.** Open [SkunkCrafts Updater 4.0](https://updater.skunkcrafts.com/), select your X-Plane installation, and click **Check for new addons**. Select **CMB CL650 WXR**, check for updates, then choose **Update / repair**. Open **Changelog** in the add-on details to read what changed. The official feed follows the public `main` branch.

## Quick start in the cockpit

<img src="images/fig1-pfd-radar-menu.png" alt="PFD radar menu" width="260" align="right">

1. **Choose the overlay.** Power the avionics and show a navigation map. Press **TR/WX** on the DCP (for the PFD) or on the CCP (for the MFD). Pick **WX** for radar or **WX+LX** to add lightning. **TR** is the aircraft's terrain overlay.
2. **Choose the product.** Press **RDR MENU** on the DCP, then use **MENU ADV**, **DATA** and **PUSH SELECT**. Start with **AUTOMATIC**, **WX** and **NORM** gain.
3. **Set range** with the RANGE knob for that display.
4. **Check both sides.** In MANUAL, **PUSH AUTO TILT** on either DCP restores AUTO on both sides.

The PFD radar menu closes after 20 seconds without input.

*Figure 1: the PFD radar menu showing AUTOMATIC, WX, GCS, −5.5° tilt and NORM gain.*

<br clear="right">

### Clear-weather display test

With a WX overlay visible, select **CONTROL → TEST**. Six filled range bands appear, from the inside out: green, yellow, red, magenta, alternating red/magenta, and yellow. Returning to AUTOMATIC or MANUAL starts a fresh weather acquisition.

## Antenna sweep and tilt

![Plan view of the 120° sector and profile view of the 7.5° beam](images/antenna-sweep-and-tilt.png)

- The antenna sweeps a **120° sector** (±60°). One pass takes 4 seconds, a round trip 8 seconds.
- The modelled beam is **7.5°** wide in total.
- A cyan mark on the display tracks antenna azimuth.

**AUTO** alternates a lower and an upper beam. The tilt shown in the cockpit is the mean of the two beam centres, rounded to 0.5°.

| Height AGL      | Lower beam | Upper beam | Cockpit tilt |
|-----------------|-----------:|-----------:|-------------:|
| At ground level |      +3.0° |      +8.0° |        +5.5° |
| 10,000 ft       |      −1.5° |      +3.5° |        +1.0° |
| 35,000 ft       |     −12.0° |      +0.6° |        −5.5° |

The lower beam drops 1° per 670 m (about 2,200 ft) of height, down to −12°. The upper beam sits 5° above it, with a floor of +0.6°. This schedule is the plugin's own approximation.

**MANUAL:** the TILT rotary commands ±15° in 0.5° steps, relative to the modelled flight path. Adjusting tilt while in AUTO switches to MANUAL.

## How returns are modelled

The plugin uses two X-Plane precipitation sources:

- **RADR columns** – position, cloud base and top, and a unitless intensity. The plugin estimates how much of the beam intersects each column.
- **Point weather** – queries at specific positions and altitudes near the scan, from 0.65 NM out to the smaller of 38 NM or the display range. This fills gaps between columns and below reported cloud bases.

Calibration for RADR columns at normal gain:

| Colour | RADR ratio *r*      | Modelled reflectivity |
|--------|---------------------|-----------------------|
| Grey   | 0 < r < 0.050       | Below 20 dBZ          |
| Green  | 0.050 ≤ r < 0.345   | 20 to below 30 dBZ    |
| Yellow | 0.345 ≤ r ≤ 0.630   | 30 to 40 dBZ          |
| Red    | r > 0.630           | Above 40 dBZ          |

For each sweep the plugin estimates beam filling and range response, applies gain and path loss, and rebuilds the return from nearby observations. Only the part of the sector the beam has reached is updated.

> **Rain on the windshield but nothing on the radar?** That can be correct. The beam may pass over shallow rain, samples may be sparse, or the return may be below 20 dBZ. Fog and low visibility do not produce echoes.

## Diagnostic window

### Inspect an echo in flight

Open **Attenuation**, select the cockpit display and enable **Match display range**. Select **Freeze sweep**, click an acquired gate and expand **How this gate acquired its colour**. Read the source, the received strength before temperature gain, the applied gain, the acquired dBZ and the final pixel. The colour key for **Net path loss** is in dB. The cockpit precipitation bands are in dBZ.

On MFD 2, the simulator flight at +53.7° and 79.4 NM gave a 39.3 dBZ source and 35.7 dBZ before temperature gain. Sweep 168 recorded −40.0 °C SAT. An additional 10.0 dB produced 45.7 dBZ and a red display pixel. The threshold is strictly above 40 dBZ. Unilluminated cells and weaker returns can still appear clear, green or yellow.

With **Follow live sweep** enabled, the display advances as passes complete. A held pass preserves its acquisition settings and gates. Use **Sweep #**, **Previous** and **Next** to explore recent passes. In AUTO, the profile can show edges from successive upper and lower passes. In MANUAL, it shows the selected beam. Recorded gates from older logs show the fields available at capture time.

Select the cockpit display, enable **Match display range**, and switch between **X-Plane precipitation** (the inputs) and **Radar returns** (the acquired image).

![Diagnostic window showing the precipitation plan view and vertical profile](images/fig2-precipitation-view.png)

*Figure 2: MFD 2 at 100 NM. The plan view holds 428 wet columns; the profile follows the antenna at −1.4°.*

Reading the example:

- The selected return at 35.1 NM has RADR 0.183. It goes from 24.5 to 17.6 modelled dBZ after processing, so it ends up below the 20 dBZ cockpit threshold.
- The header shows the AUTO tilt (−5.4°); this pass is using the lower beam at −11.4°.
- **Vertical ×1.9** exaggerates the cone. Use **1:1** for equal scales, or **Lock bearing** to follow one direction across sweeps.
- Altitudes are in feet MSL.

Changing the diagnostic layer or its range does not command the cockpit radar.

## Wet turbulence and PAC

![Diagnostic window showing the turbulence layer with hollow dry-sample probes](images/fig3-turbulence-view.png)

*Figure 3: the diagnostic layer set to X-Plane turbulence while the cockpit product is WX. Hollow probes are dry samples.*

**Wet turbulence (magenta)**

- **WX+TURB** paints magenta over rain echoes within 40 NM where a wet in-beam sample reaches a turbulence ratio of 0.35.
- Probes are spaced at 1 NM. Both sites in a linked pair must be in the sampled beam and within 2,000 ft vertically.
- **TURB** hides ordinary rain.

**PAC alert arc (yellow, at the compass rim)**

- Active in AUTO with WX or WX+TURB and NORM gain, within 80 NM.
- Marks a bearing where rain has used up the model's path compensation.
- Clears once the beams revisit that bearing and regain compensation.
- The model allows up to 12 dB of compensation and a 24 dB penetration budget. The status text "PAC · compensating" on its own does not mean an arc is shown.

## Lightning

Select **WX+LX** on a PFD or MFD to overlay white bolts on the radar product. The **LX** tab in the plugin window shows clouds and flashes around the aircraft.

![Lightning map tab with flash symbols and selected cloud sample](images/fig4-lightning-map.png)

*Figure 4: at 100 NM the map counts 15 simulated flashes and draws 3 symbols; 286 flashes are active within 200 NM.*

- Flashes are modelled through the full 360° out to 200 NM, so bolts can appear behind the aircraft or outside painted rain.
- Ranges: 25, 50, 100 and 200 NM.
- Each event keeps its position for 60 seconds. Overlapping bolts are grouped into one symbol, which is why "flashes" and "symbols shown" differ. Zoom in to separate them.

**Flash-rate model**

1. Find candidate cloud: a RADR column overlapping an SDK cloud layer with cloud type above 2.8 (up to 3.0).
2. Estimate the mixed-phase core volume at or above 35 modelled dBZ, between roughly −5 and −40 °C.
3. Generate events, weighted by core volume, and place them near supporting samples.

```
Flashes/min = 0.0402 × V35      (V35 in km³)
```

For example, 250 km³ gives about 10 flashes/min. The rate is smoothed over about 8 seconds and capped at 120 flashes/min per storm. The relation comes from Carey et al. (2019). The plugin does not read X-Plane's rendered flashes.

## Testing and bug reports

For a repeatable comparison, keep the same airport, time, weather preset, display, range, control mode and gain.

| Check            | What to do |
|------------------|------------|
| Sweep and zoom   | Change range after a full sweep and check echo positions. Leave and reopen the MFD map; the overlay should resume at the confirmed scale. |
| Rain below cloud | Same precipitation at two cloud-base heights. Compare RADR, SDK samples and the Radar returns layer on a fixed bearing. |
| Taxi turn / PAC  | Turn slowly with WX active. Look for spokes in newly swept sectors and follow any PAC arc. |
| Lightning overlap| In convective weather, compare 50 and 100 NM on the LX tab and note counts and symbols. |

**When reporting an issue, attach:**

- `Output/CMB_CL650_WXR.log` (and `Output/CMB_CL650_WXR.previous.log` if the event crosses a 2 MiB rotation)
- Software versions, a screenshot and the expected result
- X-Plane's `Log.txt` for load failures

Logging is on by default. Useful log tags: `DISPLAY`, `PERF`, `RADAR_STATUS`, `RADR_SAMPLE`, `SDK_SAMPLE`, `XP_TURB`, `TURB_SITE`, `MAGENTA`, `LX_CELL`.

**Performance (v0.9.0 reference, Linux host test):** four overlays averaged 0.43 ms/frame to submit. The scan worker used 1.51 ms per simulated second for one radar configuration and 7.37 ms for four.

## Release notes

The [v1.1.1 changelog](CHANGELOG.md) lists the changes since v1.1.0 and identifies the DCP controls tested in X-Plane.

## Scope and limitations

Not modelled: MAP ground mapping, predictive windshear, the full aircraft fault system, and a live RF strike feed.

Colour thresholds, sub-cloud point calibration, flash lifetime, grouping and the AUTO tilt schedule are specific to this software release. This plugin is for desktop simulation only.

## References

1. Rockwell Collins, *RTA-4218 MultiScan Weather Radar Operator's Guide*, 2nd ed., 2018
2. Rockwell Collins, *Challenger 605/650 Pro Line 21 Advanced Avionics System Operator's Guide*, 2015
3. B.F. Goodrich, *Stormscope Series II WX-1000 Pilot's Guide*
4. Laminar Research, X-Plane weather radar data (RADR) and weather SDK
5. ITU-R Recommendation P.838-3, rain attenuation model, 2005
6. Carey et al. (2019), *Atmosphere* 10, 796 – doi:10.3390/atmos10120796
7. Schultz, Petersen & Carey (2009), *J. Appl. Meteor. Climatol.* 48 – doi:10.1175/2009JAMC2237.1

Page-level citations are in the [Technical Guide](docs/CMB_CL650_WXR_v1.1.1_Technical_Guide.pdf).
