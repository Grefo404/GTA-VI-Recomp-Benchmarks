# GTA VI Recomp — Community Performance Benchmarks

Independent, build-level performance testing of community-developed GTA VI Recomp projects on real PC hardware.

The purpose of this repository is to document what specific builds actually do on a specific test system: performance, frame pacing, memory use, stability, and compatibility. It is not a promotional ranking of launcher forks.

## Latest report

**[Preliminary Build-Level Performance Report: Coroq FPS First vs. Suspect Classic FPS Mode On](reports/2026-12-29-coroq-suspect-classic/README.md)**

The December 29, 2026 report documents:
- Coroq 1.5.1 using its built-in six-zone benchmark.
- Suspect Classic 3.1.0 using its in-game 60-second F10 benchmark, with FPS Mode On.
- All three recorded Suspect runs, the Coroq zone breakdown, supplementary Coroq DLSS Balanced + FG 2x runs, CSV data, and charts.

**Important:** Coroq and Suspect used different benchmark methods, durations, and scenes. The results are descriptive observations, not a strict A/B test and not proof of a universal performance winner.

## Test system

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 7 2700X |
| GPU | MSI GeForce RTX 2070 SUPER Gaming X, 8 GB |
| RAM | 16 GB DDR4-3200 (2×8 GB), dual-channel |
| Motherboard | ASUS PRIME B450-PLUS |
| CPU cooler | Noctua NH-U9S |
| Storage | NVMe SSD |
| Operating system | Windows 10 22H2 |
| NVIDIA driver in the latest report | 621.47 |

These results describe one system and should not be generalized to all RTX 2070 SUPER PCs or other hardware.

## Project scope

The test programme covers community Recomp implementations and launcher forks, including:
- Coroq
- Suspect (Classic and Native, where the relevant feature exists)
- Vodka Continued
- Larp More Better (LMB)

Other projects may be added when a build is sufficiently stable and relevant to the test hardware.

## Benchmark methodology

Where practical, tests use the same hardware, operating system, output resolution, upscaler mode, graphics settings, and driver. Shader preparation and initial loading are allowed to finish before measurements.

When different projects provide different built-in benchmark tools, their results are documented separately. Differences in scene, route, duration, frame-time calculation, exclusions, and instrumentation are explicitly noted.

Real rendered FPS and Frame Generation output FPS are always reported separately. A generated output rate must not be presented as the underlying rendering rate.

## Metrics

Metrics are collected where each benchmark exposes them:
- Average rendered FPS and generated/output FPS
- 1% Low and 0.1% Low
- P95/P99 frame time and longest frame
- Hitches and freezes
- GPU and CPU utilisation, including busiest-thread data where available
- RAM and VRAM use

## Existing historical data

[CLASSIC_BENCHMARKS.md](CLASSIC_BENCHMARKS.md) preserves an earlier Suspect Classic 3.0.0 / Vodka Continued snapshot from December 28, 2026. It is historical and should not be merged with the December 29, 2026 report, which tests different builds, settings, and benchmark methods.

## Transparency

All conclusions are limited to the exact builds, hardware, driver, settings, and benchmark conditions recorded. The project does not use developer marketing claims or advertised performance figures as benchmark evidence.

Screenshots and raw result files will be added when available and suitable for redistribution. No universal ranking is claimed.

**Last updated:** December 29, 2026
