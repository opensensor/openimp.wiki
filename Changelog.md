# Changelog

The full, dated change log of the test campaign (since 2026-09-30) is kept with the project documentation as `OPEN_STACK_CHANGELOG.md`, next to the feature matrix (`FEATURE_MATRIX.md`), `OPENIMP_BEYOND_VENDOR.md` and `OPENIMP_SOC_DIFFS.md`. This page is a summary.

## State on 2026-10-04

All test cameras run the open kernel driver, OpenIMP and timps: cam-A (T31), cam-B (T23), cam-C (T20), cam-D (T21), cam-E (T10), cam-F (T41) and cam-H (T23). Since 2026-10-04 17:39 they run full OTA images built from thingino `aperto` with open-tx-isp and OpenIMP `aperto`: 30/30 snapshots, 0 oops, 0 VPU errors. A 24 h soak started at 17:50; the first release tag follows after it. No Ingenic or neo helper libraries remain on the images (T23 also needs no vendor helper process).

## Highlights by area

**OpenIMP**
- Real HEVC on T31; hardware JPEG on T31; native Helix encoder on T23 without vendor code.
- Capped rate-control modes, Allegro RC core on T31, vendor-identical OEM controllers on T10/T20, eprc on T21/T23.
- Real motion detection on T20/T21/T30; motion v2 (bounding boxes, strength, suppression after IR/gain jumps) on by default, `OPENIMP_MOTION_V2=0` restores the vendor algorithm.
- OSD on T20/T21 (IPU hook); real AECM echo cancellation on T31; software rotation on T31.
- Binaries 40-50 % smaller than the vendor library; rmem peak logging and shortfall hints.

**open-tx-isp**
- Lifecycle hardening (locking, use-after-free, STREAMOFF races, bounded tuning access) on all SoCs; module reload clean on every SoC including T41.
- Exposure readback, tuning controls wired (T23 about 45 control IDs), unknown IDs rejected.
- T21: stock AE and ADR lifted instruction by instruction; T23 vendor AE lifted (default on); T20 simple AE/AWB; T41 gc5603 tuning fix.
- Modules smaller than the vendor ones on T21, T23 and T31; 8 MB MMAP pool optional on T10/T20.
- Sensor module pinned while the ISP is open; sensor registry under `/proc/jz/sensor`.

**thingino integration**
- Packages `openimp` and `open-tx-isp` are in upstream thingino branch `aperto` (pull request #1756), pinned to the opensensor repositories (`aperto`); kernel VPU/rmem stability patches (#1748, #1752), optional boot guard (#1749) and two SC2336 flip fixes (#1750, #1751) are merged there. The guarded `fw_setenv` for T41 (#1738) is not upstream.

## Known open items

T23 sporadic Helix errno=5 (rare; the frequent frame drops had a fixed cause, a residual interrupt in the kernel wait patch) and rare unexplained hangs of earlier builds; T41 flip, day/night and AE/AWB quality, short IVS gaps; real WDR on T23; T10 image controls undocumented. See the feature matrix for the current table.
