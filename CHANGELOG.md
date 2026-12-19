# CMB CL650 WXR changelog

## v1.2.0 · 19 December 2026

Changes since **v1.1.1**.

**Ground mapping (experimental)** — Select MAP on either side to combine terrain, water and precipitation on the PFD or MFD up to 100 NM where scenery is available. The MAP tab separates the surface and weather layers and shows the beam profile.

**Weather returns** — The model accounts for the illuminated volume, terrain shielding, range and two-way rain loss. Local observations refine weak returns. Strong, well-supported cores can remain red at long range. Aircraft SAT is informational.

**Automatic scanning** — The two elevations follow flight conditions. Quiet, Dark Cockpit uses the projected flight path and local wet tops. OverFlight retains nearby threats in cruise.

**Wet turbulence** — WX+TURB and TURB join adjacent 1 NM² observations. In a confirmed convective core, magenta can extend across connected yellow and red returns at the sampled height. Calm and dry readings constrain the area. The limit is 40 NM.

**PAC indication** — A yellow segment now needs recent attenuation data and a visible weather echo on the same bearing. The segment clears when the supporting echo disappears.

**Flight displays** — Improved DCP 2 identification, MFD popup alignment and MFD 2 selector colours. CHART suppresses radar on MFD 2. Floating overlays recheck the instrument after a move, resize or closure to reduce ghosting.

**Weather coverage and LX** — The weather cache prioritises nearby data at high simulation speeds. Lightning tracks can reconnect after a brief gap. LX detection decreases from 100 to 200 NM.

**Diagnostics** — Overview adds coverage, sample age, a separate sweep before Dark Cockpit filtering and a projected flight path. Inspect power, loss, PAC and the displayed colour in live or recorded data.

## v1.1.1 · 9 December 2026

Changes since **v1.1.0**.

- **RDR MENU and PRESET NAV.** Turning MENU ADV or DATA while the radar menu is open now edits that pilot’s radar menu. The selected PRESET NAV field, source (SRC), course (CRS) and frequency (FREQ) keep their values. Closing the menu with ESC, pressing RDR MENU again or letting the 20-second timer expire returns the knobs to the aircraft.
- **Captain and first officer.** Each DCP routes its own controls. In an open DCP popup, left-click RDR MENU and use the knobs immediately. When the menu was opened in 3D, the plugin can recognise the corresponding popup from the visible DCP number. An optional two-click locator is available for each side under Plugins.
- **Assignable encoders.** Each side now has four X-Plane commands for MENU ADV and DATA, one per direction. They follow the open radar menu and return to the native DCP when it closes.
- **SkunkCrafts Updater 4.0.** The official channel delivers Windows and Linux binaries, supporting files and the technical guide from the public main branch. Select CMB CL650 WXR and open Changelog to read the release notes. Users on v1.1.0 can add the small configuration file to their existing installation.
- **Replay.** The public release uses the compiled player inside X-Plane. In Reflectivity or Attenuation, choose Log replay to inspect the current flight or open a saved WXR log from your computer.

**DCP test coverage.** In-simulator testing of the DCP fix covered only DCP 1 and DCP 2 in the 3D cockpit and their standalone 2D popups inside X-Plane.

## v1.1.0 · 8 December 2026

Changes since **v1.0.0 RC4**, the previous public release.

### Cockpit displays and controls

- **Radar returns in PFD and MFD popups (experimental).** Click either pilot's PFD or MFD to open its native Hot Start popup inside X-Plane. Radar echoes follow the range rings as you move or resize the window. The popup also shows lightning and status text. Each popup uses its own display's return data and pixel dimensions, including when both PFDs and an MFD are open together.
- Moving the cockpit view no longer projects duplicate returns or lightning onto the panel. Popup mode, tilt and gain text scale with the window and keep a margin at its right edge. On each 3D MFD, active WX/LX lettering follows the local cyan status text and display brightness.
- Reduced the size of the PFD **RDR MENU** window so more of the navigation map stays visible. The menu opens in TR, WX and WX+LX, including with radar control in STANDBY. The menu background, labels and selection marks render together on the popup. Each detent of the 3D control knobs advances one step through CONTROL or MODE.
- The plugin restores control, product, gain and tilt for each side when an airframe reloads. A new airframe starts in STANDBY. STANDBY also hides lightning on the cockpit and popup maps when WX+LX is selected.

### Weather returns

- In AUTO, WX and WX+TURB with pilot gain at NORM apply a simulated cold-weather receiver gain. Aircraft static air temperature (SAT) gives 0 dB at and above 0 °C, +5 dB at −20 °C and +10 dB at and below −40 °C. Gain varies linearly between these points. Manual operation, a pilot-selected gain and missing SAT each give zero thermal contribution.
- Ground clutter suppression (GCS) acts on terrain. Low-altitude precipitation and wet-turbulence samples keep their weather signal. Beam coverage, distance, intervening rain, path attenuation compensation (PAC) and receiver gain determine how a precipitation return is displayed.
- The source weather and the acquired return can occupy different colour bands. During a simulator flight, the MFD 2 upper pass at +53.7° and 79.4 NM acquired a 39.3 dBZ source at 35.7 dBZ before temperature gain. At −40 °C the additional 10.0 dB gave 45.7 dBZ and a red display pixel.

### Weather radar window and replay

- **Reflectivity** combines a plan view and an altitude profile along a selected bearing. Both plots share a colour legend and configurable contours, including 2.5 dBZ intervals and custom decimal levels. Shaded columns span their reported base and top. Separate wet and dry SDK points show where X-Plane was sampled at a specific altitude.
- **Attenuation** plots the selected display's acquired sweep in plan and profile. Switch between net path loss, distance loss, rain before PAC and PAC credit. Select a gate to inspect source strength, beam weight, range correction, rain, PAC, pilot gain, temperature gain, acquired dBZ and final pixel colour.
- Freeze a numbered sweep and step through the eight most recently recorded passes for the selected display while the cockpit radar continues scanning. A held sweep keeps its settings and gate values. The profile draws the recorded upper and lower beam edges when successive AUTO passes are available. MANUAL has one envelope.
- **Overview** shows aircraft SAT and effective temperature gain. Native and offline browser replay can read the bundled reference flight or a recorded WXR log. New records include altitude samples, loss components, illuminated beam bounds, sweep identity and pre/post-temperature values. Older logs retain the fields recorded by their original version.
- The diagnostics reuse the weather query budget and scan worker. Plan textures and contours are cached. Live attenuation history is collected while inspecting the selected display.

## Changes in v1.0.0 RC4

- **PFD ROSE range.** When ROSE shows only its half-range ring, the overlay uses that reading to recover the full PFD scale. A ring marked 12.5 NM corresponds to a 25 NM display range. Set the MFD to a different range, zoom the PFD in and out, then switch between ROSE and PPOS to check that each display follows its own range.
- **MFD CHART.** Press CHART on either CCP to hide that MFD’s radar overlay, including returns, sweep, lightning and radar labels. The chart and aircraft symbol stay visible. Return to the navigation map with WX still selected to see the overlay again. Repeat on the other MFD to check each side independently.

## Changes in v1.0.0 RC3

- **Wet turbulence boundary.** After a wet turbulent sample (precipitation above zero and turbulence at least 0.35), the plugin checks neighbouring positions in **1 NM steps at the same altitude**. Wet turbulent neighbours can extend the search. Dry or calmer samples constrain the magenta area on the cockpit radar and in the plugin window.
- **Which samples can join.** Both observations must lie inside the sampled radar beam at their respective positions. Each neighbouring pair may differ in altitude by up to **2,000 ft (609.6 m), inclusive**. Contour probes are spaced **1 NM horizontally**. Coarse observations can still join across **up to 5 NM horizontally** when they meet the same beam and altitude criteria.
- **Progressive updates.** Boundary checks and discovery share at most one turbulence weather query per 0.40 seconds across both sides. The contour develops over successive samples and sweeps. One nautical mile is the probe spacing, and coverage depends on the available observations.
- **Cockpit check.** In AUTO, the MFD retains echoes from both swept passes while the X-Plane turbulence plan and reference profile show the selected side’s current pass. For a direct comparison, use MAN and WX+TURB with the same tilt and range, and wait for the antenna to revisit a precipitation echo within 40 NM. In `Output/CMB_CL650_WXR.log`, `TURB_SITE source=contour` identifies a 1 NM neighbour and `source=discovery` identifies a search sample. The session header identifies this RC3 revision with `neighbour_limit_ft=2000`.

## Changes in v1.0.0 RC2

- **MFD2 WX/LX colour.** The selected WX and LX labels on MFD2 use MFD1’s native cyan as their colour reference. Check the two legends with the display brightness matched.
- **RDR MENU timeout.** Each PFD closes its radar menu after 20 seconds of inactivity. Navigating or selecting a menu item on that side restarts its timer. Pressing RDR MENU again closes it immediately. Closing the menu leaves the current radar settings and sweep in effect.

## Changes introduced in v1.0.0 RC1 (since v0.9.0)

- **Wet turbulence zones.** In the plugin window, observations with precipitation above zero and turbulence of at least 0.35 appear in solid magenta. RC1 introduced a rule to join neighbouring observations up to **5 NM apart horizontally** and **450 m apart vertically**, including both limits. Three mutually close observations fill the triangle between them. Larger groups connect neighbour by neighbour, so a zone can span more than 5 NM end to end.
- **Cockpit returns.** In v0.9.0, WX+TURB could show magenta only over red echoes. RC1 can overlay wet turbulence on **green, yellow or red** precipitation echoes acquired by the sweep, within **40 NM**.
- **PAC diagnostics.** In `Output/CMB_CL650_WXR.log`, `RADAR_STATUS` reports PAC as off, enabled or alert for each display, together with the reason and the number of visible arc pixels. This distinguishes an enabled PAC with no arc from an active attenuation alert.
- **Turbulence diagnostics.** `XP_TURB` now records every valid section probe, up from one in four. The new `TURB_SITE` entries record cockpit probe position, altitude, precipitation, turbulence intensity, wet/dry/invalid classification and threshold result. `RADAR_STATUS` also reports the number of magenta pixels in the visible frame.
