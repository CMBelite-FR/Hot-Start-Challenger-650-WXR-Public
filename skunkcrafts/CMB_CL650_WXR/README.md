# CMB CL650 WXR 1.2.0

An unofficial plugin for weather radar, experimental ground mapping and simulated lightning for the **Hot Start Challenger 650** in **X-Plane 12**. Windows and Linux x86-64. For desktop simulation only.

[Technical guide](CMB_CL650_WXR_v1.2.0_Technical_Guide.pdf) · [Changes since 1.1.1](CHANGELOG.md)

## Install

Close X-Plane. Move the old CMB_CL650_WXR directory outside Resources/plugins. Save any customised targets.txt. Extract the CMB_CL650_WXR folder directly into X-Plane 12/Resources/plugins/. Keep only one copy. Restore your display coordinates if needed.

    Windows   CMB_CL650_WXR/64/win.xpl
    Linux     CMB_CL650_WXR/64/lin.xpl   (glibc 2.38 or newer)

Load the Hot Start Challenger 650, power the avionics and select a navigation map. Select WX with TR/WX. On the same side open RDR MENU and choose AUTOMATIC, WX and NORM. Allow eight seconds for both passes. In clear weather use TEST, then return to AUTOMATIC.

Open Plugins > CMB CL650 WXR v1.2.0 > Weather radar. In Overview select the correct display and Match display range. See the included technical guide for MAP, turbulence, PAC, lightning and log replay.

## SkunkCrafts Updater 4.0
Close X-Plane. Select your X-Plane installation, choose Check for new addons, select CMB CL650 WXR, then Check updates and Update / repair. If you have 1.1.1, keep its existing configuration until the update completes. The updater preserves customised targets.txt coordinates.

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
