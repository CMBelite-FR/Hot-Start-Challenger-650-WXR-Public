# Hot Start Challenger 650 Weather Radar

Release candidate **v1.0.0 RC1** for the Hot Start Challenger 650 in X-Plane 12 on Windows or Linux (x86-64).

[Download the installable v1.0.0 RC1 ZIP](https://github.com/CMBelite-FR/Hot-Start-Challenger-650-WXR-Public/raw/refs/heads/V1.0.0_RC1/CMB_CL650_WXR_v1.0.0_RC1.zip)

Close X-Plane and extract the `CMB_CL650_WXR` folder into `X-Plane 12/Resources/plugins/`. If you already have this plugin installed, move the older copy out of that folder first.

The ZIP includes the English README and illustrated technical guide. Linux requires glibc 2.38 or newer and libstdc++ with GLIBCXX_3.4.26.

## Changes since v0.9.0

- **Wet turbulence zones.** In the plugin window, observations with precipitation above zero and turbulence of at least 0.35 appear in solid magenta. The window and cockpit join neighbouring observations up to **5 NM apart horizontally** and **450 m apart vertically**, including both limits. Three mutually close observations fill the triangle between them. Larger groups connect neighbour by neighbour, so a zone can span more than 5 NM end to end.
- **Cockpit returns.** In v0.9.0, WX+TURB could show magenta only over red echoes. RC1 can overlay wet turbulence on **green, yellow or red** precipitation echoes acquired by the sweep, within **40 NM**.
- **PAC diagnostics.** In `Output/CMB_CL650_WXR.log`, `RADAR_STATUS` reports PAC as off, enabled or alert for each display, together with the reason and the number of visible arc pixels. This distinguishes an enabled PAC with no arc from an active attenuation alert.
- **Turbulence diagnostics.** `XP_TURB` now records every valid section probe, up from one in four. The new `TURB_SITE` entries record cockpit probe position, altitude, precipitation, turbulence intensity, wet/dry/invalid classification and threshold result. `RADAR_STATUS` also reports the number of magenta pixels in the visible frame.
