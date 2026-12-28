# GTA VI Recomp — Community Performance Benchmarks

Independent performance testing of community-developed GTA VI Recomp projects and launcher forks on real-world PC hardware.

The goal of this project is to provide reproducible benchmark data, compare different engine implementations, and help developers and users understand performance, stability, memory usage, and hardware limitations.

**All results are based on actual testing. No estimated or fabricated benchmark figures are included.**

## Test System

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 7 2700X |
| GPU | MSI GeForce RTX 2070 SUPER Gaming X 8GB |
| RAM | 16GB DDR4-3200 (2×8GB) |
| Motherboard | ASUS PRIME B450-PLUS |
| CPU Cooler | Noctua NH-U9S |
| Storage | NVMe SSD |
| Operating System | Windows 10 22H2 |
| Power Supply | Thermalright TP-1000 |

## Project Scope

This project focuses on performance testing and comparison of community Recomp implementations and launcher forks.

The planned comparison includes:

- Suspect
- Larp More Better (LMB)
- Vodka Continued

Both Native and Classic rendering implementations will be evaluated where supported.

The project does not assume that different engines or rendering backends are directly equivalent. Their configurations and limitations will be documented separately.

## Benchmark Methodology

To make comparisons as consistent as possible, tests will follow a common procedure:

- Use the same hardware and operating system.
- Keep resolution and upscaling settings consistent when comparing equivalent rendering modes.
- Use the same benchmark scene and route wherever possible.
- Allow shader compilation and initial loading to finish before measurements.
- Record benchmark results over a consistent measurement period.
- Repeat tests when necessary to account for variations in traffic, weather, and scene complexity.

## Metrics

The following metrics will be collected where available:

| Metric | Description |
|---|---|
| Average FPS | Average real rendering performance |
| Generated FPS | Displayed FPS with Frame Generation |
| 1% Low | Performance during slower frames |
| 0.1% Low | Performance during the slowest frames |
| P99 Frametime | 99th percentile frame time |
| Worst Frame | Longest recorded frame time |
| Stutters / Hitches | Observed interruptions during testing |
| GPU Usage | GPU utilization |
| VRAM Usage | Video memory consumption |
| RAM Usage | System memory consumption |
| CPU Usage | Overall and busiest-thread utilization |

Real FPS and Frame Generation output will always be reported separately.

## Benchmark Results

Results will be added after the corresponding tests are completed and reviewed.

Planned sections:

1. Native Engine Comparison
2. Classic Engine Comparison
3. Frame Generation Comparison
4. Memory Usage and Stability
5. Overall Findings

No final ranking will be published until comparable tests have been completed.

## Transparency

This is an independent community benchmark project.

Results represent the tested hardware, software versions, settings, and test conditions. They should not be interpreted as universal performance figures for every system.

Screenshots, configuration details, benchmark logs, and version information will be included where available.

**Last updated:** December 28, 2026
