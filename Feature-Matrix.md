# Feature matrix (RC1)

State: **RC1 v2026.10.11-rc1** (OpenIMP agg-35 687a68e4, open-tx-isp 6e464ac7). Open stack vs vendor stack, one row per feature, one column per SoC. The table below is the overview of the repository's matrix; every row links to its detail section (full per-SoC text, evidence and the vendor-stack behaviour) in the tag-pinned file.

- Full matrix, pinned to the RC1 tag: [`docs/FEATURE_MATRIX.md`](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md)
- HTML version: [`feature-matrix.html`](https://htmlpreview.github.io/?https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/feature-matrix.html)
- For application authors: [`OPENIMP_BEYOND_VENDOR.md`](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/OPENIMP_BEYOND_VENDOR.md), summarised in [Beyond the Vendor](Beyond-the-Vendor)
- Release: [v2026.10.11-rc1](https://github.com/opensensor/openimp/releases/tag/v2026.10.11-rc1); other pages: [Per-SoC Status](Per-SoC-Status), [Changelog](Changelog)

## RC2 work in progress (2026-10-17, branches, not in `next`)

Device-tested on branches (details: [Changelog](Changelog)): T41 apitest 217 PASS / 0 FAIL (`GetWdrOutputMode` accepted and read back like the vendor no-op, `GetDefaultBinPath` reports the loaded bin; encoder ROI stays opt-in); T41 AE regulates (dark room IT 2152 / 32x within 4 s, light on back in about 4 s, two sensors; sc5336 target-table knot, gc5603 gain LUT, frame-rate re-apply fixed); T41 boot oops fixed; T40 vendor AE converges per frame in the open driver (devtest, gain still 4-5x above the vendor), T40 anti-flicker Set/Get fixed and on by default; Cinnado D1 T41 profile with IR cut, PTZ and LEDs. Open: T40 module-context inits (BCSH/CCM refresh hang), T41 gc5603 colour cast, streamer day/night detector, PTZ homing.

## Since RC1 (`next`, agg-36 to agg-38, not released)

The table below is the RC1 state. `next` has moved on (build and host tests only, no soak yet); changes that touch matrix cells, device-tested where stated (details: [Changelog](Changelog)):

- **T40:** frame-level rate control, AVPU command lists and H.265 (device-tested on its branch), ISP-drawn OSD, `Get/SetMask`, `SwitchBin` (device-tested), `StartNightMode` and `Bypass_Bind` (device-tested), `GetAwbStatistics` (device-tested); SEI, draw attributes, ROI map and about 22 ISP controls host-tested. Gap count 120 to 109 after agg-36.
- **T41:** seven ISP tuning calls of libimp 1.2.6 device-tested (AE/AWB converge step, CT trend offset, EV/AT list, statistics configuration, `GetHVFlip`), `GetAwbStatistics` device-tested; `WaitFrameDone` returns a constant counter; `SwitchBin`, `AutoZoom`, mask block and scaler level host-tested only. Gap count 179 to 177.
- **T23/T31:** `GetAwbZone` device-tested with the vendor block and a freshness check; T23 gaps 15 to 14.
- **T30:** 317 of 334 vendor exports (host tests only, no camera); gaps 54 to 19.
- **In progress, not in `next`:** the open T40 kernel driver on the T40XP/sc830ai board delivers real frames but is not released. State 2026-10-15 (driver branch `claude/t40-integration-1015`): test application 24/0, 10 minutes of streaming without an oops, colour cast solved with an opt-in (colour-saturation index about 8), CDNS/YSP/ADR as opt-in vendor-equivalent blocks.

## How to read it

Release SoCs: **T10, T20, T21, T23, T31**. **T30, T40 and T41 are experimental** and not part of the release promise. The T30 and T40 columns were added on 2026-10-10 from host and build evidence only (no T30 camera in the lab; T40 has had one first device run, see [Per-SoC Status](Per-SoC-Status)), so no T30 cell is better than "in progress".

| Symbol | Meaning |
|---|---|
| ✅ | supported: works, matches vendor behaviour, tested or backed by the changelog |
| ✅+ | improved beyond vendor: more robust, leaner or more functional than the vendor stack |
| ⚠️ | known defect or deviation: runs, but with a known defect or a deviation from the vendor |
| 🔧 | in progress: code present or a test pending |
| 📋 | planned, not started |
| ❌ | missing: not implemented |
| — | the hardware does not have it |
| ? | unknown: not documented, deliberately not guessed |

Where a cell and the changelog disagree, the changelog and the detail section win; the matrix is a chronological test log and newest results win. Gap counts of the vendor API (functions per SoC that are not fully done): T10 41, T20 39, T21 18, T23 15, T31 8, T30 54 of 347 (all missing exports), T40 120 of 398, T41 179.

## Matrix

| # | Feature | T10 | T20 | T21 | T23 | T30 | T31 | T40 | T41 |
|--:|---|---|---|---|---|---|---|---|---|
| | **ISP core and image pipeline** | | | | | | | | |
| 1 | [ISP core / sensor bring-up](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#1-isp-core--sensor-bring-up) | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| 2 | [Reload / error handling (rmmod, stop/start)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#2-reload--error-handling-rmmod-stopstart) | ✅+ | ✅+ | ✅+ | ✅+ | ? | ✅+ | ? | ✅ |
| 3 | [Boot guard (protection against boot loops)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#3-boot-guard-protection-against-boot-loops) | ✅+ | ✅ | ✅+ | ✅ | ? | ✅ | ? | — |
| | **Exposure (AE)** | | | | | | | | |
| 4 | [AE control](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#4-ae-control) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | 🔧 | ✅ |
| 5 | [AE compensation, backlight, highlight](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#5-ae-compensation-backlight-highlight) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | — | ✅ |
| 6 | [Max gain, IT max, sensor FPS](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#6-max-gain-it-max-sensor-fps) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | 🔧 | ✅ |
| 7 | [Anti-flicker (50/60 Hz)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#7-anti-flicker-5060-hz) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | ✅ |
| | **Colour and image quality** | | | | | | | | |
| 8 | [White balance (AWB, presets, manual)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#8-white-balance-awb-presets-manual) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | ? | ✅ |
| 9 | [CCM / LSC (lens shading)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#9-ccm--lsc-lens-shading) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | 🔧 | ❌ |
| 10 | [Day/night switching (ISP side)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#10-daynight-switching-isp-side) | ✅ | ✅ | ✅ | ✅+ | ? | ✅ | ? | ✅ |
| 11 | [IR cut / IR LED](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#11-ir-cut--ir-led) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | ✅ |
| 12 | [Brightness / contrast / saturation / sharpness / hue](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#12-brightness--contrast--saturation--sharpness--hue) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | ⚠️ | ✅ |
| 13 | [Mirror / flip](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#13-mirror--flip) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | ✅ |
| 14 | [WDR / ADR / DRC](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#14-wdr--adr--drc) | ✅ | ✅+ | ✅+ | ✅+ | ? | ✅ | 🔧 | ❌ |
| 15 | [Defog](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#15-defog) | ✅ | ✅+ | ✅+ | ✅+ | ? | ✅ | — | ❌ |
| 16 | [Noise reduction (2DNR/3DNR, Sinter, Temper)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#16-noise-reduction-2dnr3dnr-sinter-temper) | ✅+ | ✅+ | ✅+ | ✅ | ? | ✅ | — | ⚠️ |
| 17 | [DPC (defect pixels)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#17-dpc-defect-pixels) | ✅+ | ✅+ | ✅+ | ✅ | ? | ✅ | — | ❌ |
| 18 | [Scene mode / colour effects (B/W, negative, sepia, vivid)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#18-scene-mode--colour-effects-bw-negative-sepia-vivid) | ✅+ | ✅ | ✅+ | ✅ | ? | ✅ | — | ❌ |
| 19 | [Privacy mask (ISP hardware block)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#19-privacy-mask-isp-hardware-block) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ❌ | ✅ |
| 20 | [Front crop / scaler level / CSC presets](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#20-front-crop--scaler-level--csc-presets) | ✅ | ✅ | ✅ | ✅ | ? | ⚠️ | ❌ | ❌ |
| 21 | [Rotation 90°/270°](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#21-rotation-90270) | — | — | — | ✅ | ? | ✅ | ? | ❌ |
| | **Video encoder and streams** | | | | | | | | |
| 22 | [H.264](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#22-h264) | ✅ | ✅ | ✅ | ✅+ | 🔧 | ✅ | ✅ | ✅ |
| 23 | [H.265 / HEVC](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#23-h265--hevc) | — | — | — | — | ❌ | ✅ | ❌ | ✅ |
| 24 | [JPEG / MJPEG / snapshot](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#24-jpeg--mjpeg--snapshot) | ✅ | ✅ | ✅+ | ✅ | 🔧 | ✅ | 🔧 | ✅ |
| 25 | [Sub-stream / scaler (ch1 640×360)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#25-sub-stream--scaler-ch1-640360) | ✅ | ✅ | ✅ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| 26 | [Rate-control mode (CBR/VBR/FixQP/Capped*/SMART)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#26-rate-control-mode-cbrvbrfixqpcappedsmart) | ✅+ | ✅ | ✅ | ✅ | 🔧 | ✅ | ⚠️ | ✅ |
| 27 | [RC parameters (QP steps, staticTime, changePos, qualityLvl, I bias)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#27-rc-parameters-qp-steps-statictime-changepos-qualitylvl-i-bias) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | ⚠️ |
| 28 | [OSD: text, bitmap, rectangle, line, cover](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#28-osd-text-bitmap-rectangle-line-cover) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ✅+ | ✅ |
| 29 | [IVS / motion detection](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#29-ivs--motion-detection) | ✅ | ✅+ | ✅ | ✅ | ? | ✅+ | ✅ | ✅ |
| 30 | [Frame source / VBM pool](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#30-frame-source--vbm-pool) | ✅ | ✅ | ✅+ | ✅ | 🔧 | ✅ | ✅ | ✅ |
| | **Audio (documentation only, no tests)** | | | | | | | | |
| 31 | [Audio input (AI)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#31-audio-input-ai) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | — |
| 32 | [Audio output (AO, speaker)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#32-audio-output-ao-speaker) | ✅ | ✅ | ✅ | ✅ | ? | ✅ | ? | — |
| 33 | [Echo cancellation (AEC)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#33-echo-cancellation-aec) | ✅ | ✅ | ✅ | ✅ | ? | ✅+ | ? | — |
| | **Memory, size, load** | | | | | | | | |
| 34 | [libimp size (code + data)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#34-libimp-size-code--data) | ✅+ | ✅+ | ✅+ | ✅+ | ? | ✅+ | ? | ✅+ |
| 35 | [Kernel module size](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#35-kernel-module-size) | ✅ | ✅ | ✅+ | ✅+ | ? | ✅+ | ? | ✅ |
| 36 | [Video memory (rmem) / MemFree](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#36-video-memory-rmem--memfree) | ✅ | ✅ | ✅+ | ✅+ | ? | ✅ | ? | ✅ |
| 37 | [Reference-frame sharing (BUF_SHARE_CFG)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#37-reference-frame-sharing-buf_share_cfg) | — | — | ✅+ | ✅+ | ? | — | ? | ? |
| 38 | [CPU load (documented figures)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#38-cpu-load-documented-figures) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | ? | ✅+ |
| | **Stability, helper libraries, telemetry** | | | | | | | | |
| 39 | [Kernel soc_vpu / Helix hardening](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#39-kernel-soc_vpu--helix-hardening) | ✅+ | ✅+ | ✅+ | ✅+ | ? | — | — | ✅ |
| 40 | [AVPU kernel driver (T31/T40/T41) review](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#40-avpu-kernel-driver-t31t40t41-review) | — | — | — | — | — | ✅+ | 🔧 | ✅ |
| 41 | [Long-term stability / hangs](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#41-long-term-stability--hangs) | ✅ | ✅ | ✅ | ⚠️ | ? | ⚠️ | ? | ⚠️ |
| 42 | [Helper libraries libalog / libsysutils](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#42-helper-libraries-libalog--libsysutils) | ✅+ | ✅+ | ✅+ | ✅+ | ? | ✅+ | ? | ✅+ |
| 43 | [Tuning getters / readback](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#43-tuning-getters--readback) | ✅ | ✅ | ✅+ | ✅ | ? | ✅ | 🔧 | ✅ |
| 44 | [Encoder telemetry / diagnostics](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#44-encoder-telemetry--diagnostics) | ✅+ | ✅+ | ✅+ | ✅+ | ? | ✅+ | ? | ⚠️ |
| | **Region of interest** | | | | | | | | |
| 45 | [Encoder ROI (region QP)](https://github.com/opensensor/openimp/blob/v2026.10.11-rc1/docs/FEATURE_MATRIX.md#45-encoder-roi-region-qp) | ✅ | ✅ | ✅+ | ✅ | ? | ✅+ | ❌ | 🔧 |

## Known issues of RC1

See the "Known issues (RC1)" list in the [Changelog](Changelog#rc1-v20261011-rc1): T41 channel 1 colour at night, one unexplained T31 black picture of about 80 s, T23 dusk day/night flapping (decided by the application), T40 CBR at about 20 % of the target and no H.265.
