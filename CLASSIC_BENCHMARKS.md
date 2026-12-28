# Classic Engine — Performance Benchmarks

This document contains performance measurements collected on the test system described in the main README.

## Test Hardware

- CPU: AMD Ryzen 7 2700X
- GPU: MSI GeForce RTX 2070 SUPER Gaming X 8GB
- RAM: 16GB DDR4-3200
- OS: Windows 10 22H2

## Benchmark Results

| Metric | Suspect Classic | Vodka Continued 1.1.3 Stable |
|---|---:|---:|
| Resolution | 2560×1440 | 2560×1440 |
| Upscaling | DLSS Balanced | DLSS Balanced |
| Frame Generation | 2× | 2× |
| Average real FPS | 25–26 | 23 |
| Generated FPS | 51–54 | 45 |
| 1% Low | 22 | 14 |
| 0.1% Low | 20–22 | 11 |
| P99 Frametime | 43.7–44.4 ms | 43.9 ms |
| VRAM Usage | 5.6–6.1 GB | 6.1 GB |

## Engine-Specific Settings

### Suspect Classic

- Engine: Suspect Classic 3.0.0
- FPS Mode: **ON**
- Graphics preset: Series S
- Ray Tracing: OFF
- Textures: Full
- Draw Distance Scale: 60%
- Crowd Density: 40%
- Traffic Density: 40%
- View Distance: 75%
- Object Distance: 0.75

### Vodka Continued

- Version: 1.1.3 Stable
- Renderer: Normal
- Graphics preset: Series S
- Upscaling: DLSS Balanced
- Frame Generation: 2×
- Draw Distance Scale: 60%
- Crowd Density: 40%
- Traffic Density: 40%
- View Distance: 75%
- Object Distance: 0.75
- Ray Tracing: No separate launcher option available

The distance and density settings listed above were the same in both tests. Vodka's launcher does not expose a separate Ray Tracing toggle.

## Preliminary Observations

In the available benchmark runs, Suspect Classic demonstrated higher real and generated FPS, as well as better 1% and 0.1% low results.

However, these results should be treated as preliminary because scene conditions and benchmark runs were not fully synchronized.

FPS Mode was enabled in Suspect Classic and is therefore explicitly documented as part of its test configuration.

The results do not establish a universal performance ranking between the projects.

## Benchmark Limitations

- Traffic density and weather may vary between runs.
- Results can depend on the exact scene and camera movement.
- Different engine implementations may use different rendering paths.
- Frame Generation output is not equivalent to real rendering FPS.

Further repeated tests under identical conditions are needed for a definitive comparison.
