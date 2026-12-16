Swiftlight is a native Apple client for Moonlight game streaming, with a macOS app and developing iPhone and iPad MVPs. It connects to Sunshine and Apollo hosts, uses Apple hardware video decoding, and presents games through SwiftUI and Metal. The [iPhone and iPad guide](https://github.com/NickMagic25/swiftlight/wiki/iPhone-and-iPad-MVP) describes the mobile feature set and its validation limits.

## What you can do on Mac

- Pair with a Sunshine or Apollo computer and browse its applications with cover artwork.
- Stream in native full screen or in a resizable window.
- Choose HEVC, AV1 or explicit [PyroWave](https://github.com/NickMagic25/swiftlight/wiki/PyroWave-streaming) when the host and device support the selected profile, with HDR available when the complete host, decoder and display path support it.
- Use keyboard, mouse, and physical controllers, including relative and absolute mouse modes.
- Choose Stereo, 5.1, or 7.1 audio, with Direct output or System Spatial Audio on compatible AirPods.
- View optional stream statistics and export the last completed stream's privacy-filtered diagnostics.

The same `Swiftlight` Xcode app target supports iPhone and iPad destinations (deployment target iOS/iPadOS 17.0; builds and tests have run only on the iOS 27.3 Simulator), with adaptive navigation, discovery, PIN pairing, cover-art browsing, and full-screen streaming with performance, HDR, and surround/spatial audio settings. An Apple TV destination compiles and links, but it has no streaming interface yet; see [the tvOS notes](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/Sources/tv/README.md). Swiftlight is still under active development; see the [mobile guide](https://github.com/NickMagic25/swiftlight/wiki/iPhone-and-iPad-MVP), [compatibility guide](https://github.com/NickMagic25/swiftlight/wiki/Compatibility), and [acceptance status](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/acceptance-matrix.md) for validation boundaries.

## Requirements

- macOS 14 or later (validated on arm64 macOS 26.6.2).
- A Sunshine or Apollo host on the same network or an accessible network path.
- A Mac with hardware support for the codec and HDR mode you select.
- Xcode 26.6 / Swift 6.3.3, CMake, Perl, Python 3, curl, and a C/C++ toolchain to build from source.

To build and launch Swiftlight from source, follow [Build and launch](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/README.md#build-and-launch) in the repository README.

## Connect from your Mac

1. Select **Add Computer** and enter the host address, or choose a Bonjour-discovered host. Custom ports and IPv6 addresses are supported.
2. Select **Start PIN Pairing**, then enter the PIN in Sunshine or Apollo. Apollo also supports its one-time `art://` pairing link.
3. Choose stream settings and select an application. If it is already running, Swiftlight offers to resume it.
4. Start the stream. Streams default to native full screen; turn off **Start streams in full screen** in Presentation settings for windowed playback.

During a stream, **Control–Option–Shift–Z** releases input capture and shows the stream controls; click the video to capture input again. **Control–Option–Shift–Q** disconnects while leaving the remote application running. **Control–Command–F** toggles native full screen.

Before streaming, a connected controller can browse computers and games. Use the D-pad or left stick to move the highlighted selection, **A** to select or play, **B** to return or cancel, and **Menu** to open Settings. Controller input never confirms a remote quit or application switch. Address entry, pairing, and editing settings still use the platform's ordinary controls.

On Mac, open **Stream Settings → Controllers → Preferred host controller** to choose **Auto Detect**, **Steam Controller**, **Xbox**, **PlayStation**, or **Nintendo Switch**. Save the choice for the selected computer or as a global default, then connect. Swiftlight requests that family when a controller joins the stream. Sunshine and Vibepollo choose the virtual device using their host settings and installed drivers. Their streaming protocol does not publish a list of installed controller profiles.

Auto Detect requests the Steam family when Swiftlight receives native input from a 2026 Steam Controller. On a Vibepollo host with Steam Controller emulation enabled, the native input path carries buttons, sticks, analog triggers, grip and stick touch, trigger clicks, and both independently clickable trackpads. The PlayStation preference maps the pads to the two halves of one virtual touchpad. Standard low- and high-frequency rumble is supported on the Valve HID path, including Xbox compatibility mode. Enable rumble forwarding in Vibepollo and vibration in the game. The native path also forwards motion, battery level and the host's native Steam haptic reports, and relays Steam's device settings over Bluetooth; the [Steam Controller validation guide](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/steam-controller-validation.md) lists their physical checks. While Swiftlight waits briefly for native input, it does not also announce the controller through GameController, so the host does not create a second, less capable controller; if native access is unavailable, the controller continues on the GameController route.

On Mac, a DualSense also uses its own HID interface beside GameController when Swiftlight can tell it apart: exact adaptive-trigger effects as the game sends them, including effects such as Click that Apple's API cannot express, and the touchpad's finger contacts. The touchpad click remains a button. When the remaining controller and interface cannot be matched unambiguously, or the interface cannot be opened, the controller uses the GameController route, where unsupported trigger effects are turned off and finger contacts are unavailable. Finger contacts also require host touchpad support. iPhone and iPad use the GameController route.

If Auto Detect cannot read your controller, open **Stream Settings → Controllers → Allow Steam Controller Access**. The USB Puck exposes protected input interfaces, and macOS may require Swiftlight under **Privacy & Security → Input Monitoring**. If macOS asks, quit and reopen the same Swiftlight build, then reconnect. The last requested Steam Controller profile appears here after Swiftlight receives native input.

During streaming, delivered **Home/Guide** presses go to the host while game input is active. On iOS/iPadOS 26, double-press the controller's Home/logo button for the system passthrough path; a single press can open Apple's Game Overlay. On macOS, if the Steam/Home button opens Game Overlay, open **System Settings → Game Controllers → Home Button Overrides** and add **Swiftlight** when that option is available. This lets Swiftlight use the button while stream input is captured. The operating system controls which events reach Swiftlight. See the [controller routing notes](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/mobile-controller-presentation.md#homeguide-passthrough) for platform limits and physical-device checks.

See the [pairing and host guide](https://github.com/NickMagic25/swiftlight/wiki/Pairing-and-host-connections) for connection behavior and [appearance and library guide](https://github.com/NickMagic25/swiftlight/wiki/Appearance-and-application-library) for artwork and accessibility behavior.

## Configure streaming

Stream settings apply when the next connection starts. Presentation settings—frame pacing, VSync, and drawable buffers—can be changed in Settings and apply on reconnect. HDR **Auto** selects a compatible mode; HDR **On** reports an incompatibility instead of silently falling back when the full path is unavailable.

HEVC and AV1 HDR retain the host's mastering-display and content-light metadata when it is absent from the encoded video. In **Settings → Video → HDR tone mapping**, choose **Linear** or **PQ**; PQ is the default and changes apply on reconnect. Older settings with no selection or the former System tone mapping selection migrate to PQ, while existing Linear and PQ selections are retained. The renderer configures the output before acquiring a drawable. HDR brightness and shadow visibility still require validation on the destination display.

In **Settings → Video → Chroma sampling**, choose **4:4:4 (sharper text)** to retain full color detail. The default remains **4:2:0**. HEVC and AV1 require matching host encoding and a successful hardware check for the exact 8-bit or 10-bit 4:4:4 profile; **Automatic** chooses a compatible codec. An unavailable explicitly requested mode reports an error. 4:4:4 uses more bandwidth, and changes apply on the next connection. See the [compatibility guide](https://github.com/NickMagic25/swiftlight/wiki/Compatibility) for device validation.

In **Settings → Stream Statistics**, choose **Simple** or **Detailed** and a panel position. **Control–Option–Shift–S** toggles the panel without releasing input capture. The [statistics guide](https://github.com/NickMagic25/swiftlight/wiki/Stream-statistics) explains each value and its limitations.

In **Settings → Audio**, choose the host channel layout and local output mode, then save it for the current computer or as a global default. Reconnect after changing audio settings. For AirPods spatialization, request 5.1 or 7.1 from the host, select **System Spatial Audio**, and use the macOS AirPods menu for Off, Fixed, or Head Tracked when available. See the [audio guide](https://github.com/NickMagic25/swiftlight/wiki/Audio-and-Spatial-Audio).

**Settings → About** shows the app version and build number on Mac, iPhone and iPad. Cloud and packaged builds also show a short commit hash when available, such as `0.2.0 (42, a1b2c3d)`, to identify the source revision.

## Troubleshooting

- If a host is not discovered, use **Add Computer** with its address and confirm that Sunshine/Apollo is reachable and pairing is enabled.
- If pairing fails after rebuilding, allow the development app to access its login Keychain and pair again if the stored identity was removed.
- If HDR or AV1 is unavailable, use **Auto** or select HEVC/SDR; support depends on the Mac, host, codec, and display together.
- If audio is silent after changing output devices, reconnect the stream and confirm macOS has selected the intended output device.
- To provide useful diagnostics, disconnect and choose **Stream → Export Last Stream Diagnostics…** before quitting Swiftlight. The export excludes credentials, host addresses, application names, and media. See [diagnostic exports](https://github.com/NickMagic25/swiftlight/wiki/Stream-diagnostic-exports).

Development notes, release pipeline and offline checks are in the repository [Development](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/README.md#development) section and [`docs/dev/`](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/README.md).

---

<sub>Generated from [`README.md`](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/README.md) at revision `92a5bfdace8c`. Edit the repository source, not this page.</sub>
