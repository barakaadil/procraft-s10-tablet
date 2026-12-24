# ProCraft – Samsung Galaxy Tab S10 Ultra Optimization (Corrected)

## Critical Corrections (based on technical audit)

### 1. Wrong GPU target — FIXED
**Original mistake:** Optimized for Adreno 750 (Snapdragon).  
**Actual hardware:** Galaxy Tab S10 Ultra uses **MediaTek Dimensity 9300+** with **ARM Immortalis-G720 MC12** GPU.

**Fix:** Detection now targets Immortalis-G720 / Mali-G720 (and retains Adreno 750+ for other devices).

### 2. `panic = "abort"` — REMOVED
**Original mistake:** Set `panic = "abort"` in release profile.  
**Problem:** ProCraft uses `std::panic::catch_unwind` in `crates/gpu/src/lib.rs` to recover from GPU device-loss panics. `panic = "abort"` disables that recovery and can terminate the app, risking unsaved artwork.

**Fix:** Removed. Release profile now keeps default unwind behavior.

## Remaining Optimizations (safe)

### High-end GPU work batching (`crates/gpu/src/canvas.rs`)
- `is_high_end_gpu()` detects Immortalis-G720 and high-end Adreno.
- On those GPUs, `work_at_once` is doubled (64 MB → 128 MB).
- Paced limit is also raised (`WORK_AT_ONCE / 8` instead of `/16`).
- `PROCRAFT_GPU_PROFILE=a|b|c` selects the brief's A/B/C profiles (80/5, 96/6, 128/8) for on-device measurement; unset means C. The chosen limits are logged (`a high-end GPU: work …M a piece, paced …M`) so a shared log confirms the path.
- Lower-end devices keep original limits.

### Release profile (`Cargo.toml`)
- `codegen-units = 1` (better optimization)
- No `strip = true`: it strips the UniFFI metadata `uniffiBindgen` reads from `libprocraft_core.so` and breaks the Android build (found in CI, 2026-12-24)
- `lto = "thin"` (unchanged)
- **No** `panic = "abort"`

### High-RAM layer residency (`CanvasViewModel.kt`)
- Devices with ≥ 12 GB RAM use `totalMem / 3` for resident textures (was `/ 4`).
- Note: This is still a fixed ratio; a fully adaptive approach based on available memory would be better (see audit).

## What Was Intentionally Not Changed
- Pipeline cache (already sophisticated)
- History packing
- Backend selection (Vulkan preferred, OpenGL ES fallback)
- Stroke generation path

## Building
```bash
cd android
./gradlew :app:assembleRelease -Pprocraft.abis=arm64-v8a
```

## Audit Reference
The technical audit correctly identified both critical errors. This revision addresses them.
