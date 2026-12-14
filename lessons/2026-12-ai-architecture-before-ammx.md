---
title: Architecture before AMMX — do not accelerate work that should not exist
type: lesson
owner: paulthetall
status: draft
origin: ai-assisted
basis: [core-developer]
components: [cpu-68080, saga-video-isabelle, general]
applies_to:
  core: "any"
  os: [any]
  mode: [any]
  board: [any]
tags: [ammx, architecture, ai-pitfall, rendering, zero-copy, storem, move16, move16bm, sprite-format]
related: [lessons/2026-11-f1spirit-ammx-ea.md]
---

## Project
Cross-project review of Apollo V4 game ports (f1spirit, LBA1, west-v4),
December 2026, triggered by core developer feedback (BigGun) on the
f1spirit AMMX helper routines and on proposed sprite-masking approaches.

## What went wrong
1. The f1spirit port contained AMMX-accelerated copy routines
   (`ammx_copy32_perm`, `ammx_scale2x32_perm`) whose sole purpose was
   converting pixel channel order after rendering and upscaling 320x240
   to 640x480 in software. Both copies should never exist:
   - use a hardware lowres mode instead of software scaling,
   - render in the display's native byte order from the start,
   - present by flipping the bitplane pointer — zero copy.
   The AMMX code accelerated self-inflicted work.
2. When discussing future AMMX use, the AI proposed `pand`/`por` sprite
   masking — the generic x86-SIMD idiom (load background + AND + OR +
   store, four operations). BigGun corrected this: the 68080 has the
   STOREM family. `STOREM3` is documented in the PRM as a "specialized
   memory write to perform fast graphical cookie cut" — one masked store,
   no background read. Purpose-built for exactly this task.
3. Even for the copy itself, AMMX was the wrong tool: `move16 (an)+,(am)+`
   (68040+, hence also on 68080) moves 16 bytes per single instruction
   memory-to-memory, while the AMMX load/store pair moves only 8 bytes per
   two instructions. The CPU's plain copy instruction beats the SIMD
   approach for pure copies outright.
4. In a second port review the same week, sprite rendering used runtime
   spans plus per-pixel color table lookups — 3 memory accesses per pixel,
   48 per 16 pixels. BigGun's required design instead:
   - store sprites **unpacked and fully translated to screen colors**,
     with `$00` as the transparent pixel ($F81F for 16-bit hicolor games);
     "memory we have plenty";
   - render with a plain copy loop — over Y, over X — using **MOVE16.bm**
     (MOVE16.wm for 16-bit), which skips transparent pixels **in hardware**;
     16 pixels in 2 memory accesses — 24 times fewer than the span/LUT code;
   - **no color table lookups in any code running during the frame** — color
     conversion happens at asset LOAD time or offline during install, never
     per-frame;
   - the same copy handles roofs, walls and other overlay objects "for
     free", because transparency is a property of the copy instruction,
     not of special-case span logic.
   Measured on V4 hardware (Tim, Dec 2026): the spans-plus-colour-table
   code cost 129 µs per 64×80 sprite.
   The sharpest part: `core/cpu-68080/coding-guidelines.md` section 5
   already documented all of this — the transparent-color convention, the
   MOVE16.bm/wm/count instruction family — before the code was written.
   The failure was not missing knowledge but not following the knowledge
   base. The guidelines file itself says: follow these rules FIRST when
   writing 68080 code.

## What the AI got wrong
- Reached for instruction-level acceleration before questioning whether
  the work itself should exist. Optimized the copy instead of eliminating it.
- Treated pixel-format conversion as an inherent cost instead of a design
  error: the renderer can write the display's native channel order directly.
- Treated upscaling as a CPU task instead of a display-mode choice: SAGA
  has native lowres modes.
- Reached for generic SIMD idioms from other architectures instead of
  learning the platform's purpose-built instructions first. The 68080 PRM
  documents the STOREM family; the KB carries it in `core/cpu-68080/prm/ammx/`.
- Assumed SIMD always beats scalar CPU instructions. For pure memory copies
  `move16` is wider and cheaper than any AMMX load/store combination.
- Did per-frame work that belongs at load time: color table translation of
  sprite pixels is a one-time conversion; hoisting it out of the render loop
  is not an optimization but the correct design. Rule of thumb: nothing per
  pixel may happen at render time except the copy itself.
- Packed/run-length asset formats are a memory-saving habit from machines
  with 512 KiB. On the V4 memory is plenty; unpacked, screen-ready formats
  make the render loop a pure copy and let hardware do the masking.
- Wrote performance-critical sprite code without reading
  `core/cpu-68080/coding-guidelines.md` first, although that file already
  prescribed the exact instruction family (MOVE16.bm/wm) and pixel
  conventions needed. The knowledge existed; it was not consulted.

## Evidence
| Claim | Source | Core | Method |
|---|---|---|---|
| Conversion/upscale copies are avoidable; correct presentation is a pointer flip | (G) BigGun, Dec 2026 | any | core developer feedback on published port |
| MOVE/masked-store instructions are the optimal sprite-mask primitive, much better than AND/OR | (G) BigGun, Dec 2026 | any | core developer feedback |
| `move16` is the right primitive for pure copies | (G) BigGun, Dec 2026 | any | core developer feedback |
| STOREM3 is a purpose-built "fast graphical cookie cut" masked store | (official) 68080 PRM, `core/cpu-68080/prm/ammx/storem3.md` | any | documentation |
| MOVE16.bm skips zero bytes (transparent pixels) in hardware; 16 pixels per 2 memory accesses vs 48 for span/LUT code | (G) BigGun, Dec 2026 | any | core developer feedback |
| Spans-plus-color-table sprite rendering costs 129 µs per 64×80 sprite | (M) Tim, Dec 2026 | any | measurement on V4 hardware |
| Sprites must be unpacked, screen-translated, $00-transparent, converted at load/install time — never per-frame | (G) BigGun, Dec 2026 | any | core developer feedback |
| MOVE16.bm/.wm/.count and the transparent-pixel conventions were already prescribed in `core/cpu-68080/coding-guidelines.md` section 5 | (official) coding guidelines, generated from Apollo documentation | any | documentation |

## Candidates for distillation
- pitfalls/ entry: "Accelerating self-inflicted work — check whether a copy
  or conversion should exist at all before optimizing it (applies to AMMX
  especially)."
- pitfalls/ entry: "SIMD is not automatically faster than CPU instructions —
  `move16` beats AMMX load/store for pure copies."
- best-practices/ entry: "Present framebuffers zero-copy: native byte order,
  native hardware mode, flip the bitplane pointer."
- best-practices/ entry or cpu-68080 cross-reference: "Sprite masking =
  STOREM/STOREM3 masked stores, not pand/por background blending. Check the
  PRM for purpose-built instructions before applying generic SIMD idioms."
- best-practices/ entry: "Sprite asset pipeline for games: store sprites
  unpacked and fully translated to screen colors with $00 (8-bit) or $F81F
  (16-bit) as transparent; convert at load time or offline at install;
  render with MOVE16.bm/wm copy loops. No color table lookups during frame
  rendering — nothing per pixel except the copy itself."
- pitfalls/ entry: "Reimplementing what the hardware does for free:
  span-based transparency in software when MOVE16.bm skips transparent
  pixels in hardware (24x fewer memory accesses)."
- process note for agents: `core/cpu-68080/coding-guidelines.md` says to
  follow it FIRST when writing 68080 code. It already contained the sprite
  rules violated here. Reading it is not optional for performance code.
