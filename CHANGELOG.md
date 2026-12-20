# Changelog

## Unreleased (2026-12-20): performance

CPU-side work only; no change to what is drawn. Not measured on a console yet, so each item is an A/B candidate.

Verified: both edited translation units type-check on the host with the real `deko3d.h` (v0.5.0, the version the
backend targets) and the real fmt/xxHash/spdlog/tomlplusplus — `g++ -fsyntax-only -std=c++23` of
`sdk/src/x360/deko/geometria.cpp`, and of `app/src/deko/fc3dk_gpu.cpp` with `-DFC3DK_DEKO3D=1
-DFC3DK_DEPURACION=0`. That is a type check only (no code generation, no link, no run), on GCC 12 instead of the
devkitA64 compiler. See the PR for what a full NRO build still needs.

- **The vblank thread stopped waking up 1000 times a second** (`fc3_dk_vblank_sleep_exact`, new, on by default,
  `app/src/deko/fc3dk_gpu.cpp`). It used to sleep in 1 ms steps and fire the vblank from the step it landed on, so it
  woke the console ~1000 times a second and delivered every vblank up to 1 ms late. It now sleeps until the exact next
  vblank. The thread runs above the guest threads (0x2C against their 0x3B), so those wake-ups were preempting the
  game. Same fix as the native renderer's `fc3_vblank_sleep_exact`. `false` restores the 1 ms steps.
- **The ring thread backs off while the game has nothing to draw** (`app/src/deko/fc3dk_gpu.cpp`). Its wait for new
  commands had a flat 4 ms timeout, so it woke ~250 times a second while the console was idle; it also runs above the
  guest threads. The timeout now doubles (4 ms to 64 ms) while there is nothing new and returns to 4 ms on the next
  batch. The game signals every `CP_RB_WPTR` it writes, so this only affects the idle path.
- **The geometry store's table is bounded** (`kMaxEntradas`, 65536, `sdk/include/rex/x360/deko/geometria.h`). It held one
  entry per distinct range ever seen and grew for the whole session, so lookups walked a longer chain of nodes and the
  sweep that drops one-off ranges walked all of it. Past the bound a range is not remembered and goes to the ring as a
  first sighting, exactly as before the store existed.
- **The geometry sweep stays on its 128-frame cadence, but its cost is now bounded**: `Barrer` walks the whole table and
  clears the 8192-entry direct-mapped cache in front of it, and both grew with every range the game had ever touched.
  They are capped at `kMaxEntradas` (65536) from now on.
- **`Desalojar` reuses its candidate vector** instead of allocating and freeing one per call, on every admission that
  finds no room in the store.
- **`fc3_gpu_boost = true` in the shipped `fc3.toml`** (was `false`). The player's file overrode the build's own default
  and left the handheld GPU at the 307.2 MHz stock clock instead of the official 460.8 MHz profile the port asks for
  (`app/src/cpu/fc3_gpu_boost.cpp`). With sys-clk/Horizon OC the override wins either way; without one this is +50 % GPU.
- **`app/fc3_switch.toml` added**: `app/CMakeLists.txt` reads it (`file(READ)`, a fatal error when it is missing) and
  `src/fc3_app.h` writes it next to the NRO as the player's default `fc3.toml`. It was absent, so the Switch build could
  not be configured from a fresh checkout.

## v1.2 (2026-12-01)

- **Performance:** new `fc3_dk_frame_batch` (on in the release TOML) skips repeated ring-thread preparation for draws
  that reuse the previous draw's vertex layout and material: the manual vertex-fetch table is built once per layout,
  identical buffer bindings are not re-issued, and runs of shader/fetch constants are written in one loop.
- Measured: no regression in the owner's play test on a Switch; it may smooth FPS drops in static scenes (villages,
  interiors). The FPS/CPU gain has not been measured. Set `fc3_dk_frame_batch = false` to get the old path.
- Diagnostic: `fc3_dk_frame_family_period = N` logs the four costliest VS/PS pairs every N frames (0 = off).
- Includes all fixes of v1.1 (same shader library).

## v1.1 (2026-12-01)

Everything listed under v1.0.1 below (that version was never released separately), plus:

- **White screen when surfacing from water.** When the camera crosses the water surface, the above-water part of the
  picture turned white for 1-2 seconds. The cause is the surfacing haze (pixel shader 1319). It reads the water level
  from constant c72.x, and in about half of the frames that value arrives as garbage (about 0, sometimes NaN, seen in
  5 of 9 captured frames). Then its exponential fog term overflows. `fc3_dk_niebla_agua_c72 = true` (new, `dibujos.cpp`,
  PS 1319 only): when c72.x is not a number or more than 16 units away from the camera height, the last valid water
  level is used instead. In frames with a valid value nothing changes. HACK: where the garbage comes from (the game or
  the port) was not investigated; this spot is marked KNOWN SUSPECT for similar water and fog symptoms. Tested on a
  Switch on 1 December 2026: the white screen is gone and the haze is kept.
- **Known, not fully fixed:** small white specks can still appear at the water line when surfacing.

## v1.0.1 (2026-12-01, not released separately)

Fixes for caves. Status of each item is stated as tested on a Switch or not.

- **Cave water and the first-person weapon in caves.** The shader library `fc3dk_shaders.dslib` of 1.0.1 is the
  1.0.0 library plus 20 exact-match entries for vertex shaders 1.0.0 skipped (library "R5", SHA-256 `e241ae00…`).
  Tested on a Switch on 24 November 2026: cave water and weapon drawn, no texture flicker in the doctor's house
  cutscene. The library is built from the game's own shaders and is shipped only in the release package.
- **Black left (tattooed) hand in caves.** `fc3_dk_resueltas_prioridad = true` (new, `destinos.cpp`). The hand's
  material shader multiplies its colour by a small resolved texture (256x512) that the game resolves once and samples
  later. The resolve budget evicted it, after which it was read from guest memory, where resolves are not written
  back: zeros, a black hand. The same mechanism as the black arm of the opening cutscene (fixed in 1.0.0 by
  `fc3_dk_resueltas_fijas_kb`, which only covered it while all small resolves fitted in 64 MiB). Now sampling counts
  as use, and over that cap small resolves are evicted last. HACK: the faithful fix is to write evicted resolves back
  to guest memory. Tested on a Switch on 1 December 2026 (NRO 2e690507 + library e241ae00): hand normal in the
  cave, cave water and weapon drawn.
- `fc3_dk_sin_estencil_ps`: IDs 1288 and 2508 dropped, the list that was live when R5 was tested on the Switch. 1288 is a
  vertex shader's ID in every library, so this pixel-shader list never matched it. 2508 was dropped together with it
  in the tested settings; whether it is occupied in R5 was not re-checked.

Known open issues: distant black spots (impostor cards).
