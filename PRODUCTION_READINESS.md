# ProCraft S10 Ultra — Production Readiness Notes

## Status
Production-candidate for further device testing. Not a final release until measured on the physical Tab S10 Ultra.

## Changes from upstream (safe, gated)

1. **Immortalis-G720 detection** (`crates/gpu/src/canvas.rs`)
   - Vulkan-only. OpenGL ES stays conservative.
   - Explicit Adreno 750/760/830/840 list (no broad matching).
   - Stored `high_end` flag so pacing changes do not lose the capability.
   - Doubled work batch (64→128 MB) and raised paced limit on high-end Vulkan GPUs.

2. **Release profile** (`Cargo.toml`)
   - `codegen-units = 1`, `strip = true`.
   - No `panic = "abort"` (preserves catch_unwind recovery).

3. **Resident budget** (`CanvasViewModel.kt`)
   - 11 GiB threshold (catches advertised 12 GB tablets).
   - Prefers available memory when known, with 512 MB floor.

## Existing upstream systems left intact
- Memory ceiling (crash-history adaptive)
- Pipeline cache with driver-quirk handling
- Stroke/tip pacing
- Layer parking
- Device-loss recovery

## Before shipping
- Measure wet brush, smudge, and long-stroke latency on the actual Tab S10 Ultra (Help → Share log).
- Confirm 120 Hz is maintained while drawing.
- Verify the high-end path activates (log the adapter name).
