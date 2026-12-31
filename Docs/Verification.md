# Farpoint 1.1 preview 3 verification

Xcode 27.3 built version 1.1 (build 4) of the Mac viewer, tvOS device and simulator Release targets from clean exports. The Mac screen saver and both apps use the same [Metal program](../Resources/Flight.msl).

| Check | Result |
| --- | --- |
| Mac screen saver | Developer ID signature, notarization and stapled ticket verified on the extracted universal arm64 and x86_64 bundle |
| Mac host | Preview and full-size views passed all 11 checks. The pause test waits for pending GPU work and injects a late animation tick before checking the frame count |
| Motion | Landscape and portrait renders remained animated across the 64-second shader clock boundary |
| Mac viewer | Three 960 × 540 PNG exports. The destination modes all gave distinct renders at 11.8 seconds |
| Apple TV simulator | The remote test passed for presets, destination, color, speed, star density, sunlight, brightness, sleep, wake, pause and restoration after relaunch |
| Apple TV 4K simulator | Two 3840 × 2160 captures of the Release build showed motion |

[Remote controls](controls.jpg) · [Default flight](preview.jpg)

Metal source SHA-256 `71892b8e616d9bbc63a36cd19cee2a39cc3656bd2c059dafed1e83db4ae93c2b`

Rendered 600 frames at 1920 × 1080. Mean GPU time 2.976 ms. The timing covers GPU execution during offscreen capture on the development Mac. A physical Apple TV, a physical Siri Remote, an Intel Mac, installation through System Settings and the Mac save panel remain untested.
