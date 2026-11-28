# DBCxCAPTURE

Network Packet Capture & Analyzer. Native Android, Kotlin, XML layouts + ViewBinding.
Package `com.dbcxcapture`, minSdk 24, targetSdk/compileSdk 34.

> **Build status: NOT built or run.** The environment this project was written in had no Android
> SDK, Gradle or network access. Nothing here has been compiled, unit-tested or launched on a
> device. Run the commands below first and fix any compiler messages. Static checks that were run:
> every XML file is well-formed, every `@string/@color/@drawable/...`, `R.*` and ViewBinding
> reference resolves to a defined resource/id.

## How capture works (and what is unverified)

* `VpnService` + foreground service, user consent through the system VPN dialog.
* Per-app allow-list (`addAllowedApplication`): only the selected app goes through the tunnel;
  all other apps are untouched.
* A TUN device does not forward traffic by itself. `PacketForwarder` is a **user-space relay**:
  UDP via protected `DatagramChannel`s, TCP via a small local TCP endpoint + protected
  `SocketChannel`s. **It is experimental and has not been tested on a device.** If it misbehaves,
  the target app may lose connectivity while capturing; stop the capture to restore it.
* No TLS interception or decryption, ever. Encrypted traffic is shown as captured (ciphertext).
* No fake or simulated packets exist anywhere in the code.

### Direction definition
Seen from the captured app: **C2S** = packet the app sent (read from the tunnel);
**S2C** = data delivered to the app from the remote server (written to the tunnel).
Control packets synthesized by the local TCP endpoint (SYN-ACK, pure ACK, FIN, RST) never existed
on the wire and are **not recorded**. S2C TCP segments are re-segmented locally (<= MSS 1360), so
their sizes/sequence numbers can differ from the wire.

### Packet / file format
Exactly the 11 fields from the spec; `.dcap` = `{"packets":[...]}`.
`timestamp_us` = microseconds since the Unix epoch. `payload_hex` is empty unless payload
collection is enabled in Settings (off by default). `payload_size > 0` with empty `payload_hex`
means *not collected*; `payload_size == 0` means *no payload*. `raw_hex` holds header bytes only
unless payload collection is on. `plain_hex` is reserved for decoders and is always `""` from capture.
Saved in app-private storage (`filesDir/captures`, no storage permission); export uses the
system file picker.

### Classification
`HTTP` only when a real HTTP/1.x request line or status line is seen in the payload (the payload
is inspected in memory only), and then only for payload-carrying packets of that flow.
Filter semantics: HTTP = HTTP only; TCP = all TCP (including HTTP); UDP = all UDP; ALL = everything.

## Decoder module (optional)
`decoder/` has only generic contracts: `PacketDecoder`, `DecodeResult`, `MessageIdManager`,
`DecoderRegistry`. Empty by default; the app works without any decoder. No game-specific IDs,
protocol knowledge or decryption are included.

## Not implemented / limitations
* IPv4 only (IPv6, IP fragments, ICMP and non-TCP/UDP protocols are not forwarded; they are
  counted and shown as "not forwarded"). UDP replies larger than the MTU are dropped (counted).
* TCP options (window scaling, SACK, timestamps) are not negotiated; no retransmission logic.
* Packet buffer keeps the newest 20,000 packets in memory.
* Optional images live in `res/drawable-nodpi/` (downscaled copies of yours). Missing images fall
  back to vector placeholders (`ph_*.xml`) at runtime; put replacements in `drawable-nodpi/`.
* `ic_home` and `ic_search` are not used on screen (the dashboard has a single screen).
* The STOP artwork you supplied is a wide pill, so STOP is pill-shaped rather than circular.
* Free Fire package names: `com.dts.freefireth`, `com.dts.freefiremax` (edit `TargetApps.defaults`).

## Build (Android Studio)
1. Android Studio Koala or newer (JDK 17 bundled). Open the `DBCxCAPTURE` folder.
2. Let Gradle sync (needs internet once; Gradle 8.7, AGP 8.5.2, Kotlin 1.9.24).
3. Run on a physical device (API 24+). Emulators work for UI but VPN testing is better on hardware.

Command line (needs JDK 17 + Android SDK, `ANDROID_HOME` set):
```
gradle wrapper --gradle-version 8.7     # once; creates gradlew
./gradlew testDebugUnitTest
./gradlew assembleDebug                  # app/build/outputs/apk/debug/app-debug.apk
```

## Use
Pick Free Fire / Free Fire MAX (must be installed) -> START -> accept the VPN dialog -> use the
app -> STOP -> Save Capture. Android 13+ asks for notification permission; capture still works if denied.

## Layout
```
app/src/main/java/com/dbcxcapture/
  MainActivity.kt
  ui/       MainScreen, MainViewModel, PacketAdapter, PacketDetails, AppSelector,
            CaptureControls, SavedCaptureAdapter, PacketFilter
  capture/  CaptureService, VpnController, AppFilter, CaptureState, PacketForwarder,
            PacketRecorder, PacketStore, PacketBuilder, HttpDetector, TunConfig, CaptureSettings
  parser/   IpParser, TcpParser, UdpParser, DnsParser, Checksum
  decoder/  DecoderInterface, DecodeResult, MessageIdManager, DecoderRegistry
  model/    Packet, CaptureFile
  storage/  CaptureManager, CaptureRepository
  exporter/ JsonExporter
  util/     Hex, Format, OptionalAsset
app/src/test/  JVM unit tests (model, parsers, storage, filters, store, recorder)
```
