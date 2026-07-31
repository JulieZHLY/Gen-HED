# Gen-HED Benchmark Datasets

Six software-injected GPS-spoofing detection datasets accompanying the paper:

> L. Zhu et al., "Gen-HED: A Controlled Comparison of Feature Construction and Sequential Supervision for GPS Spoofing Detection," ACM Transactions on Autonomous and Adaptive Systems (under revision), 2026.

## Datasets

| ID | Platform | Driving trajectory | Attack evolution | Frames (10 Hz) | Segments | Positive frames (ratio) |
|---|---|---|---|---|---|---|
| [S1](S1/) | CARLA 0.9.14 + Apollo 6.0 EDU (Town10HD) | carla-16 | exponential | 122,546 | 194 | 20,160 (16.451%) |
| [S2](S2/) | CARLA 0.9.14 + Apollo 6.0 EDU (Town10HD) | new_60 | exponential | 82,702 | 135 | 11,823 (14.296%) |
| [S3](S3/) | CARLA 0.9.14 + Apollo 6.0 EDU (Town10HD) | new_60 | random | 82,701 | 135 | 12,854 (15.543%) |
| [S4](S4/) | CARLA 0.9.14 + Apollo 6.0 EDU (Town10HD) | carla-16 | random | 122,546 | 199 | 19,176 (15.648%) |
| [R1](R1/) | Pix Moving HOOKE chassis (real vehicle) | test-site loop | exponential | 122,508 | 137 | 9,998 (8.161%) |
| [R2](R2/) | Pix Moving HOOKE chassis (real vehicle) | test-site loop | exponential | 119,344 | 269 | 19,432 (16.282%) |

The same-map simulation design supports matched contrasts: S1/S4 share the carla-16 trajectory and S2/S3 share the
new_60 trajectory, each pair differing only in attack temporal evolution. R1/R2 replay one physical-vehicle source
recording with different injection seeds and rest intervals.

## Data format

Every dataset is a gzip-compressed CSV with one row per 10 Hz frame and the same 103 columns in one fixed order.
The final column `is_spoofing` is the frame label: 1 inside a logged injection interval, 0 otherwise. A fixed group
of 32 domain-constant sensor columns is retained only for schema alignment. All rolling quantities were computed
with past-only (causal) windows. Each folder's `README.md` documents the generation procedure and per-dataset details.

## How the attacks were generated

During strict 1.0x replay of clean recordings, a software routine perturbs the horizontal GNSS position innovation
inside the localization stack's error-state Kalman filter. The injected-offset envelope is
E_k = min(0.2 * 1.02^k, 0.895 m), the setting labeled `0895`. The exponential mode applies the envelope directly;
the random mode scales it by a per-frame factor u ~ U(0.4, 1.0). Injection intervals are exactly logged and define
the labels.

**Scope note.** This is an open-loop, replay-time software injection at the filter's innovation boundary. It does not
involve RF transmission or receiver capture, and no live GNSS signal was broadcast at any time. In the exported
tables, `msf_gnss` (and RTK where present) remains a pre-injection reference, while `fusion` and `msf_lidar` are
filter outputs affected by the injection; the exported channels are not independent sensor estimates.

## Integrity

SHA-256 checksums for all data files are listed in [`MANIFEST.sha256`](MANIFEST.sha256). Verify with:

```
sha256sum -c MANIFEST.sha256
```

## Citation

```bibtex
@article{zhu2026genhed,
  title   = {Gen-HED: A Controlled Comparison of Feature Construction and Sequential Supervision for GPS Spoofing Detection},
  author  = {Zhu, Liyu and Chen, Baijun and Liang, Jiefeng and Zhang, Junqi and Zeng, Lihui and Huang, Chengling and Zhang, Cuiping and Li, Xiaojian and Nie, Jun},
  journal = {ACM Transactions on Autonomous and Adaptive Systems},
  note    = {Under revision},
  year    = {2026}
}
```
