# Building from Source

Requires macOS 14 or later, Xcode 26 or later, and the reviewed **TelemetrySDK** checkout next to the repository (`../TelemetrySDK`, at the revision in `Documentation/telemetry-sdk-revision.txt`).

```sh
git clone https://github.com/Invernomut0/Kinetiq.git
cd Kinetiq
swift build
swift test
./scripts/build-app.sh   # universal, signed build/Kinetiq.app
```

`scripts/build-app.sh` produces a universal (arm64 + x86_64) app with the embedded screen saver. Tests that capture real windows need Screen Recording for the test host and are skipped otherwise.

Dependencies, packaging, analytics configuration and the source map: [docs/building.md](https://github.com/Invernomut0/Kinetiq/blob/main/docs/building.md).
