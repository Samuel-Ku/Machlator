# CyPort / POCO fork additions (branch `cyport-poco`)

Fork of [K1rAQu/Machlator](https://github.com/K1rAQu/Machlator) at `0.6.3` (`e1c3c69`, versionCode 504) under
`Samuel-Ku/Machlator`, for the POCO F8 Ultra (Snapdragon 8 Elite Gen 5) Cyberpunk 2077 / CyPort-Android work.
The upstream runtime already carries the Machlator improvements that CyPort-Android 0.1.466 had only backported:
probe_skip / ao_tile, helper texel reads, FSR 3.1 / FSR 4 Lite, sparse heaps, PSO pipeline waits, kept buffer memory and
the newer profiles/game-runner split. This fork adds the CyPort/owner pieces that upstream does not have.

## Added here (first integration slice)

- **RED4ext mod-stack autoload** (`runtime/game/game_runner.cpp`): after the main executable is patched and
  `profile->image_ready()` ran, `<game_root>/red4ext/RED4ext.dylib` is loaded when present with deferred initializers
  (`run_all_initializers()`), so TweakXL / ArchiveXL / Codeware and their plugins receive the normal image hooks. Missing
  or failed RED4ext never blocks a vanilla start; both cases are logged. This is the owner-mod stack from
  `study/axl-port/Red4extLoad.patch` forward-ported to the current `game_runner`/profile lifecycle.
- **dlsym C++/C export lookup** (`runtime/loader/dyld_compat.cpp`): exact symbol name first, then the one-underscore
  Mach-O nlist spelling (`DlsymCxxFix.patch`), so plugins calling dlsym with either `malloc` or `_ZN...` resolve.
- **CFStringFind** (`runtime/frameworks/frameworks_ext.cpp`): UTF-16 first-match shim with optional case-insensitive
  compare used by RED4ext/plugin CF code. Upstream already provides the other RED4ext prerequisites (dyld image API,
  `RTLD_MAIN_ONLY`, `darwin_dladdr`, CFBundle/NotificationCenter shims and the libc++ stream/string symbols).
- **Kept dedicated image memory** (`runtime/graphics/vulkan/gpu_allocator.{hpp,cpp}`, `vk_context.{hpp,cpp}`): PR #143's
  dedicated image allocation cache we built for CyPort — released image memory is kept (cap 192 / 448 MiB, pieces up to
  48 MiB, 60 s expiry) and reused by the next image of about the size. Upstream already keeps large *buffer* memory.
- **DualShock 4 / DualSense RGB LED off** (`android-app/src/main/cpp/jni_bridge.cpp`): the background thread from
  CyPort's `LedOff.patch` uses `InputManager`/`LightsManager` to keep `LIGHT_TYPE_INPUT` RGB lights at `0xFF000000`
  for the session (500 ms poll catches a controller connected after start). No launcher setting or extra permission.

## CyPort-Android work to bring over next

These exist in the CyPort-Android / POCO tree and are absent or different upstream; keep them in this fork behind
build/test gates before touching the owner build:

1. **POCO launcher and package** — `com.cyport.android` / `com.cyport.android.test`, shared `cyport_data` saves,
   curated 720p/60 fps profile, game-file check, simple Graphics/System/Debug/Logs pages, Ukrainian/English UI.
2. **CyPort driver-store UI/import** — upstream already ships `vk_driver_loader.cpp`, `gpu_turbo.cpp` (KGS L), and
   Turnip options; bring CyPort's Turnip Gen8/A8xx ZIP import, per-game driver selection UI and safe fallback settings.
3. **CyPort POCO thermal/cadence controls** — bring `thermal_governor`, 60 fps pacing/display-cadence diagnostics and
   owner-facing GPU Turbo/phase settings that upstream does not expose yet.
4. **NPU FSR 4 Lite pipeline** — `runtime/graphics/npu`, `runtime/graphics/metal/{npu_pass,fsr4_pipeline,gpu_upscale}`,
   shaders (`fsr4_*`, `npu_*`, `gpu_*`) and the QAIRT NPU daemon/weights tools; guard with no-NPU fallback.
5. **CP2077 POCO profile additions** — mobile profile / memory budget defaults and `CYPORT_PROBE_SKIP` / `CYPORT_AO_TILE`
   environment aliases; keep the upstream profile and add these as explicit launcher switches.
6. **Mod stack and owner data gates** — RED4ext/TweakXL/ArchiveXL/Codeware staged stack, adult-mod archive manifest
   (`cymod/manifest.json`), owner build 0.1.465 rollback hash and cp465_route_lab-only tests; no save data in git.
7. **Measurement harness** — ABBA/lab runner, Perfetto capture bounds and POCO thermal/battery gates used by the CyPort
   acceptance work.

## Build / test notes

- Upstream build: `python3 tools/zink_libs.py` once (downloads Mesa Zink release), then
  `python3 tools/build_apk.py --no-download --accept-licenses`. `--native-only --no-download` checks the native runtime
  without the APK payload.
- Owner's verified phone build remains CyPort-Android **0.1.465-bringup** (`/tmp/owner-base-46b70bb9.apk` for the test
  package, `/home/stealth/src/CyPort-oryon/work/CyPort-Android-465.apk` for the main package). Do not replace it with a
  fork build until RED4ext/plugins and owner saves are verified in `cp465_route_lab`.
