# CMB CL650 WXR 1.2.0

An unofficial plugin for weather radar, experimental ground mapping and simulated lightning for the **Hot Start Challenger 650** in **X-Plane 12**. Windows and Linux x86-64. For desktop simulation only.

[Download the plugin for Windows and Linux](downloads/CMB_CL650_WXR_v1.2.0.zip?raw=true) · [Technical guide (PDF)](docs/CMB_CL650_WXR_v1.2.0_Technical_Guide.pdf) · [Changelog](CHANGELOG.md) · [SkunkCrafts configuration](downloads/skunkcrafts_updater.cfg?raw=true)

![Cockpit radar at 100 NM over south Florida](images/cover-radar-south-florida.png)

*At 100 NM over south Florida: green, yellow and red mark precipitation returns. Magenta inside the nearest red echo marks simulated wet turbulence.*

## New in 1.2.0

- **Ground mapping (experimental)** combines surface and precipitation echoes out to 100 NM where scenery is available. The MAP tab separates the two layers.
- **WX+TURB and TURB** join adjacent wet turbulence samples within 40 NM. The yellow PAC arc now requires a visible weather echo on the same bearing.
- **AUTO** uses the projected flight path and local precipitation tops for cruise filtering. OverFlight keeps nearby threats visible. Aircraft SAT no longer changes echo colours.

See the [full changes since 1.1.1](CHANGELOG.md) for the display, lightning and diagnostic updates.

## Installation

1. Download the installable ZIP linked above, then close X-Plane.
2. Save any customised `targets.txt` first. Move any previous CMB WXR folder out of `Resources/plugins/`.
3. Extract `CMB_CL650_WXR` into `Resources/plugins/`. The folder should directly contain `64/`, `assets/` and `targets.txt`.
4. Start X-Plane and check Plugin Admin for **CMB CL650 WXR v1.2.0**.

The Linux build requires glibc 2.38 or newer and includes its C++ runtime.

The plugin window is under **Plugins → CMB CL650 WXR v1.2.0 → Weather radar**.

### Updates with SkunkCrafts Updater 4.0

- **New installation.** Extract the official ZIP into `X-Plane 12/Resources/plugins/`. The configuration is included in `CMB_CL650_WXR/`.
- **Updating from 1.1.1.** Keep the installed configuration. Close X-Plane, open [SkunkCrafts Updater 4.0](https://updater.skunkcrafts.com/), select your simulator and choose **Check for new addons**. Select **CMB CL650 WXR**, then **Check updates** and **Update / repair**.
- **Missing configuration.** For a 1.2.0 installation, place the [configuration file](downloads/skunkcrafts_updater.cfg?raw=true) beside `targets.txt`. For an older installation without a configuration, use the full ZIP or run a repair.

## Quick start in the cockpit

<img src="images/fig1-pfd-radar-menu.png" alt="PFD radar menu" width="260" align="right">

1. **Choose the overlay.** Power the avionics and show a navigation map. Press **TR/WX** on the DCP (for the PFD) or on the CCP (for the MFD). Pick **WX** for radar or **WX+LX** to add lightning. **TR** is the aircraft's terrain overlay.
2. **Choose the product.** Press **RDR MENU** on the DCP, then use **MENU ADV**, **DATA** and **PUSH SELECT**. Start with **AUTOMATIC**, **WX** and **NORM** gain.
3. **Set range** with the RANGE knob for that display.
4. **Check both sides.** In MANUAL, **PUSH AUTO TILT** on either DCP restores AUTO on both sides.

The PFD radar menu closes after 20 seconds without input.

<br clear="right">

### Clear-weather display test

With a WX overlay visible, select **CONTROL → TEST**. Six filled range bands appear, from the inside out: green, yellow, red, magenta, alternating red/magenta, and yellow. Returning to AUTOMATIC or MANUAL starts a fresh weather acquisition.

## Reading the display

| Mode | What to look for |
| --- | --- |
| WX | Green from 20, yellow from 30 and red from 40 equivalent dBZ. |
| WX+TURB | Wet turbulence in magenta inside 40 NM, over the weather image. |
| TURB | Wet turbulence alone. Clear-air turbulence is outside this model. |
| MAP | Terrain and precipitation up to 100 NM. Both GCS and PAC are inhibited. |
| WX+LX | The selected radar product with a separately modelled lightning overlay. |

## If the display is clear

Check the power, map page, selected side, product and range. Use **Overview** to compare **Coverage and age**, **X-Plane precipitation**, **Radar returns before Dark Cockpit** and **Radar returns**. Each view answers a different question. Allow the independent preview to complete both passes.

For support, include the aircraft and simulator versions, flight phase, screen, range, product, gain and timestamp. Save the relevant segment of `Output/CMB_CL650_WXR.log` or `Output/CMB_CL650_WXR.previous.log`. Review log contents before sharing. For loading problems also check X-Plane's `Log.txt`.

## Radar controls and diagnostics

Open **RDR MENU** on the captain’s or first officer’s DCP. **MENU ADV** moves between radar fields and **DATA** changes the selected value. You can adjust the radar while PRESET NAV keeps its selected field, source, course and frequency. Press **ESC** or **RDR MENU** again to return the knobs to the aircraft. The menu also closes after 20 seconds of inactivity.

The cockpit and standalone popup on each side control the same radar menu. In the popup, left-click **RDR MENU** and use the knobs directly. If you opened the menu from the cockpit, the plugin can recognise the popup when its DCP number is visible. The Plugins menu also offers **Locate 2D DCP 1 knob** and **Locate 2D DCP 2 knob**. Select the matching side, then click the centre of **RDR MENU** followed by the centre of **PUSH SELECT**.

**Replay.** In Reflectivity or Attenuation, select **Log replay**. Select **Current flight log**, or enter the path to a saved WXR log and choose **Open log**. Flight recordings stay on your computer.

## Scope and limitations

MAP depends on available X-Plane scenery. The plugin simulates lightning separately from the visible flashes in X-Plane. It does not model predictive windshear or the full aircraft fault system.

## References

1. Rockwell Collins, *RTA-4218 MultiScan Weather Radar Operator's Guide*, 2nd ed., 2018
2. Rockwell Collins, *Challenger 605/650 Pro Line 21 Advanced Avionics System Operator's Guide*, 2015
3. B.F. Goodrich, *Stormscope Series II WX-1000 Pilot's Guide*
4. Laminar Research, X-Plane weather radar data (RADR) and weather SDK
5. ITU-R Recommendation P.838-3, rain attenuation model, 2005
6. Carey et al. (2019), *Atmosphere* 10, 796 – doi:10.3390/atmos10120796
7. Schultz, Petersen & Carey (2009), *J. Appl. Meteor. Climatol.* 48 – doi:10.1175/2009JAMC2237.1
