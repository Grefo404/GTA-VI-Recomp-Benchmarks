# Preliminary Build-Level Performance Report
## Coroq 1.5.1 FPS First vs. Suspect Classic 3.1.0 FPS Mode On

**Test date:** 29 December 2026  
**System:** Ryzen 7 2700X / GeForce RTX 2070 SUPER 8 GB / 16 GB DDR4  
**Status:** Preliminary observations from recorded runs

> **Important:** These builds were measured with different built-in benchmark methods. Coroq used a six-zone test lasting about 19 minutes; Suspect Classic used its in-game 60-second F10 benchmark in one scene. This is not a strict A/B test and does not establish a universal performance ranking.

## 1. Test system

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 7 2700X |
| GPU | MSI GeForce RTX 2070 SUPER Gaming X, 8 GB |
| RAM | 16 GB DDR4-3200, dual-channel (2 × 8 GB) |
| Motherboard | ASUS PRIME B450-PLUS, BIOS 4655 |
| OS | Windows 10 22H2 |
| NVIDIA driver | 621.47 |
| Storage | NVMe SSD |

These results describe one system only.

## 2. Conditions recorded

| Setting | Coroq 1.5.1 FPS First | Suspect Classic 3.1.0 FPS Mode On |
|---|---|---|
| Benchmark profile label | Series S | Custom (F10 result card) |
| Output resolution | 2560 × 1440 | 2560 × 1440 |
| Render resolution | 1280 × 720 | 1280 × 720 |
| Upscaler | DLSS Performance | DLSS Performance |
| Frame Generation | Off | Off |
| Ray Tracing | Off | Off |
| NVIDIA Reflex | On | On |
| Method | Six-zone built-in benchmark | In-game F10, 60 seconds |
| Duration | 19:06 | 60 seconds per run |

**Profile clarification:** Coroq reports Series S. Suspect F10 reports **Custom**, not Series S. The matching render/output dimensions do not make those profile labels equivalent.

### Suspect settings

FPS Mode **On** was enabled before the game session and before all three F10 runs. Recorded options:
- Draw distance scale: 60%.
- Crowd density: 40%.
- Traffic density: 40%.
- View Distance: 75% (the UI marked it “No Effect”).
- Object distance scale: 0.75. This was saved after the first run; the user confirmed a full game restart before the 16:54 run, so 0.75 was in effect for the second and third runs.

## 3. Coroq 1.5.1 — FPS First

Six-zone built-in benchmark with warm-up lap. Duration 19:06.

| Metric | Result |
|---|---:|
| Average rendered FPS | **30.2** |
| 1% Low | 17.5 FPS |
| 0.1% Low | 13.9 FPS |
| P95 frame time | 44.7 ms |
| P99 frame time | 51.2 ms |
| Frames over 100 ms | 0 |
| Longest frame | 90.3 ms |
| Typical GPU frame time | 28.7 ms |
| Peak VRAM | 5.7 / 7.8 GB |

### Coroq results by zone

| Zone | Average rendered FPS | 1% Low |
|---|---:|---:|
| Island road | 36.3 | 25.9 |
| City centre | 29.0 | 18.3 |
| Coast | 31.3 | 23.1 |
| Port road | 33.6 | 22.0 |
| Home | 31.8 | 19.0 |
| Fast drive | 26.7 | 15.9 |

The user reported visible stutters in some scenes, especially during **Fast drive**, which was also the weakest zone by average FPS.

![Coroq FPS by benchmark zone](charts/coroq_zones.svg)

## 4. Suspect Classic 3.1.0 — FPS Mode On

In-game F10 benchmark, scene: `Driving through Vice City`. Each run measured 60 seconds.

| Metric | 16:46 | 16:54 | 17:07 |
|---|---:|---:|---:|
| Average FPS | 21.3 | 19.6 | **22.1** |
| Minimum FPS | 11.7 | 6.8 | **19.2** |
| 1% Low | 5.9 | 4.7 | **16.5** |
| 0.1% Low | 3.7 | 2.9 | **15.2** |
| P95 frame time | 56.7 ms | 61.4 ms | **54.2 ms** |
| P99 frame time | 78.2 ms | 138.1 ms | **58.5 ms** |
| Hitches over 50 ms/min | 248 | 460 | 244 |
| Hitches ≥100 ms/min | 10.9 | 17.0 | **0** |
| Freezes ≥500 ms/min | 0 | 0 | 0 |
| Seconds excluded | 2.0 | 7.6 | 0.0 |
| Peak VRAM | 6333 MB | 6329 MB | 6359 MB |
| Estimated GPU time/frame | 35.0 ms | 36.9 ms | 33.6 ms |

Suspect showed substantial run-to-run variation over these short measurements. The 17:07 result had the best low-percentile and tail-frame metrics of the three runs. All three are retained; the best run is not substituted for the full series.

![Suspect run-to-run variation](charts/suspect_variation.svg)

## 5. Side-by-side view

For a compact view, Coroq's single FPS First run is shown beside the **best of the three Suspect runs**. See the full table above for all Suspect measurements.

| Metric | Coroq FPS First | Suspect FPS Mode On — best run |
|---|---:|---:|
| Average FPS | **30.2** | 22.1 |
| 1% Low | **17.5** | 16.5 |
| 0.1% Low | 13.9 | **15.2** |
| P95 frame time | **44.7 ms** | 54.2 ms |
| P99 frame time | **51.2 ms** | 58.5 ms |
| Hitches ≥100 ms/min | 0 | 0 |
| Peak VRAM reported | 5.7 GB | about 6.3 GB |

![Average and low-percentile FPS](charts/fps_metrics.svg)

![Frame-time percentiles](charts/frametime_percentiles.svg)

Within these recorded runs, Coroq reported higher average rendered FPS and lower P95/P99 values. The best Suspect run reported a slightly higher 0.1% Low. These are descriptive differences only: the benchmark methods, scenes, durations, and measurement implementations differ.

## 6. Supplementary Coroq test — DLSS Balanced + FG 2×

This is a separate reference series, **not part of the FPS First vs. FPS Mode On comparison**.

| Run | Duration | Rendered FPS | Output FPS with FG 2× | 1% Low | 0.1% Low | P95 | P99 | Frames >100 ms | Longest frame | Peak VRAM |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 15:09 | 19:26 | 25.1 | 50.3 | 16.0 | 13.4 | 48.3 ms | 57.6 ms | 0 | 88.4 ms | 6.8 GB |
| 15:37 | 19:25 | 25.1 | 50.2 | 14.9 | 11.8 | 48.9 ms | 59.0 ms | 1 | 107.0 ms | 6.7 GB |

The approximately 50 FPS output is generated from an underlying rendered rate of about 25 FPS. Generated output FPS is not the same as real rendering FPS and does not remove base-frame-time spikes.

## 7. Observations

- Coroq FPS First recorded 30.2 average rendered FPS in its six-zone benchmark. Fast drive was its weakest zone and the section where the user noticed the most obvious stutters.
- Suspect Classic FPS Mode On recorded 19.6–22.1 average FPS across three 60-second F10 runs. Its low-percentile and P99 results varied materially between runs.
- Peak VRAM readings were about 5.7 GB for Coroq and 6.3 GB for Suspect. The applications report different available memory budgets, so cross-build VRAM comparisons are approximate.
- Coroq's separate Balanced + FG 2× tests reached about 50 output FPS while the underlying rendered rate stayed near 25 FPS.

## 8. Methodology limitations

1. **Different benchmark methods:** Coroq used a roughly 19-minute six-zone benchmark; Suspect used a 60-second F10 benchmark in one scene. This is the main limitation on direct comparison.
2. **Different metric implementations:** low-percentile, frame-time, exclusion, and hitch calculations come from each project's own benchmark implementation and may not be identical.
3. **Suspect variability:** three short runs showed a wide spread, particularly in P99 and hitch counts.
4. **Object distance setting:** the first Suspect run preceded application of Object distance scale 0.75; the second and third followed a full game restart. The available data does not isolate the effect of this setting on its own.
5. **Frame Generation:** the main FPS First vs. FPS Mode On comparison used FG Off. Coroq Balanced + FG 2× is reported separately.
6. **Single-system scope:** the results describe one PC only.
7. **Unofficial builds:** the measurements do not predict performance of a future official PC release.
8. **Evidence:** numeric values were transcribed from user-provided result screens and telemetry. This public report includes data tables and charts. Original game screenshots and full raw per-frame exports are not included in this repository snapshot.

## 9. Conclusion

On this Ryzen 7 2700X and RTX 2070 SUPER 8 GB system, Coroq 1.5.1 FPS First recorded 30.2 average rendered FPS in its six-zone benchmark. Suspect Classic 3.1.0 FPS Mode On recorded 19.6–22.1 average FPS across three 60-second F10 runs.

The current dataset **does not establish an overall winner** because the built-in benchmark methods are not equivalent. It documents how these specific builds behaved on one system under broadly aligned graphics settings and identifies what should be tested next.

The target of a stable 50–60 FPS experience remains unmet by the no-FG comparison. Coroq's supplementary FG 2× tests displayed about 50 output FPS, but the base rendering rate remained about 25 FPS and low-percentile performance still requires attention.

## 10. Next tests

- Compare Frame Generation 2× separately, only where telemetry confirms that it is active.
- Where possible, repeat tests with the same scene, route, duration, resolution, upscaler mode, and measurement tool.
- Preserve screenshots, settings captures, logs, and per-run result files with future measurements.
- Continue to report base rendered FPS separately from generated/output FPS.

## Files

- [Primary results CSV](data/primary_results.csv)
- [Coroq per-zone CSV](data/coroq_zones.csv)
- [Coroq Balanced + FG 2× reference CSV](data/coroq_balanced_fg2x_reference.csv)
- [Charts](charts/README.md)
- [Evidence note](evidence/README.md)

*Prepared from user-recorded benchmark results and in-game telemetry. No developer marketing claims or advertised performance figures were used as evidence for the conclusions.*
