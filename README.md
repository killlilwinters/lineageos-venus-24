# LineageOS 24.0 (Android 17) for Xiaomi Mi 11 (`venus`) — LLM-Assisted Fork

> **Disclosure:** This is an **LLM-assisted** build configuration and patch stack for **LineageOS 24.0 (Android 17)** on the **Xiaomi Mi 11 (`venus`)**. All custom patches authored in these forks are tagged with `Assisted-by: LLM`, and upstream/community cherry-picks retain their original authors and commit metadata.
>
> **Goal:** Fix longstanding daily-driver audio, auto-brightness, and Wi-Fi 6 bugs on `venus` cleanly at the source level, validate them on real hardware, and contribute proven fixes upstream to official LineageOS where appropriate.

---

<a id="included-fixes"></a>
## Included Fixes Since Official LineageOS 23.2 (`20261125`)

**Baseline:** the latest official LineageOS build for `venus` when this fork's first build was made: **LineageOS 23.2 (Android 16), official nightly `lineage-23.2-20261125-nightly-venus-signed.zip`** ([download.lineageos.org/devices/venus](https://download.lineageos.org/devices/venus/builds)).

This fork builds on the LineageOS team's work. It builds LineageOS 24.0 (Android 17) from source for `venus` and adds the fixes below on top of what that official build provides.

| Issue / Area | Problem | Fix & Commit(s) | AI Models | Status |
| :--- | :--- | :--- | :--- | :--- |
| **VoIP Call Clicking Loop** (LineageOS #114) | Incoming notifications or secondary sounds during an active VoIP call cause a repetitive open/close clicking loop because `voip_rx` holds `AUDIO_OUTPUT_FLAG_DIRECT` (exclusive `DirectOutputThread`). | Drop `AUDIO_OUTPUT_FLAG_DIRECT` from `voip_rx` in both `audio_policy_configuration.xml` and `audio_io_policy.conf` (keeps `AUDIO_OUTPUT_FLAG_VOIP_RX`, `app_type 69946`, and `echo-reference-voip` with zero ADSP errors).<br>• [`android_device_xiaomi_sm8350-common@cef99a5`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common/commit/cef99a56ed5c540b655b88b8d3b1913c83c07bd8) | Implemented: Gemini 4 Neon<br>Reviewed: Claude Opus 5.5, Gemini 4 Argon | Built & running on `venus` (LOS 24.0 / Android 17) |
| **Auto-Brightness Drift / Failure** (LineageOS #115) | Stock `citsensorservice@1.1` breaks or stalls panel backlight / refresh-rate compensation to the SSC under-display ambient light sensor. | Cherry-pick Arian's open-source `sensor-notifier` replacement (already `Assisted-by: LLM`) and drop the obsolete `citsensorservice` & `libmisight` blobs from vendor.<br>• [`android_device_xiaomi_sm8350-common@ca16f66`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common/commit/ca16f661a6a9e3992b077132c693cbe21b40bfeb)<br>• [`proprietary_vendor_xiaomi_sm8350-common@8188833`](https://github.com/killlilwinters/proprietary_vendor_xiaomi_sm8350-common/commit/81888333e5ac65810b3bfad0d60c490ff9da25af) | Applied: Gemini 4 Neon (upstream code by Arian)<br>Reviewed: none recorded | Built & running on `venus` (LOS 24.0 / Android 17) |
| **Microphone 93.75 Hz Buzzing** (LineageOS #116) | The top stereo speaker (`+18 dB RCV AMP PCM Gain`) shares hardware with the Elliptic Labs ultrasonic proximity emitter (`93.75 Hz` frame rate), leaking an audible buzz into the microphones whenever loudspeaker + proximity run concurrently. | Suspend ultrasound from the kernel instead of `mixer_paths`: the Elliptic engine suspend state becomes the OR of the audio HAL's `Ultrasound Suspend` and a new speaker request driven by the `cs35l41` `RCV AMP PCM Gain` control (ramp down + suspend *before* the gain goes up, resume *after* it returns to `0`). Gated by a `xiaomi,ultrasound-suspend-on-gain` DT property on the venus RCV amp only. Replaces the earlier `mixer_paths` fix, which left proximity frozen after ultrasound start and caused a crack before short loudspeaker sounds.<br>• [`android_kernel_xiaomi_sm8350@62743d7`](https://github.com/killlilwinters/android_kernel_xiaomi_sm8350/commit/62743d767d0bea49f4aad3ae041befb40ab049a8)<br>• Reverts: [`proprietary_vendor_xiaomi_venus@8063f52`](https://github.com/killlilwinters/proprietary_vendor_xiaomi_venus/commit/8063f527a4b0c198ba4ef33a58a8528a01e2836e), [`android_device_xiaomi_venus@8869ce0`](https://github.com/killlilwinters/android_device_xiaomi_venus/commit/8869ce00ef27d20425c6dd16ae89b1f45d992a55) | Kernel fix: Claude Opus 5.5<br>Reviewed: Claude Opus 5.5 (separate session), Claude Sonnet 5.5<br>Earlier `mixer_paths` fix: Gemini 4 Neon, researched by Gemini 4 Hydrogen, reviewed by Claude Opus 5.5 & Gemini 4 Argon | Built & running on `venus` (LOS 24.0 / Android 17, `20261128`) |
| **Wi-Fi 6 Downgrade to Wi-Fi 5** (LineageOS #117) | Qualcomm's 2020 regulatory DB (`reg_db.c`) and Xiaomi's QCA6490 `regdb_xiaomi.bin` firmware hardcode `REGULATORY_PHYMODE_NO11AX` for `BY`, `RU`, and `UA`, forcing 802.11ax down to 802.11ac once the country code updates. | Clear `REGULATORY_PHYMODE_NO11AX` in `reg_db.c` and mask `& ~REGULATORY_PHYMODE_NO11AX` on firmware `phybitmap` propagation in `reg_build_chan_list.c` (preserves all allowed channels, DFS, and TX power limits).<br>• [`android_kernel_xiaomi_sm8350@8709c88`](https://github.com/killlilwinters/android_kernel_xiaomi_sm8350/commit/8709c88556569378aeda7c817032a97fe44a38b6) | Implemented: Gemini 4 Neon<br>Reviewed: none recorded | Built & running on `venus` (LOS 24.0 / Android 17) |
| **Audio HAL / Hotword Bind Mount** (Bonus) | `sound_trigger.primary.lahaina` `dlopen()`s the unused source-built `audio.primary.lahaina.so` instead of `audio.primary.venus.so`, breaking screen-off hotword capture registration. | Cherry-pick imnotnoa's bind mount of `audio.primary.${ro.hardware.audio.primary}.so` over `audio.primary.lahaina.so` + companion kernel LSM session-leak fix (`msm_lsm_close`).<br>• [`android_device_xiaomi_sm8350-common@67fc903`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common/commit/67fc90330456727cdca484e4aab1af9412584022)<br>• [`android_kernel_xiaomi_sm8350@9d73f1a`](https://github.com/killlilwinters/android_kernel_xiaomi_sm8350/commit/9d73f1a) | Applied: Gemini 4 Neon (upstream code by imnotnoa, Wiktor Józwiak)<br>Reviewed: none recorded | Built & running on `venus` (LOS 24.0 / Android 17) |
| **Android 17 Kernel & Device Stability** (Bringup) | Prevents `fuse-bpf` page-lock deadlocks, camera regulator phandle nulling on transient errors, missing SW A2DP fallback (LHDC), dead `SetClamps` log spam, and 802.11ac-only hotspot. | Cherry-picks (original authors preserved):<br>• Kernel: `792c84c` (FUSE deadlock, RobertGarciaa — [`RobertGarciaa/android_kernel_xiaomi_sm8350@94edbaf251`](https://github.com/RobertGarciaa/android_kernel_xiaomi_sm8350/commit/94edbaf251)), `b32a508` (camera regulator, CodeLinaro camera-kernel `218814c4de` via LineageOS Gerrit [`#510300`](https://review.lineageos.org/c/LineageOS/android_kernel_xiaomi_sm8350/+/510300))<br>• Device: `99dd87d` (SW A2DP, Alexander Winkowski — [`Evolution-X-Devices/device_xiaomi_sm8350-common@f720404aff`](https://github.com/Evolution-X-Devices/device_xiaomi_sm8350-common/commit/f720404aff)), `1b51428` (`SetClamps`, ralph950412 — LineageOS Gerrit [`#492511`](https://review.lineageos.org/c/LineageOS/android_device_xiaomi_sm8350-common/+/492511)), `9532ffe` (`WIFI_FEATURE_HOSTAPD_11AX`, LuK1337) | Applied: Gemini 4 Neon (upstream code by the authors listed)<br>Risk assessment: Gemini 4 Hydrogen | Built & running on `venus` (LOS 24.0 / Android 17) |
| **Thermal & Sustained Gaming Fix** (Mi 11 / `venus`) | Stock `mi_thermald` `[MONITOR-CCC]` hotplugs `cpu4..7` offline at `48°C`; Linux then permanently strips `4-7` from every game thread's `sched_setaffinity()` mask, leaving Sky at ~10 FPS for 17 min until `taskset -p ff`. Also a flat `608 MHz` GPU cap, a permanent `15°C` CPU nerf, and the `-18/1000` `VIRTUAL-SENSOR` weight leaving the QCA6490 Wi-Fi chip (`wifi_therm` up to `60.1°C`) unmonitored; charging throttled to net drain on a 20W PD charger. | Rework the encrypted (AES-128-CBC) `thermal-normal.conf` / `thermal-per-normal.conf`: `[MONITOR-CCC]` moved to `50°C` as a last-resort parachute and `[MONITOR-BCL]` uses `cpu4+cpu7` caps instead of hotplug (no more affinity trap); full `2.42 / 2.84 GHz / 840 MHz` burst below `35°C` with stock-or-colder CPU steps from `39°C`; smooth multi-step `[MONITOR-GPU]` curve (`840 → 315 MHz`); direct `[MONITOR-WIFI-SAFETY]` firewall on `wifi_therm` (`56 / 58 / 59 / 60.5°C`); `[MONITOR-BAT]` holds `~6.5W` up to `46.5°C` so a 20W PD charger stays net-positive.<br>• [`proprietary_vendor_xiaomi_venus@b3c4385`](https://github.com/killlilwinters/proprietary_vendor_xiaomi_venus/commit/b3c438518c5c1e138aa4ef6ada508db77258c71d)<br>• [`android_device_xiaomi_venus@6fbea23`](https://github.com/killlilwinters/android_device_xiaomi_venus/commit/6fbea23a864ca49ad478e47ee1c882d8a9201ac7) (re-extract warning) | Implemented: Claude Sonnet 5.5<br>Analysis: Gemini 4 Neon<br>Reviewed: Gemini 4 Argon, Claude Opus 5.5 | Built & verified on `venus` (41.4 min 3DMark + Sky endurance + LOS 24.0 daily driver) |
| **Adjustable Flashlight Brightness** (Android 17 Native Slider) | Xiaomi's proprietary Camera HAL is HIDL `@2.4`, so `libcameraservice` rejects variable torch strength and clamps `FLASH_INFO_STRENGTH_MAXIMUM_LEVEL` to `1`, hiding Android 17's built-in Quick Settings flashlight brightness slider despite PM8350C hardware support. | Port the weak-linked `CameraProviderExtension` from Evolution-X / YAAP (Dhina17, bengris32, John Galt, kleidione — e.g. [`Evolution-X/frameworks_av@f416c0abc6`](https://github.com/Evolution-X/frameworks_av/commit/f416c0abc6)) into `frameworks/av` (including HAL error propagation, flashless-camera callback filtering, and camera-preemption reset), implement `libcameraservice_extension.xiaomi_sm8350` for PM8350C `led:torch_0` (`max = 255 mA` / `500 mA` hw max, `default = 59 mA`; stock fixed torch is `150 mA`) + `led:switch_2` with atomic level tracking, clean off-path state, `ueventd.rc`, and custom `sysfs_torch` SELinux policy, and restrict `pm8350c_switch2` to channel 1 in `venus` DTS (matches single-LED `pm8350c_switch0` mask in `leds-qti-flash.c`). Zero `frameworks/base` changes needed.<br>• [`android_frameworks_av@2ffa205`](https://github.com/killlilwinters/android_frameworks_av/commit/2ffa205d0c343ba9366d0b30b5498a38b58b28a0), [`5b474b0`](https://github.com/killlilwinters/android_frameworks_av/commit/5b474b05e030d54b0ec2f469f77e762f12d1369f), [`c052128`](https://github.com/killlilwinters/android_frameworks_av/commit/c0521288a95811a580b430fbfb4445b8602e50f3)<br>• [`android_device_xiaomi_sm8350-common@833d15f`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common/commit/833d15f042c1f6c9e9f289d1ce5b6552a5187c5a), [`c4ecba1`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common/commit/c4ecba190ceae676507b2c6e58c9f2d7faf098f4)<br>• [`android_kernel_xiaomi_sm8350@9d4fd1c`](https://github.com/killlilwinters/android_kernel_xiaomi_sm8350/commit/9d4fd1cff9188dfddbb10593d420137d7b0fcfd5) | Implemented: Gemini 4 Neon (port of Evolution-X / YAAP code)<br>Feasibility research: Gemini 4 Hydrogen<br>Reviewed: Claude Opus 5.5, Gemini 4 Argon | Built & running on `venus` (LOS 24.0 / Android 17, `20261128`) |
| **System UI Stutters While Apps Saturate the GPU** (Snapdragon / Adreno) | AOSP SystemUI only requests a high-priority GPU context when SurfaceFlinger's is *realtime*, which Adreno does not support, so SystemUI shares the medium-priority GPU queue with every app. When an app saturates the GPU (e.g. the Gemini app's full-screen "thinking" gradient, ~33 ms of GPU per frame), the notification shade / Quick Settings frames queue behind it (22 ms avg, 70 ms max GPU wait; 44–71 ms frames). Google Pixel phones do not have this problem: their GPUs support *realtime* priority, so AOSP automatically gives SystemUI high GPU priority there. This fix substitutes for that on Adreno. | Enable the per-process GPU context priority override built into Qualcomm's Adreno driver (`libgsl.so`): ship `/vendor/etc/adreno_priority.txt` (`com.android.systemui 0`) and `export ADRENO_PRIORITY_FILENAME` in `init.target.rc`. SystemUI moves to the high-priority queue next to SurfaceFlinger and Launcher3. Validated on-device with a runtime test: GPU wait 2.6 ms avg / 8.9 ms max, 9–10 ms frames, deadline misses 90 → 14 during the same Gemini workload.<br>• [`android_device_xiaomi_sm8350-common@9b99e94`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common/commit/9b99e94e6ba131e0ccaf7e1ca33b160b7d42677d) | Implemented: Claude Opus 5.5<br>Research: Claude Haiku 5.5, Claude Opus 5.5<br>Reviewed: none recorded | Built & running on `venus` (LOS 24.0 / Android 17, `20261128_114929`) |
| **HDR Video Looks Flat** (`venus`) | HDR10/HLG video (e.g. YouTube HDR) reaches the display as real BT.2020 PQ and the display switches to HDR, but the backlight stays at the SDR level (e.g. ~6% indoors), so highlights get no headroom. No display device config ships HDR brightness data, so AOSP's `HdrBrightnessModifier` never activates. | Add `hdrBrightnessConfig` to the venus displayconfig XML using Xiaomi's stock HyperOS values for this panel (`display_id_4630946736638489730.xml`): constant `2.25x` HDR/SDR ratio, any HDR layer size, allowed in battery saver. SDR UI is dimmed by SurfaceFlinger so only HDR content gets brighter. Capped at the current `2047` (~500 nit) backlight until the stock 12-bit backlight is ported.<br>• [`android_device_xiaomi_venus@11ccb87`](https://github.com/killlilwinters/android_device_xiaomi_venus/commit/11ccb87338971ea54e5034ddb16b397076dcbbfe) | Implemented: Claude Opus 5.5<br>Research: Claude Haiku 5.5<br>Reviewed: none recorded | Built & running on `venus` (LOS 24.0 / Android 17, `20261128`) |
| **Adaptive Brightness Tuning** (`venus` AOSP Curve & Horizons) | Stock `FrameworkOverlayVenus` sets `config_autoBrightnessAdjustmentMaxGamma = 100%` (`mMaxGamma = 1.0`) and a dark/flat `0–500 lux` plateau (`5.4–116.7 nits`), causing manual dim-room adjustments to flatten `0–700 lux` into a stiff brick wall; missing `displayconfig` XML also leaves AOSP's debounces at `-1` and lux averaging stuck at `10s / 2s`. | Restore `config_autoBrightnessAdjustmentMaxGamma` to `300%`, gently recalibrate `0–1900 lux` (`8.0 → 182.0 nits` across `0–500 lux`, joining stock at `2000 lux = 295.3 nits`), and add minimal `vendor/etc/displayconfig/display_id_4630946736638489730.xml` (`1000/2000 ms` debounces, `3000/1000 ms` lux horizons; preserves `PhysicalMappingStrategy`).<br>• [`android_device_xiaomi_venus@9cca58f`](https://github.com/killlilwinters/android_device_xiaomi_venus/commit/9cca58fdec3c8ce2a9e3eb4b220c296a0595ad50) | Implemented: Gemini 4 Neon<br>Spec: Gemini 4 Argon<br>Diagnosis: Claude Sonnet 5.5, Claude Opus 5.5<br>Approved: Claude Opus 5.5 | Built & running on `venus` (LOS 24.0 / Android 17, `20261128`) |
| **Second Recorder Hangs and Holds the Mic** (e.g. Telegram voice messages) | When one app keeps a recorder open but idle (e.g. YouTube voice search, `VOICE_RECOGNITION` 16 kHz, no privacy indicator), a second app's recording (e.g. a Telegram voice message, `MIC` 48 kHz) gets the audio HAL's concurrent-capture fallback `audio-record-compress2`. Every read on that path returns 0 bytes, so the stream loops start → read fail → standby every ~120 ms, never delivers audio, and the app hangs holding the microphone. Stock Xiaomi's HAL has the same fallback, and official LineageOS ships the same config. | Copy Google's shipped Snapdragon Pixel config, whose prebuilt HAL contains the same fallback branch: `primary input` with no `maxOpenCount` (AOSP default 1) and `maxActiveCount="0"`, verbatim from the Pixel 5a (`device/google/barbet` `audio_policy_configuration.xml:82`), plus `vendor.audio.feature.concurrent_capture.enable=false` as on the Pixel 5 / 4a 5G / 5a (`device/google/redbull` `device-common.mk:269`). Android 17's `AudioPolicyManager` then closes a lower-priority input (the idle voice-search stream; its `AudioRecord` reconnects automatically) or shares one HAL input between apps, and with the feature off the HAL can no longer assign `audio-record-compress2` from any input (including `record_24` / `quad mic`). Side effect, also shipped by Google: an analog headset mic uses the default TX backend config instead of its own `TX_CDC_DMA_TX_4` controls.<br>• [`android_device_xiaomi_sm8350-common@884861a`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common/commit/884861a0f12b12faec96bbe93a54768c4a4bbe0c) (first version: `primary input` 1/1)<br>• [`android_device_xiaomi_sm8350-common@d16d5a1`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common/commit/d16d5a10713b97a3c2bfec67299b63de8339f018) (Pixel 5/5a config) | Diagnosis & fix: Claude Opus 5.5<br>Research: Claude Haiku 5.5 (stock MIUI/HyperOS, Pixel 5, newer Qualcomm HALs, Android 17 requirements), Claude Sonnet 5.5 (decompiled stock Mi 11 and Pixel 5 audio HALs)<br>Collision check: Claude Haiku 5.5<br>Fix selection review: Gemini 4 Neon (High), GPT deep-research-mini (both chose the Pixel config) | Built & running on `venus` (LOS 24.0 / Android 17, `20261201`). The microphone and Telegram voice messages work; the original YouTube-then-Telegram trigger has not come back so far. |
| **Camera2 60 fps Video Recording** (`1080p60` / `4K60`) | Camera2 and MediaRecorder apps cannot record 60 fps on the rear main camera, although the sensor and encoder handle `1080p60` and `2160p60`. Two gates cap it at 30 fps: Xiaomi's camera HAL static metadata for camera 0 lists no `[x, 60]` AE target FPS range and a `33.3 ms` minimum frame duration, and `media_profiles_lahaina.xml` limits the `h264` / `hevc` `VideoEncoderCap` to `maxFrameRate="30"`, so `StagefrightRecorder::clipVideoFrameRate()` clamps the encoder frame rate to 30. | Add `camera.venus`, a camera HAL module wrapper selected by `ro.hardware.camera=venus` (`odm.prop`). It loads the unmodified `camera.xiaomi.so`, forwards every callback, and patches camera 0's static metadata once (kept for the module's lifetime): adds `[30, 60]` / `[60, 60]` FPS ranges and a `16666666 ns` minimum frame duration for `PRIVATE` `1920×1080` and `3840×2160` only, and only if both of those duration entries exist. Ship a venus copy of `media_profiles_lahaina.xml` in `/odm/etc` (searched before `/vendor/etc`) with `maxFrameRate="60"` for `h264` / `hevc`. No blob, `sm8350-common` or `frameworks/av` changes.<br>• [`android_device_xiaomi_venus@f67a24e`](https://github.com/killlilwinters/android_device_xiaomi_venus/commit/f67a24e19d4b89747e00cd4647d907ab0c27ff07) | Implemented: Claude Opus 5.5<br>Reviewed: GPT-6.2 Sol, Claude Opus 5.5 | Committed. A runtime C prototype was verified live on `venus` at `60.065 fps` (0 dropped / duplicated frames, `1080p60` and `4K60` HEVC); this C++ implementation is pending its first ROM build. AVC `1080p60` / `4K60` still need forced-codec tests. |
| **4K Video BT.601 Container Color Tag Mismatch** | 4K recordings have an MP4 `colr` box of BT.601-625 (`5/1/6`) while the HEVC SPS says BT.709 (`1/1/1`), so players that trust the container shift the colours. Xiaomi's camera HAL (CamX) returns the legacy `HAL_DATASPACE_BT601_625` (`0x102`) for `3840×2160` UHD SDR video encoder streams, whatever was requested, although the output is pixel-identical to the BT.709-tagged 1080p path. | `camera.venus` wraps camera 0's `configure_streams()`: for a successful normal-mode `3840×2160` `PRIVATE` video encoder output stream that requested BT.2020 SDR (`0x10c60000`, Codec2's 4K default) or BT.709, a returned `0x102` is re-tagged to `HAL_DATASPACE_V0_BT709`. HDR (PQ/HLG) and explicit BT.601 requests are never touched; only the label changes, not the pixels.<br>• [`android_device_xiaomi_venus@0c2cf65`](https://github.com/killlilwinters/android_device_xiaomi_venus/commit/0c2cf6587b57c26ed8bdb1fff67a2c9d8f318cb2) | Implemented: Claude Opus 5.5<br>Reviewed: GPT-6.2 Sol, Claude Opus 5.5 | Committed. A runtime C prototype was verified live on `venus`: `4K30` / `4K60` give `colr 1/1/1, full=0`, matching the SPS; this C++ implementation is pending its first ROM build. |

> **AI Models** lists the models that worked on each fix in the T3 Code multi-model harness: Gemini 4 Neon / Argon / Hydrogen (Google, via Antigravity) and Claude Opus / Sonnet / Haiku 5.5 (Anthropic). It is taken from the recorded T3 run history and commit trailers. "Applied" means the model cherry-picked code written by the named human authors. "Reviewed: none recorded" means no separate review session was recorded, not that the change was never checked. Every fix marked "Built & running" or "Built & verified" was built and tested on the device by the maintainer.

### Known Tradeoffs
- **#116 (Ultrasonic Proximity):** Proximity detection is paused for as long as the **loudspeaker route is open**, not only while sound is audible. It resumes once the audio HAL puts the speaker into standby and `RCV AMP PCM Gain` drops back to `0`, which typically takes a few seconds after the last sound ends.
  - **Unaffected:** earpiece calls (`handset`), raising the phone to your ear *before* playback starts (e.g. Telegram Raise to Listen / Raise to Speak from idle), and pocket detection while nothing plays through the loudspeaker.
  - **Affected:** raising the phone to your ear *while* audio is already playing through the loudspeaker (e.g. to switch a voice note from loudspeaker to earpiece mid-playback) is not detected until the speaker goes idle.
  - Compensating the ultrasound level instead of suspending it (`Ultrasound Speaker Scaling` / `ESCPT_COMPONENT_GAIN_CHANGE`) is undocumented and unused by Xiaomi's stock configuration, so it is not attempted.
- **Thermal profile:** The v3 config is deliberately *not* looser than stock at `>= 39°C`; it only removes the `< 35°C` nerf, the hotplug trap, and the Wi-Fi blind spot. `[MONITOR-CCC]` (`50°C`) remains as a last-resort melt parachute, so a sustained `>= 50°C` board temperature will still hotplug `cpu4..7`.

---

## Forked Repositories (`lineage-24.0` branch)

1. [`killlilwinters/android_device_xiaomi_venus`](https://github.com/killlilwinters/android_device_xiaomi_venus)
2. [`killlilwinters/android_device_xiaomi_sm8350-common`](https://github.com/killlilwinters/android_device_xiaomi_sm8350-common)
3. [`killlilwinters/android_kernel_xiaomi_sm8350`](https://github.com/killlilwinters/android_kernel_xiaomi_sm8350)
4. [`killlilwinters/proprietary_vendor_xiaomi_venus`](https://github.com/killlilwinters/proprietary_vendor_xiaomi_venus)
5. [`killlilwinters/proprietary_vendor_xiaomi_sm8350-common`](https://github.com/killlilwinters/proprietary_vendor_xiaomi_sm8350-common)
6. [`killlilwinters/android_frameworks_av`](https://github.com/killlilwinters/android_frameworks_av)

Upstream (unchanged):
- [`LineageOS/android_hardware_xiaomi`](https://github.com/LineageOS/android_hardware_xiaomi) (`lineage-24.0`)

---

## Building on Linux or Windows WSL2 (Ubuntu 24.04)

> **Requirements:** ~350–400 GB free on a fast native `ext4` volume (**never build on `/mnt/c` or `/mnt/d` NTFS**), 32 GB+ RAM (with swap/zram for peak linker & Java/R8 steps), and standard LineageOS build packages.
>
> **Optional WSL2 tip:** Configure `%USERPROFILE%\.wslconfig` with enough memory/swap (e.g. `memory=26GB`, `swap=24GB` on a 32 GB host). If you want to keep WSL2 off `C:`, you can set `swapFile=<DRIVE>:\\wsl\\swap.vhdx` in `.wslconfig` and move your distro with `wsl --manage Ubuntu-24.04 --move <DRIVE>:\wsl\ubuntu`.

### 1. Install build prerequisites (Ubuntu 24.04)
```bash
sudo apt update && sudo apt install -y \
  bc bison build-essential ccache curl flex g++-multilib gcc-multilib git \
  git-lfs gnupg gperf imagemagick lib32readline-dev lib32z1-dev libelf-dev \
  liblz4-tool libncurses6 libssl-dev libxml2 libxml2-utils lzop pngcrush \
  python3 python3-pip rsync schedtool squashfs-tools xsltproc zip zlib1g-dev

git lfs install
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

mkdir -p ~/bin
curl -s https://storage.googleapis.com/git-repo-downloads/repo -o ~/bin/repo
chmod a+x ~/bin/repo
export PATH="$HOME/bin:$PATH"
```

### 2. Initialize LineageOS 24.0 and add the local manifest
```bash
mkdir -p ~/android/lineage-24.0 && cd ~/android/lineage-24.0

repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1

mkdir -p .repo/local_manifests
curl -sSL https://raw.githubusercontent.com/killlilwinters/lineageos-venus-24/main/local_manifests/venus.xml \
  -o .repo/local_manifests/venus.xml

repo sync -c --no-clone-bundle --no-tags -j$(nproc)

# Verify Git LFS pulled real Xiaomi firmware binaries (must NOT say ASCII text):
file vendor/xiaomi/venus/radio/xbl.img
```

### 3. Enable `ccache` & configure private signing keys (`release-keys`)
```bash
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
ccache -M 50G

# Follow https://wiki.lineageos.org/signing_builds to generate your private keys
# under vendor/lineage-priv/keys (or ~/.android-certs).
# Back up your keys privately — NEVER commit them to GitHub!
```

### 4. Build (`userdebug` + `release-keys`, matching official LineageOS)
```bash
source build/envsetup.sh
breakfast venus

# When vendor/lineage-priv/keys is configured, brunch automatically produces
# a signed release-keys OTA zip + signed boot/dtbo/vendor_boot images:
brunch venus

# Deliverables will be in:
#   $OUT/lineage-24.0-*-venus.zip
#   $OUT/boot.img
#   $OUT/dtbo.img
#   $OUT/vendor_boot.img
```

---

## Flashing Notes
- Because LineageOS 24.0 upgrades Android major versions (from 23.x / Android 16 to 24.0 / Android 17) and uses custom signing keys if you sign your build, follow the [LineageOS `venus` installation / upgrade instructions](https://wiki.lineageos.org/devices/venus/):
  1. Back up your data first.
  2. Flash the newly built `boot.img`, `dtbo.img`, and `vendor_boot.img` from `out/target/product/venus/`.
  3. Sideload the built `lineage-24.0-*-venus.zip` (and MindTheGapps for Android 17 if desired) in Lineage Recovery.
     - **Dirty-flash updates with GApps:** re-sideload MindTheGapps after every ROM update, before booting (reboot to recovery after the ROM sideload, then sideload MindTheGapps). Otherwise Google Play Services and the Play Store lose their privileged permissions and keep crashing.
  4. Reboot and verify all fixes (VoIP + notification audio, speaker + mic 93.75 Hz test, auto-brightness, Wi-Fi 6 in `UA`, hotword, and sustained-load thermals).
- **Important pre-flash notes:**
  - **No repartitioning needed:** `venus` uses an 8.50 GiB Virtual A/B Dynamic `super` partition, and MindTheGapps 17 fits comfortably.
  - **Verify LFS blobs:** after `repo sync --git-lfs`, check that `file vendor/xiaomi/venus/radio/xbl.img` reports a real binary, not a 132-byte Git LFS pointer text file.
  - **Signing-key + major-version jump:** moving from official LineageOS 23.2 to self-signed LineageOS 24.0 changes signing keys *and* the Android major version. Back up first and Format Data (or use LineageOS's key-migration script), and sideload MindTheGapps 17 after rebooting to recovery *before* first boot.

---

## Camera / GCam Video Recording Notes

- **BSG GCam (e.g. `MGC_8.6.263_A11_V14a`) & GCam 8.x washed-out / gray blacks fix:**
  - Google Camera 8.x's custom `MediaCodec` video path configures the encoder with `COLOR_RANGE_FULL` (`full_range=1`), while Xiaomi's `venus` camera HAL outputs standard limited-range (`16–235`) BT.709 YUV. This mismatch causes video players to render pure black as dark gray.
  - **Fix in BSG GCam:** Open **Settings → Developer Settings**, search for **`camcorder.codec_video`**, and turn it **OFF** (keep **`camcorder.use_bt709`** **ON**), then force-close and reopen the app. This switches regular video recording to Android's standard `MediaRecorder` path and produces clean limited-range BT.709 (`colr nclx 1/1/1, full_range=0`) with proper blacks.
  - **Video EIS Session IDs:** Keep the Video Session ID at default (relying on hardware OIS). Standard Qualcomm EIS OpModes (`32772`/`0x8004`, `61444`/`0xF004`, `61448`/`0xF008`) are gated off on `venus` without Xiaomi's stock camera stack, and Xiaomi's private EIS OpModes (`32781`/`0x800D`, `32783`/`0x800F`) crash the camera provider on record.
