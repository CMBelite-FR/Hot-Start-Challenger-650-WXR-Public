# CMB CL650 WXR 1.2.0

Changes since 1.1.1 · 19 December 2026

**Ground mapping (experimental)** — Select MAP on either side to combine terrain, water and precipitation on the PFD or MFD up to 100 NM where scenery is available. The MAP tab separates the surface and weather layers and shows the beam profile.

**Weather returns** — The model accounts for the illuminated volume, terrain shielding, range and two-way rain loss. Local observations refine weak returns. Strong, well-supported cores can remain red at long range. Aircraft SAT is informational.

**Automatic scanning** — The two elevations follow flight conditions. Quiet, Dark Cockpit uses the projected flight path and local wet tops. OverFlight retains nearby threats in cruise.

**Wet turbulence** — WX+TURB and TURB join adjacent 1 NM² observations. In a confirmed convective core, magenta can extend across connected yellow and red returns at the sampled height. Calm and dry readings constrain the area. The limit is 40 NM.

**PAC indication** — A yellow segment now needs recent attenuation data and a visible weather echo on the same bearing. The segment clears when the supporting echo disappears.

**Flight displays** — Improved DCP 2 identification, MFD popup alignment and MFD 2 selector colours. CHART suppresses radar on MFD 2. Floating overlays recheck the instrument after a move, resize or closure to reduce ghosting.

**Weather coverage and LX** — The weather cache prioritises nearby data at high simulation speeds. Lightning tracks can reconnect after a brief gap. LX detection decreases from 100 to 200 NM.

**Diagnostics** — Overview adds coverage, sample age, a separate sweep before Dark Cockpit filtering and a projected flight path. Inspect power, loss, PAC and the displayed colour in live or recorded data.
