PyroWave is an intra-frame GPU wavelet codec supported by compatible Vibepollo hosts. It uses substantially more bandwidth than HEVC or AV1 and is intended for a fast wired LAN. Swiftlight decodes PyroWave directly with the pinned `Dependencies/pyrowave` submodule from your fork’s `codex/metal-improvements` branch and uses the shared Metal rendering path on Mac, iPhone and iPad. HEVC and AV1 continue through `MoonlightAppleVideo`. Device availability is checked before connecting; physical-device streaming and performance still require their own validation.

## Choose PyroWave

1. Pair with a Vibepollo host that advertises PyroWave support.
2. Open **Settings → Video → Codec** and choose **PyroWave (wired LAN)**. Automatic continues to select HEVC or AV1.
3. Choose **Chroma sampling**: **4:2:0** uses less bandwidth; **4:4:4** keeps more color detail and can improve text clarity.
4. Choose **HDR**. Automatic requests the selected chroma profile's 10-bit HDR format only when the host, Metal decoder and destination display support it. On requires that format. Off requests the 8-bit SDR format. Enable HDR on the host before connecting.
5. Save the settings and start or resume an application.

An unavailable PyroWave profile produces an error. Swiftlight preserves your explicit codec and chroma choices rather than starting a different format. Existing installations retain their codec preference and default to 4:2:0 when the new chroma setting is absent.

The codec has no embedded bitstream version. The supported Vibepollo protocol advertises bitstream identifier `186f0393` in its RTSP description; an incompatible identifier cannot be treated as a compatible stream. See the host's [PyroWave protocol](https://github.com/Nonary/Vibepollo/blob/master/docs/pyrowave-protocol.md) and the [upstream codec](https://github.com/Themaister/pyrowave).

## Set the bandwidth budget

Automatic PyroWave bitrate targets 1.6 bits per pixel for 4:2:0 SDR, scales with resolution and frame rate, multiplies the budget by 1.6 for 4:4:4 and by 1.15 for HDR, and limits the request to 20–900 Mbps. At 1920 × 1080 and 60 FPS, this requests about 199 Mbps for SDR 4:2:0 or 366 Mbps for HDR 4:4:4. These are requested budgets, not measured link capacity, picture quality or latency results.

For a faster wired link, turn off **Automatic bitrate** and enter a manual value up to **10000 Mbps**. The slider covers the first 1000 Mbps; the numeric field supports the full range. Leave room for packet overhead, audio, loss recovery and other traffic. A host's routed transmit-link speed describes its local interface and does not establish end-to-end throughput. Ethernet alone does not guarantee that a requested bitrate will arrive without loss.

Start at a conservative resolution, frame rate and bitrate. Raise one value at a time while checking network loss, decode cadence and confirmed presentation in the [statistics panel](https://github.com/NickMagic25/swiftlight/wiki/Stream-statistics). Compare controlled runs on the same host, device, route and display mode before making a latency or quality claim. A simulator or an offscreen Metal test does not establish live streaming performance.

Native decoder build settings, latency investigations, settings design and the Metal implementation are described in the full [PyroWave guide](https://github.com/NickMagic25/swiftlight/blob/d528f44b3d115a088b06162cb02ab8467a197474/docs/pyrowave.md) in the repository.

---

<sub>Generated from [`docs/pyrowave.md`](https://github.com/NickMagic25/swiftlight/blob/d528f44b3d115a088b06162cb02ab8467a197474/docs/pyrowave.md) at revision `d528f44b3d11`. Edit the repository source, not this page.</sub>
