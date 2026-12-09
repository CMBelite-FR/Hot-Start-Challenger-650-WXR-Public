# CMB CL650 WXR v1.1.1

An unofficial weather radar and lightning plugin for the **Hot Start Challenger 650 in X-Plane 12**. See precipitation sweep onto either pilot’s PFD or MFD, open the same display in a floating window, and compare the returns with the weather that produced them.

**Windows and Linux x86-64.** The Linux build requires glibc 2.38 or newer and includes its C++ runtime.

**Zink compatibility.** The plugin has been confirmed to work with Zink enabled in X-Plane 12.4.5.

[Download the plugin](https://raw.githubusercontent.com/CMBelite-FR/Hot-Start-Challenger-650-WXR-Public/V1.1.1/downloads/CMB_CL650_WXR_v1.1.1.zip) · [Technical guide (PDF)](CMB_CL650_WXR_v1.1.1_Technical_Guide.pdf) · [Changelog](CHANGELOG.md)

## New in v1.1.1

Open **RDR MENU** on the captain’s or first officer’s DCP. **MENU ADV** moves between radar fields and **DATA** changes the selected value. You can adjust the radar while PRESET NAV keeps its selected field, source, course and frequency. Press **ESC** or **RDR MENU** again to return the knobs to the aircraft. The menu also closes after 20 seconds of inactivity.

The cockpit and standalone popup on each side control the same radar menu. In the popup, left-click **RDR MENU** and use the knobs directly. If you opened the menu from the cockpit, the plugin can recognise the popup when its DCP number is visible. The Plugins menu also offers **Locate 2D DCP 1 knob** and **Locate 2D DCP 2 knob**. Select the matching side, then click the centre of **RDR MENU** followed by the centre of **PUSH SELECT**.

**DCP test coverage.** In-simulator testing of the DCP fix covered only DCP 1 and DCP 2 in the 3D cockpit and their standalone 2D popups inside X-Plane.

**Replay.** In Reflectivity or Attenuation, select **Log replay**. Select **Current flight log**, or enter the path to a saved WXR log and choose **Open log**. Flight recordings stay on your computer.

**Official updates.** SkunkCrafts Updater 4.0 can check, update or repair this plugin. The add-on’s **Changelog** tab shows the release notes.

Optional hardware commands are available under `CMB/CL650/WXR/1/` (captain) and `CMB/CL650/WXR/2/` (first officer). Each side exposes `menu_adv_down`, `menu_adv_up`, `menu_data_down` and `menu_data_up`. Assign one command to each direction of an encoder.

## Highlights from v1.1.0

Changes since v1.0.0 RC4 include:

- **Cockpit and native popups.** Click a cockpit PFD or MFD to open its native in-simulator window. Echoes, lightning and status text stay aligned when you drag or resize it. Each popup uses its own display data and pixel size. Panning the camera no longer leaves a duplicate overlay. Active WX/LX lettering follows the local cyan on each 3D MFD.
- **RDR MENU and airframe state.** The compact PFD menu also opens in TR and STANDBY. The 3D knobs advance one step per detent. Each airframe restores its control, product, tilt and gain. A new airframe starts in STANDBY, which hides cockpit and popup lightning.
- **Weather processing.** GCS suppresses simulated terrain clutter and preserves precipitation and wet-turbulence samples. In AUTO with WX or WX+TURB and NORM gain, aircraft SAT adds up to 10 dB to received weather. The model interpolates from 0 dB at 0 °C to +10 dB at −40 °C. Overview shows the applied gain.
- **Reflectivity and attenuation.** Inspect the source weather from above and in an altitude section along the same bearing. Set fractional contour levels and compare the estimated column with wet and dry SDK samples. Inspect an acquired gate to see beam weighting, distance loss, rain, PAC, temperature gain and the colour that reached the display.
- **Numbered sweep history and replay.** Freeze one of the last eight live passes recorded for the selected display. Step between passes and compare upper and lower beam edges as the cockpit continues scanning. Open Log replay in the plugin to inspect your recorded flights.

### Inspect an echo in flight

Open **Attenuation**, select the cockpit display and enable **Match display range**. Select **Freeze sweep**, click an acquired gate and expand **How this gate acquired its colour**. Read the source, the received strength before temperature gain, the applied gain, the acquired dBZ and the final pixel. The colour key for **Net path loss** is in dB. The cockpit precipitation bands are in dBZ.

On MFD 2, the simulator flight at +53.7° and 79.4 NM gave a 39.3 dBZ source and 35.7 dBZ before temperature gain. Sweep 168 recorded −40.0 °C SAT. An additional 10.0 dB produced 45.7 dBZ and a red display pixel. The threshold is strictly above 40 dBZ. Unilluminated cells and weaker returns can still appear clear, green or yellow.

With **Follow live sweep** enabled, the display advances as passes complete. A held pass preserves its acquisition settings and gates. Use **Sweep #**, **Previous** and **Next** to explore recent passes. In AUTO, the profile can show edges from successive upper and lower passes. In MANUAL, it shows the selected beam. Recorded gates from older logs show the fields available at capture time.

### Check the 94.3 NM cell

The regression reconstructs the reported +10° cell at FL390 with a raw X-Plane ratio of 0.609, column limits of 2,461–38,550 ft MSL and no other weather along the ray. Both runs use MFD 2, AUTO, WX+TURB and NORM. On the upper pass the source is 39.3 dBZ, the effective beam weight is 49.8%, the net distance loss is 1.94 dB and the cell contributes 0.07 dB of rain loss within its own range bin.

| Aircraft SAT | Temperature gain | Gate before gain | Acquired gate | MFD 2 pixel |
| --- | --- | --- | --- | --- |
| +5 °C | 0 dB | 34.22 dBZ | 34.22 dBZ | Yellow |
| −54 °C | +10 dB | 34.22 dBZ | 44.22 dBZ | Red |

The same tests include a weaker illuminated column and a shallow cell at +50° and 98.4 NM between the two beams. The weak return stays below red. The shallow cell produces no return.

### Reproduce a long-range return

Open **Attenuation → Log replay** to inspect a local flight recording. In a reference flight used during development, the MFD 2 gate at **82.2 NM**, the source column was **47.7 dBZ**. Its logged effective beam weight was **0.24**, the modelled net range loss was **1.34 dB**, and the recorded net weather contribution was **−0.05 dB**. The acquired gate was **40.1 dBZ** and the recorded pixel was **red**. Expand **How this gate acquired its colour** and set **Compare at** to **100 NM** to see an estimate of approximately **39.2 dBZ**, in the yellow band, with the original beam, weather path and gain held fixed. The original acquisition and the comparison are labelled separately.

The clear-path regression uses a single strong column spanning 10,000 to 40,000 ft, normal gain, manual control and PAC off. It produces a red display pixel at both 80.4 NM (44.0 dBZ acquired) and 100.4 NM (42.7 dBZ acquired). This fixture is independent of the recorded flight.

A column extending from 10,000 to 40,000 ft can fill the local beam even when the beam samples only part of its total height. Beam weight depends on how much of the beam is illuminated and where it intersects the column. The radar applies that weight in linear power before converting to dBZ. The red threshold is **above 40 dBZ**. At a given range the return still depends on the weather and beam intersection. The independent SDK precipitation calibration reaches about 36 dBZ at a ratio of 1.0. Higher column values on the plan or in the projected column layer come from RADR.

For the simulated range curve, spreading beyond 65 NM is `20 log10(r / 65)` dB and the partial correction above 70 NM is `10 log10(r / 70)` dB. Each term is zero below its respective boundary. Their difference gives net range loss. The weather path is accounted for separately, with any available PAC credit applied to intervening rain. These are relative model terms referenced to 65 NM. A shadowed gate may have an estimated dBZ while its acquired return is masked.


### Reading a red source and a yellow return

In a regression using a 43.9 dBZ column at +1° and 56.8 NM, the simulated aircraft is at 39,981 ft MSL and the column spans 2,461–28,707 ft MSL. The upper AUTO beam receives 22.8% of the reference power. At 0 °C SAT, with normal gain and the small rain loss compensated, the acquired gate is 37.5 dBZ and its MFD pixel is yellow. The source and acquired strengths describe different stages of the same echo. This example reconstructs the geometry from the report.

## Updates with SkunkCrafts Updater 4.0

- **New installation.** Extract the official ZIP into `X-Plane 12/Resources/plugins/`. The configuration is included in `CMB_CL650_WXR/`.
- **Already on v1.1.0.** Save [skunkcrafts_updater.cfg](https://raw.githubusercontent.com/CMBelite-FR/Hot-Start-Challenger-650-WXR-Public/V1.1.1/downloads/skunkcrafts_updater.cfg) directly in your existing `Resources/plugins/CMB_CL650_WXR/` folder, next to `targets.txt`. This small file identifies your installed version as 1.1.0 for the first check.
- **Update.** Open [SkunkCrafts Updater 4.0](https://updater.skunkcrafts.com/), select your X-Plane installation, and click **Check for new addons**. Select **CMB CL650 WXR**, check for updates, then choose **Update / repair**. Open **Changelog** in the add-on details to read what changed. The official feed follows the public `main` branch.

## Install and show weather

1. Close X-Plane. If you have an earlier CMB CL650 WXR build, move its whole folder out of `Resources/plugins`. Keep one copy of this plugin installed.
2. Extract **CMB_CL650_WXR** into `X-Plane 12/Resources/plugins/`. Check that `64/win.xpl` or `64/lin.xpl`, `assets/`, and `targets.txt` sit directly inside `CMB_CL650_WXR/`. No scripts, SDK, or manual Data Output selection are needed.
3. Load the Hot Start Challenger 650, power its avionics, and display a navigation map. On the desired display, select **WX** or **WX+LX** with **TR/WX**. Use **RDR MENU** on the Display Control Panel (DCP) to select **AUTOMATIC**, **WX**, and normal gain (**NORM**). Choose a suitable map range.
4. Allow the antenna to cross the sector. A pass takes four seconds, and a round trip takes eight. For a check in clear weather, select **TEST** in the radar menu and watch the six filled bands build. Return to **AUTOMATIC** for live weather.
5. Open **Plugins → CMB CL650 WXR v1.1.0 → Weather radar**. In **Overview**, select the PFD or MFD you are watching, enable **Match display range**, and compare **X-Plane precipitation** with **Radar returns**.

The cockpit controls the radar. The floating window can be closed during flight. From MANUAL, pressing **PUSH AUTO TILT** on either DCP restores automatic control for both pilots. Each display retains its own map range and overlay selection.

If a map's range label is briefly obscured, its overlay holds the last confirmed range. A new reading from that display updates the scale. The configured default of 25 NM is used at startup until a range is available. When you select WX again on an MFD, the plugin looks for the navigation map immediately.

## What appears on the displays

| Selection or symbol | What it shows |
| --- | --- |
| WX | Acquired precipitation, graded green, yellow, and red. |
| WX+TURB | Precipitation, with qualifying wet turbulence in magenta within 40 NM. |
| TURB | Qualifying wet turbulence alone. Detection requires precipitation at the sampled altitude and a return in the beam. |
| WX+LX | The radar product selected in the radar menu, with white lightning bolts while the radar is active. Each display can select this overlay independently. |
| Short cyan mark | Current antenna azimuth during a live sweep, within ±60° of the aircraft’s nose. |
| Yellow arc at the compass rim | Bearings where path attenuation compensation (PAC) has reached its limit. The arc holds while the antenna scans elsewhere. |
| TEST | An electronic test pattern. The fifth band alternates red and magenta on successive passes. |
| GCS / MAP | Automatic mode supports ground clutter suppression. MAP is labelled **MAP N/A** in this build. |

The **TR** selection on the aircraft’s **TR/WX** control refers to terrain. The **TURB** selection is in the radar product menu. The radar ranges are 5, 10, 25, 50, 100, 200, and 300 NM.

## Read the two weather pictures

**X-Plane precipitation** shows geolocated RADR columns. Their ratio is unitless. The plugin maps it to a modelled reflectivity scale. The table gives the raw column thresholds. A ratio of exactly 0.630 maps to 40 dBZ and remains yellow.

| Raw column | Below threshold (grey) | Green | Yellow | Red |
| --- | --- | --- | --- | --- |
| X-Plane ratio *r* | 0 < *r* < 0.050 | 0.050 ≤ *r* < 0.345 | 0.345 ≤ *r* ≤ 0.630 | *r* > 0.630 |
| Modelled dBZ | <20 | 20 to <30 | 30 to 40 | >40 |

**Radar returns** shows what the selected cockpit display acquired. Beam coverage, gain, intervening rain, and spatial sampling affect the result. A green raw column may produce a cockpit echo below the 20 dBZ threshold. Fog reduces visibility. Rain on the windshield establishes local precipitation but gives no measurement of echo strength several miles ahead. Near the aircraft, the plugin also checks X-Plane weather at individual positions and altitudes, including below reported cloud bases. These point measurements use a separate provisional calibration.

## Use the plugin window

- **Overview:** pick a display, match its range or choose an independent scale, and select **Radar returns**, **X-Plane precipitation**, or **X-Plane turbulence**. The turbulence layer shows sampled positions. Hover a point to read its altitude, precipitation, turbulence ratio, and age.
- **Overview profile:** use **Lock bearing** to compare the same slice of weather as the antenna moves. Release it to follow the sweep. **1:1** gives the same physical scale in both axes. With a fitted vertical scale, the exaggeration factor appears above the plot. The solid lines mark the active beam and its edges. The dashed line marks the flight path.
- **Reflectivity** combines source columns and altitude-specific measurements at the selected bearing. **Attenuation** shows the recorded losses, gains and display pixel for an acquired sweep. In either tab, select **Log replay** to open the current flight log or a saved WXR log in X-Plane.
- **LX:** the heading-up compass covers 360° at 25, 50, 100, or 200 NM. Toggle **X-Plane clouds** and **Stormscope activity**, then select a cloud or bolt. Events last 60 seconds of simulator flight time. Overlapping bolts share one symbol at the current display scale. The flash and symbol counters therefore can differ.
- **Settings:** adjust the window scale, language, and **Enable plugin log**. Logging is on by default.

## Simulation assumptions

The vertical beam is 7.5° wide. AUTO alternates two elevations and lowers the beams with increasing height above terrain. MANUAL is referenced to the modelled flight path. The tilt schedule, ratio-to-dBZ conversion, beam weighting, attenuation budget, and turbulence threshold are simulation choices. Regional weather samples have finite coverage and age.

The real Challenger’s optional **L-3 Stormscope Series II** uses a WX-1000 antenna to receive radio signals from lightning in all directions. Its WX-1000E processor estimates range and bearing. The Challenger Avionics System Manual (chapter 1, §§ 1.6.9.2–3, p. 1-29) gives a 200 NM mapping range and describes detection as generally limited to about 100 NM. The plugin simulates activity within 200 NM, including behind the aircraft, independently of radar tilt and sweep. [Stormscope WX-1000 Pilot’s Guide, chapter 1](https://www.seaerospace.com/documents/bfg/wx1000pg.pdf#page=10)

## How LX estimates lightning

A circle on the LX map marks a sampled cloud with an X-Plane type **greater than 2.8**. A white bolt marks a flash generated by the plugin. Select a circle to see its storm’s **estimated flashes/min** and the **simulated flashes in the last 60 seconds**. LX generates its own events from the weather data, so their times and positions can differ from X-Plane’s visible flashes.

### Why −5 °C to −40 °C?

Inside a thunderstorm updraft, small ice crystals collide with graupel (ice pellets coated with frozen droplets) in the presence of supercooled water. These collisions help separate electric charge. The main charging region often lies between −15 °C and −25 °C. Carey and colleagues used the wider **−5 °C to −40 °C** layer to measure how much of a storm contained strong radar echoes. The plugin uses those same bounds because the published coefficient was fitted to that definition. [NOAA on thunderstorm electrification](https://www.weather.gov/safety/lightning-science-electrification) · [Carey et al. (2019), methods](https://www.mdpi.com/2073-4433/10/12/796)

### Why 0.0402 × V35?

In the study, **V35** is the volume, in km³, inside that temperature layer where measured radar reflectivity exceeds 35 dBZ. A strong echo there can indicate graupel or hail. The authors compared 515 radar scans of 33 Alabama thunderstorms on 17 days with observed total lightning flash rates. A weighted fit through zero gave **0.0402 flashes per minute per km³**. This estimates a storm-wide average, with considerable scatter at low rates. [Carey et al. (2019), Table 2, p. 15](https://repository.library.noaa.gov/view/noaa/51206/noaa_51206_DS1.pdf#page=15)

X-Plane’s RADR feed supplies a single precipitation ratio for each column. The plugin counts samples at or above **0.4875**, equivalent to **35 modelled dBZ**. It uses a local temperature sample and an assumed cooling rate of **6.5 °C per kilometre** to locate the mixed-phase layer. For each qualifying grid square, roughly 1.5 NM across, it multiplies the area by the depth inside that layer and by cloud coverage. It sums these volumes for each tracked storm. Sparse samples can miss a core, and a single column ratio can overstate how deep a strong echo extends. [Laminar Research RADR fields](https://developer.x-plane.com/article/weather-radar-data/) · [X-Plane SDK weather fields](https://developer.x-plane.com/sdk/XPLMWeatherInfo_t/)

The plugin sets the target to **0.0402 × estimated V35** in flashes per minute, capped at **120 per storm**. It smooths changes in a positive rate over about eight seconds and draws random intervals between flashes. Each grid square’s chance of hosting the next flash is proportional to its qualifying volume. The bolt appears near a contributing sample inside that square.

**Example from a beta flight.** One storm’s `LX_CELL` log entry gave `V35_proxy_km3=10.8`. That gives **0.0402 × 10.8 ≈ 0.434 flashes/min**, or one flash about every **2 min 18 s** on average if the rate holds. The same entry recorded **zero flashes in the preceding 60 seconds**. A cloud circle with no recent bolt is expected at that rate. If the sampled storm has no qualifying volume, its target rate is zero.

**Can lightning occur without rain at the aircraft?** Yes. Rain can evaporate before it reaches the ground. In two observed supercells, some flashes began in the anvil **30–100 km from the storm core**. The plugin places flashes near sampled cores, so it can miss distant anvil activity even when the parent storm is represented. [NOAA definition of a dry thunderstorm](https://forecast.weather.gov/glossary.php?word=DRY+THUNDERSTORM) · [Kuhlman et al. (2009)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2008GL036650)

For diagrams, cockpit examples, and the Collins and Stormscope manual references, see the [illustrated v1.1.1 technical guide](CMB_CL650_WXR_v1.1.1_Technical_Guide.pdf). For observations of how flash rates change as storms develop, see [Schultz, Petersen & Carey (2009)](https://training.weather.gov/wdtd/courses/woc/severe/data-fusion/lightning/total-ltg/story_content/external_files/Shultz%20et%20al.%202009.pdf).

## If the cockpit stays clear

| Observation | Check |
| --- | --- |
| The TEST pattern appears, but live WX is blank | Select AUTOMATIC or MANUAL, WX, and NORM gain. Match the diagnostic range and compare X-Plane precipitation with Radar returns after a full sweep. |
| No new RADR data in Overview | Check packet age, then the plugin log. The plugin requests RADR over loopback on UDP port 49000. X-Plane must listen on that port. |
| A profile changes rapidly while the plan is stable | Select Lock bearing to hold one slice. With the lock released, the profile follows the antenna into a different slice on each update. |
| The MFD overlay disappears after a page change | Return to a navigation map with WX selected. Record the time and the MFD side. The log shows whether the plugin recognised the map, had an echo frame ready and submitted it for drawing. |

## Report a simulator issue

Include the operating system, X-Plane and Hot Start versions, aircraft position and altitude, weather preset or live-weather time, display/side, range, control mode, product, tilt, and gain. Describe what you expected and what you saw. A screenshot with **Match display range** on and a timestamp helps match the observation to the log.

- **Plugin log:** `X-Plane 12/Output/CMB_CL650_WXR.log`. At approximately 2 MiB the previous segment rotates to `Output/CMB_CL650_WXR.previous.log`. Attach the segment covering the event. If the plugin will not load, also include X-Plane’s root `Log.txt`.
- **Preferences:** `X-Plane 12/Output/preferences/CMB_CL650_WXR.prf`. An upgrade can reuse this file. Per-airframe radar selections are stored alongside it in `CMB_CL650_WXR_msn_*.prf` or `CMB_CL650_WXR_reg_*.prf`.
- **Performance:** report the same scene with the window open and closed, with the selected ranges and overlays. The log records callback times and worker-thread CPU. The guide gives the reference test conditions and units.

To uninstall, close X-Plane and remove `Resources/plugins/CMB_CL650_WXR/`. The diagnostic files and preferences remain in `Output/` unless you remove them separately.
