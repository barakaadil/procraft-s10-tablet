# ProCraft S10 Ultra — Optimization Roadmap Status

Based on the Complete Developer Optimization Brief.  
Target: Samsung Galaxy Tab S10 Ultra (Dimensity 9300+, Immortalis-G720 MC12, 120 Hz, 12–16 GB, S Pen)

## Phase 1 — Stability and regression testing
| Item | Status | Notes |
|------|--------|-------|
| Immortalis-G720 detection | Done | Vulkan-gated, precise model matching |
| Adreno classification | Done | Explicit 750/760/830/840 only |
| Panic recovery preserved | Done | `panic = "abort"` removed |
| Pacing state bug | Done | Stored `high_end` flag |
| RAM threshold | Done | 11 GiB + available-memory preference |
| Dedicated regression tests | Partial (Lucy, 2026-12-24) | GPU classification + profile tests added in canvas.rs; logic mirror verified, cargo test pending CI/device |
| Device-loss recovery tests | Not done | Existing upstream coverage remains |

## Phase 2 — GPU and S Pen responsiveness
| Item | Status | Notes |
|------|--------|-------|
| High-end work batch (128 MB) | Done | Experimental; needs measurement |
| Paced limit raised | Done | `/8` instead of `/16` on high-end |
| Adaptive workload profiles (80/96/128 MB) | Partial | `PROCRAFT_GPU_PROFILE=a|b|c` selects A/B/C (default C), chosen limits logged; device measurement pending |
| S Pen prioritization | Not done | Existing predictive/unbuffered systems left intact |
| 120 Hz stroke priority | Not done | Frame loop already refresh-aware |
| Shader profiling on Immortalis | Not done | Requires device |

## Phase 3 — Memory and large canvas
| Item | Status | Notes |
|------|--------|-------|
| Available-memory preference | Done | With 512 MB floor |
| Crash-history ceiling | Untouched | Upstream system preserved |
| Adaptive runtime policy | Not done | Currently set at init |
| Large canvas tiled path | Not done | Upstream has copies for weak GPUs |
| Predictive layer loading | Not done | — |

## Phase 4 — Interface and background
| Item | Status | Notes |
|------|--------|-------|
| Compose recomposition | Not done | Requires profiling |
| Thumbnail deferral during stroke | Not done | — |
| Reduced-effects option | Not done | — |

## Phase 5 — Performance modes and diagnostics
| Item | Status | Notes |
|------|--------|-------|
| Efficiency / Balanced / Ultra modes | Not done | Infrastructure ready for addition |
| Performance overlay | Not done | Existing logging can be extended |
| Thermal connection | Not done | `DeviceWatch` already reports thermal |

## Phase 6 — Physical device validation
| Item | Status | Notes |
|------|--------|-------|
| Wet brush / smudge latency | Not done | Requires Tab S10 Ultra |
| 120 Hz confirmation | Not done | — |
| 30/60 min thermal session | Not done | — |
| Upstream vs optimized comparison | Not done | — |

## Current production candidate
- Safe, gated changes only
- Immortalis-G720 path activates on Vulkan
- Recovery mechanisms intact
- Ready for device measurement
- Not final until benchmarked on the tablet

## Next recommended actions (in order)
1. Build ARM64 APK and install on Tab S10 Ultra
2. Confirm adapter name and high-end path in log
3. Measure wet/smudge/long-stroke latency (Help → Share log)
4. Adjust `HighEndProfile` values based on results
5. Add performance mode settings if measurements justify
6. Connect thermal status to batch size reduction
