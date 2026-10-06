# Per-SoC status

State of the `aperto` branch (2026-10-04). "Fully open" = open driver, OpenIMP and streamer run from a flashed image. Details: [Supported SoCs and Sensors](Supported-SoCs-and-Sensors), [Feature Matrix](Feature-Matrix).

| SoC | Kernel | Status |
|---|---|---|
| T10 | 3.10.14 | Fully open; H.264, hardware JPEG, second stream, OSD, motion detection, day/night; reload (5 cycles) and boot guard verified. Image controls partly documented. |
| T20 | 3.10.14 | Fully open; 1 h 44 min soak without errors; vendor-identical OEM rate controller by default. |
| T21 | 3.10.14 | Fully open; vendor-identical rate controller, reference-buffer sharing on; AE/ADR/defog/AWB lifted from the vendor module. |
| T23 | 3.10.14 | Fully open with the native Helix encoder, no vendor helper (2 h 34 min soak). Open: rare single Helix encode error (errno 5), no real WDR. |
| T30 | 3.10.14 | Builds against a real T30 kernel; not device-verified in the campaign. |
| T31 | 3.10.14 | Reference SoC: H.264, HEVC, hardware JPEG, OSD, rotation, AEC; 2 h 53 min soak without errors. |
| T40 | 4.4.94 | Builds; AVPU H.264 path from upstream work; not part of the device campaign. |
| T41 | 4.4.94 | Fully open from a flashed image (H.264, H.265); reload verified (10/10). Open: live flip, night column noise, short IVS gaps, OOM with three parallel streams at 30 MB rmem (26 MB works). |
