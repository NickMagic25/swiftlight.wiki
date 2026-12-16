The single `Swiftlight` app target and scheme in `Swiftlight.xcodeproj` support Mac, iPhone and iPad destinations. iPhone and iPad have a deployment target of iOS/iPadOS 17.0. Newer-OS features stay behind availability checks; for example, form-sized sheets use iOS 18's sizing API when it is available. Only the iOS 27.3 Simulator has run this configuration; iOS 17 and 18 runtimes are untested. All destinations share the SwiftUI app entry point, common settings controls, library grid, connection preparation, statistics, transport, audio engine, decoder and renderer. Native navigation, display, input and audio-route handling adapt to each platform. The mobile experience is under development; remaining differences are listed below.

## Connect and play

1. Allow Local Network access when prompted. Use the same network as a computer running Sunshine or Apollo.
2. Choose a nearby computer, or tap **Add Host** beneath **My Computers** to enter its hostname or IP address. Custom HTTP ports and bracketed IPv6 addresses are supported.
3. Select **Pair Computer** and enter the displayed PIN in Sunshine or Apollo. The application library loads after the computer authenticates successfully.
4. Open **Settings** using the gear at the top right to choose resolution, frame rate, codec, picture size, and bitrate. **Save** applies your choices to the next stream; **Cancel** discards edits.
5. Tap an application to start streaming. Tap a running application to resume it. If a different application is already running, review the **Switch Applications?** confirmation. **Quit and Start** quits the running application on your computer before starting the selected one; unsaved progress may be lost. **Cancel** leaves it running.

Video settings include custom pixel dimensions and frame rate, and fit/fill/integer scaling. **Settings → Touch Input → Touch mode** offers **Trackpad** and **Native Touch** on iPhone and iPad. Trackpad is the default, including when upgrading existing settings. With Automatic bitrate off, use the slider or enter an exact bitrate. Invalid values keep the settings sheet open with an explanation so you can correct them or cancel.

On iPhone and at narrow iPad window sizes, the computer list opens the selected computer's library in a navigation stack. On a wider iPad window, the computer list and library appear side by side. Forms, controls, and text adapt to the window, orientation, appearance, and system text size.

The library displays a grid of cover art from your computer, with each game's name beneath its cover. The number of columns adapts to the available width; accessibility text sizes use one column with wrapping titles. Applications without usable artwork show a placeholder and remain playable. **Add Host** uses the same blue semibold text as the game titles.

A connected physical controller can also browse the computer list and application library. The D-pad or left stick moves the outlined selection and scrolls it into view. **A** selects a computer, begins pairing when required, or starts/resumes the selected game. **B** returns to the computer list or cancels an open form or confirmation. **Menu** opens Settings. In a form or confirmation, controller navigation and activation are paused; use touch, a keyboard, or accessibility controls to enter an address, edit settings, or confirm a remote action. Controller input cannot confirm a destructive quit or application switch.

To end an application on your computer, touch and hold its running tile, choose **Quit Remote Application**, and confirm. This is separate from disconnecting your device. Swiftlight checks the computer's current application again before quitting; if another application has taken its place, it asks you to review a new confirmation.

## Stream controls

In **Trackpad** mode, slide one finger to move the pointer, tap to left-click, or double tap and keep the second touch down to drag. Lift to release the drag. Tap with two fingers to right-click; slide two fingers to scroll vertically or horizontally. Adding a second finger releases an active drag before scrolling.

**Native Touch** sends individual touch contacts directly to a compatible computer, using the displayed video's position and crop. New touches in letterboxes are ignored. When the host does not advertise native touch support, the first touch opens Stream Controls with an explanation, and Trackpad is used for the rest of that stream. An explicit host touch-permission denial shows an explanation and does not switch input modes; enable the client's touch permission or choose Trackpad for your next stream. These choices apply only to iPhone/iPad screen touches. Connected UIKit mouse/trackpad clicks retain their separate pointer routing.

The left 24 points are reserved for disconnect and the right 24 points for the keyboard gesture. Three-finger touches are reserved for local statistics and controls in both modes. Opening controls, resizing, backgrounding or disconnecting releases active drags and cancels native contacts. A connected physical game controller can also provide game input. The stream fills the screen with the status bar and controls hidden initially. See [mobile touch implementation and validation](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/mobile-touch-input.md) for the protocol boundary and pending device checks.

Controllers already connected when streaming begins are registered immediately, and connecting or disconnecting a controller updates the stream's controller state. Controls held while starting or resuming input must be released before they are forwarded, so selecting a game does not also press a button in it. Stream Controls and an inactive app pause controller forwarding and release held input. A DualSense uses GameController on iPhone and iPad: its touchpad click is forwarded, but finger contacts and trigger effects Apple's API cannot express (such as Click) are not; those are Mac-only.

For the host's **Home/Guide** action on iOS/iPadOS 26, double-press the controller's Home/logo button while stream input is active. A single press can open Apple's Game Overlay. Swiftlight forwards the Home presses and releases that the system delivers; this depends on the controller exposing a Home button. On iOS/iPadOS 27, system Home Button Overrides may allow direct single-press delivery when configured for Swiftlight. Forwarding pauses with other game input, and Swiftlight restores the previous system-button preference when input pauses or the stream ends. Physical Home/Guide and host behavior still require device validation; see the [routing notes](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/mobile-controller-presentation.md#homeguide-passthrough).

| Action | Touch | Physical keyboard or VoiceOver |
| --- | --- | --- |
| Show or hide statistics | Tap with three fingers. | Press **Control–Option–Shift–S**, or use the **Game stream** element's **Show Statistics** / **Hide Statistics** custom action. |
| Open Stream Controls | Touch and hold with three fingers. | Press **Command–Escape**, activate **Game stream**, or use its **Stream Controls** custom action. |
| Disconnect locally | Swipe one finger inward from the left edge to about the middle of the screen, then release. | Open **Stream Controls** and choose **Disconnect**, or use the **Game stream** element's **Disconnect** custom action. |
| Show or hide the system keyboard | Swipe one finger inward from the right edge of the video, then release. Repeat to hide it, or tap the keyboard-down button above the keys. | Open **Stream Controls** and choose **Show keyboard**, or use the **Game stream** element's **Show keyboard** / **Hide keyboard** custom action. |

The current automated iPad check could not open **Stream Controls** with
**Command–Escape**. Keyboard shortcut acceptance remains unresolved; use the touch
or accessibility controls. See the [current validation record](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/shared-client-validation-2026-09-14.md).

**Stream Controls** also provides **Show statistics** and **Detail** controls for the current stream. These changes do not alter your saved preferences. While controls are open, game input is paused. With VoiceOver, visible statistics expose their labels and values as individual elements.

The system keyboard starts hidden and includes **Windows**, **Alt–Tab** and **Alt–F4** buttons above its keys. These send shortcuts to your computer; Alt–F4 closes its active window. **Return** sends Enter and keeps the keyboard open. Composed text is sent after composition finishes. The keyboard hides when controls open, input pauses, or the stream ends. The right-edge gesture starts on the video above the keyboard; the keyboard-down button stays visible in the accessory bar while the host shortcuts can scroll at narrow widths or large text sizes. This feature is available on iPhone and iPad. See [mobile keyboard implementation and validation](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/mobile-keyboard.md) for host and physical-device checks.

Disconnecting returns to the library and leaves the application running on your computer. The local Disconnect action remains available when gameplay input is paused. Moving the app into the background ends the local stream. After a network or audio interruption, reconnect when the computer and device are ready. See the [native presentation validation record](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/mobile-controller-presentation.md) for current startup, gesture and HDR acceptance.

HEVC and AV1 availability depends on the computer and the device's hardware. **PyroWave (wired LAN)** is an explicit codec choice for compatible Vibepollo hosts and Metal-capable devices; it also exposes **4:2:0** and **4:4:4** chroma sampling. Automatic codec selection continues to use HEVC or AV1. PyroWave requires much more bandwidth; see [PyroWave streaming](https://github.com/NickMagic25/swiftlight/wiki/PyroWave-streaming) for bitrate settings and profile requirements. A simulator cannot establish hardware decoding support or physical device streaming performance.

## HDR and audio

In **Settings → Video**, **HDR** offers **Automatic**, **On**, and **Off**. Automatic negotiates HDR only when the computer, selected codec, and owning display support it. On requires compatible HDR support and reports an error if it is unavailable. Off requests standard dynamic range and remains the default for an existing installation without an HDR preference. Enable HDR on the computer before connecting. The Metal surface uses the shared HDR renderer; display brightness and available HDR headroom remain system controlled.

**HDR tone mapping** offers **Linear** and **PQ** in every build configuration, including Release and archived builds. **PQ** is the default. An older installation with no saved choice, or the former System tone mapping choice, migrates to PQ; an existing Linear or PQ choice is retained. Save and reconnect to apply a change. Both modes showed Direct presentation in the user's M5 iPad Metal HUD test; brightness, highlight handling and performance still need comparison on your display. See the [comparison procedure](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/mobile-controller-presentation.md#hdr-tone-mapping).

In **Settings → Audio**, choose **Stereo**, **5.1**, or **7.1** separately from **Direct** or **System Spatial Audio**. Stereo uses Direct. Direct uses the output's available channels and downmixes when needed. For System Spatial Audio, select 5.1 or 7.1, configure the host/game for surround speakers, and use a compatible output such as supported AirPods. In Control Center, touch and hold the volume control to select available spatial playback options. The operating system controls head tracking. Stream Controls reports whether spatial playback is available on the current output; that capability is not proof that head tracking is active.

Audio and HDR settings apply to the next stream. System Spatial Audio uses additional audio buffering. A real audio-output change ends the local stream so sound does not unexpectedly continue through another device; reconnect after selecting the intended output.

Swiftlight declares Game Mode support. iOS/iPadOS decides when to activate it; a plist declaration alone does not establish activation.

## Performance and statistics settings

In **Settings → Performance**, **Frame pacing** offers **On decoded frame** (the default), which responds to newly decoded video, and **Display paced**, which follows screen refresh timing, including ProMotion. **Drawable buffers** offers **3 (default)** or **2**. These choices apply to the next stream. Neither option is a measured performance recommendation for your device; compare playback smoothness and timing on the same device and stream before choosing.

iPhone and iPad do not provide the Mac's separate VSync switch: the underlying `CAMetalLayer.displaySyncEnabled` control is unavailable on iOS/iPadOS. **On decoded frame** does not disable display synchronization.

Statistics start hidden by default. In **Settings → Stream Statistics**, choose **Show statistics by default**, **Detail**, and **Position**, then tap **Save** to use those choices for subsequent streams. **Cancel** discards all settings edits. A three-finger tap or an in-stream control changes only the current stream; the next stream uses the saved default again. See [Stream statistics](https://github.com/NickMagic25/swiftlight/wiki/Stream-statistics) for panel contents and measurement limits.

Developer build, simulator and test instructions are in [Build and run](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/mobile.md#build-and-run) in the repository.

## Current scope and remaining validation

The mobile MVP includes real discovery, nonsecret saved-computer persistence, Keychain-backed identity and certificate pins, standard PIN pairing, authenticated application browsing with cover artwork, saved stream preferences, and the first full-screen streaming adapter. Bonjour is stopped in the background, cancelled host requests cannot publish into a newer selection, and input is released when the app loses focus or disconnects. Artwork requests pause during streaming and background work, and host changes clear the artwork cache.

Apollo OTP-link entry, on-screen gamepad controls, general hardware keyboard forwarding, and diagnostic export UI are not part of this mobile delivery. The physical keyboard shortcuts above control Swiftlight itself; the system keyboard and its accessory buttons send input to the host.

The [September 14 physical iPad checks](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/dev/mobile-stream-controls-2026-09-14.md) verified live statistics show/hide, local edge-swipe disconnect, settings persistence, and remote-quit confirmations. Physical iPhone streaming, audio/controller routes, interruption recovery, manual accessibility acceptance, and matched frame-to-display measurements remain separate checks. Compilation and simulator UI tests do not establish those results. Do not interpret the deployment target as evidence that iOS/iPadOS 27 was built or tested: that requires an installed, compatible Xcode SDK and runtime.

*The Apple design guidance reviewed for the mobile app is [in the repository](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/mobile.md#apple-design-guidance).*

---

<sub>Generated from [`docs/mobile.md`](https://github.com/NickMagic25/swiftlight/blob/92a5bfdace8c93d63b2e13b6373b203d0d89c641/docs/mobile.md) at revision `92a5bfdace8c`. Edit the repository source, not this page.</sub>
