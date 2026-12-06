# Hot Start Challenger 650 Weather Radar

Release candidate **v1.0.0 RC3** for the Hot Start Challenger 650 in X-Plane 12 on Windows or Linux (x86-64).

[Download the installable v1.0.0 RC3 ZIP](https://github.com/CMBelite-FR/Hot-Start-Challenger-650-WXR-Public/raw/refs/heads/V1.0.0_RC3/CMB_CL650_WXR_v1.0.0_RC3.zip)

Close X-Plane and extract the `CMB_CL650_WXR` folder into `X-Plane 12/Resources/plugins/`. If you already have this plugin installed, move the older copy out of that folder first.

The ZIP includes the English README and [illustrated RC3 technical guide](CMB_CL650_WXR_v1.0.0_RC3_Technical_Guide.pdf). Linux requires glibc 2.38 or newer and libstdc++ with GLIBCXX_3.4.26.

## Changes in v1.0.0 RC3

- **Wet turbulence boundary.** After a wet turbulent sample (precipitation above zero and turbulence at least 0.35), the plugin checks neighbouring positions in **1 NM steps at the same altitude**. Wet turbulent neighbours can extend the search. Dry or calmer samples constrain the magenta area on the cockpit radar and in the plugin window.
- **Progressive updates.** Boundary checks and discovery share at most one turbulence weather query per 0.40 seconds across both sides. The contour develops over successive samples and sweeps. One nautical mile is the probe spacing, and coverage depends on the available observations.
- **Cockpit check.** Select WX+TURB or TURB, use a display range of 40 NM or less for a closer view, then compare the cockpit return with the same screen in the plugin window. In `Output/CMB_CL650_WXR.log`, `TURB_SITE source=contour` identifies a 1 NM neighbour and `source=discovery` identifies a search sample.

## Changes in v1.0.0 RC2

- **MFD2 WX/LX colour.** The selected WX and LX labels on MFD2 use MFD1’s native cyan as their colour reference. Check the two legends with the display brightness matched.
- **RDR MENU timeout.** Each PFD closes its radar menu after 20 seconds of inactivity. Navigating or selecting a menu item on that side restarts its timer. Pressing RDR MENU again closes it immediately. Closing the menu leaves the current radar settings and sweep in effect.

## Changes introduced in v1.0.0 RC1 (since v0.9.0)

- **Wet turbulence zones.** In the plugin window, observations with precipitation above zero and turbulence of at least 0.35 appear in solid magenta. RC1 introduced a rule to join neighbouring observations up to **5 NM apart horizontally** and **450 m apart vertically**, including both limits. Three mutually close observations fill the triangle between them. Larger groups connect neighbour by neighbour, so a zone can span more than 5 NM end to end.
- **Cockpit returns.** In v0.9.0, WX+TURB could show magenta only over red echoes. RC1 can overlay wet turbulence on **green, yellow or red** precipitation echoes acquired by the sweep, within **40 NM**.
- **PAC diagnostics.** In `Output/CMB_CL650_WXR.log`, `RADAR_STATUS` reports PAC as off, enabled or alert for each display, together with the reason and the number of visible arc pixels. This distinguishes an enabled PAC with no arc from an active attenuation alert.
- **Turbulence diagnostics.** `XP_TURB` now records every valid section probe, up from one in four. The new `TURB_SITE` entries record cockpit probe position, altitude, precipitation, turbulence intensity, wet/dry/invalid classification and threshold result. `RADAR_STATUS` also reports the number of magenta pixels in the visible frame.
