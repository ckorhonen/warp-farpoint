# Farpoint 1.2.0 checks

Run `./build.sh` and the host check in the [README](../README.md). Run `./Tests/CheckFrameRate.sh` to check Save, Cancel, restoration and GPU frame counts in a disposable copy with isolated preferences. For Apple TV, run the scheme’s remote tests and check the [Frame rate row](controls.jpg) after relaunch.

The default scene and the Metal shader are unchanged. The release includes the same 15 seconds at 24 fps (360 frames) and 60 fps (900 frames). Both MP4s are 1920 × 1080. A 60 Hz output holds alternating frames for two and three refreshes in Cinematic mode.

## Previous release evidence

### Farpoint 1.1 preview 7 verification

Xcode 27.3 built version 1.1 (build 8) of the Mac viewer, tvOS device and simulator Release targets from clean exports. The Mac screen saver and both apps use the same [Metal program](../Resources/Flight.msl).

| Check | Result |
| --- | --- |
| Mac screen saver | Developer ID signature, notarization and stapled ticket verified on the extracted universal arm64 and x86_64 bundle |
| Mac host | Preview and full-size views passed all 11 checks. The pause test waits for pending GPU work and injects a late animation tick before checking the frame count |
| Motion | Landscape and portrait renders remained animated across the 64-second shader clock boundary |
| Mac viewer | Three 960 × 540 PNG exports. The destination modes all gave distinct renders at 12.25 seconds |
| Apple TV simulator | The remote test passed for presets, destination, color, speed, star density, sunlight, brightness, sleep, wake, pause and restoration after relaunch |
| Apple TV 4K simulator | Two 3840 × 2160 captures of the Release build showed motion |

[Default flight](preview.jpg)

Metal source SHA-256 `b843bf1a4994b27d54ab6601c79a1a90d669f96d4c206b046bc67a7eba0951e7`

Rendered 900 frames at 1920 × 1080. Mean GPU time 2.585 ms. The timing covers GPU execution during offscreen capture on the development Mac. A physical Apple TV, a physical Siri Remote, an Intel Mac, installation through System Settings and the Mac save panel remain untested.
