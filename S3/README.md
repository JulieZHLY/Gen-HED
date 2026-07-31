# Dataset S3: CARLA simulation, random injection (0895 setting)

Part of the six-dataset Gen-HED benchmark for GPS-spoofing detection research
(S1-S4: CARLA simulation; R1-R2: physical-vehicle replays).

## Summary

| Item | Value |
|---|---|
| Platform | CARLA 0.9.14 + Apollo 6.0 EDU (Town10HD) |
| Driving trajectory | Town10 new_60 |
| Attack temporal evolution | random |
| Frames (10 Hz) | 82,701 |
| Complete attack segments | 135 |
| Positive frames (ratio) | 12,854 (15.543%) |
| Normal-frame GNSS-LiDAR residual median | 0.155 m |

S2/S3 share the new_60 driving trajectory and differ only in attack temporal evolution (S2 exponential, S3 random).

## How the data were generated

Clean driving data were collected with CARLA 0.9.14 integrated with Baidu Apollo 6.0 EDU on the Town10HD map (Town10 new_60 driving trajectory). During strict 1.0x replay, a software routine perturbs the horizontal GNSS position innovation inside the
error-state Kalman filter (ESKF) of the localization stack. The injected-offset envelope is
E_k = min(0.2 * 1.02^k, 0.895 m), the setting labeled `0895`; in the random mode, a per-frame factor u ~ U(0.4, 1.0) scales the envelope, so the offset varies non-monotonically from frame to frame.
A segment starts only while the natural fusion-GNSS discrepancy is below a start gate and ends when the monitored
discrepancy reaches 0.895 m or a configured duration limit. Injection intervals are exactly logged and define the labels.

**Scope note.** This is an open-loop, replay-time software injection at the filter's innovation boundary. It does not
involve RF transmission or receiver capture, and no live GNSS signal was broadcast at any time. The exported
`msf_gnss` channel (and RTK where present) remains a pre-injection reference, while `fusion` and `msf_lidar` are
filter outputs affected by the injection; the exported channels are not independent sensor estimates.

## File and schema

- `S3_new60_random_0895_10hz.csv.gz`: gzip-compressed CSV, one row per 10 Hz frame.
- 103 columns in a fixed order shared by all six datasets; the final column `is_spoofing` is the frame label
  (1 = frame inside a logged injection interval, 0 = otherwise). A fixed group of 32 domain-constant sensor columns
  is retained only for schema alignment. All rolling quantities were computed with past-only (causal) windows.

Integrity: SHA-256 checksums for every data file are listed in `../MANIFEST.sha256`.

## Citation

If you use this dataset, please cite:

> L. Zhu et al., "Gen-HED: A Controlled Comparison of Feature Construction and Sequential Supervision for
> GPS Spoofing Detection," ACM Transactions on Autonomous and Adaptive Systems (under revision), 2026.

`README_internal_zh.md` in this folder is the original internal construction log (Chinese) kept for provenance.
