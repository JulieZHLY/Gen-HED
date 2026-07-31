# Dataset R2: Physical vehicle, exponential injection (0895 setting)

Part of the six-dataset Gen-HED benchmark for GPS-spoofing detection research
(S1-S4: CARLA simulation; R1-R2: physical-vehicle replays).

## Summary

| Item | Value |
|---|---|
| Platform | Pix Moving HOOKE chassis (real vehicle) |
| Driving trajectory | closed-loop test route (Research Institute site) |
| Attack temporal evolution | exponential |
| Frames (10 Hz) | 119,344 |
| Complete attack segments | 269 |
| Positive frames (ratio) | 19,432 (16.282%) |
| Normal-frame GNSS-LiDAR residual median | 0.031 m |

R1/R2 replay the same physical-vehicle source recording and differ in injection seed and rest intervals; R2 has higher attack density. Six aborted injection starts (175 partial-interval rows) were excised during construction; see R2_export_summary.csv.

## How the data were generated

Clean driving data were recorded on a Pix Moving HOOKE drive-by-wire chassis equipped with a CHCNAV CGI-410 integrated GNSS/INS unit and a RoboSense RS-Helios 32-beam LiDAR, driving a closed-loop route at a research-institute test site. During strict 1.0x replay, a software routine perturbs the horizontal GNSS position innovation inside the
error-state Kalman filter (ESKF) of the localization stack. The injected-offset envelope is
E_k = min(0.2 * 1.02^k, 0.895 m), the setting labeled `0895`; in the exponential mode, the offset follows the envelope directly and grows monotonically toward the cap.
A segment starts only while the natural fusion-GNSS discrepancy is below a start gate and ends when the monitored
discrepancy reaches 0.895 m or a configured duration limit. Injection intervals are exactly logged and define the labels.

**Scope note.** This is an open-loop, replay-time software injection at the filter's innovation boundary. It does not
involve RF transmission or receiver capture, and no live GNSS signal was broadcast at any time. The exported
`msf_gnss` channel (and RTK where present) remains a pre-injection reference, while `fusion` and `msf_lidar` are
filter outputs affected by the injection; the exported channels are not independent sensor estimates.

## File and schema

- `R2_vehicle_exponential_0895_10hz.csv.gz`: gzip-compressed CSV, one row per 10 Hz frame.
- `R2_export_summary.csv`: construction log of excised partial injection intervals (aborted starts).
- 103 columns in a fixed order shared by all six datasets; the final column `is_spoofing` is the frame label
  (1 = frame inside a logged injection interval, 0 = otherwise). A fixed group of 32 domain-constant sensor columns
  is retained only for schema alignment. All rolling quantities were computed with past-only (causal) windows.

Integrity: SHA-256 checksums for every data file are listed in `../MANIFEST.sha256`.

## Citation

If you use this dataset, please cite:

> L. Zhu et al., "Gen-HED: A Controlled Comparison of Feature Construction and Sequential Supervision for
> GPS Spoofing Detection," ACM Transactions on Autonomous and Adaptive Systems (under revision), 2026.

`README_internal_zh.md` in this folder is the original internal construction log (Chinese) kept for provenance.
