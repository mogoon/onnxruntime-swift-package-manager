# Mirror

`microsoft/onnxruntime-swift-package-manager` was removed from GitHub in November 2026, and `download.onnxruntime.ai` stopped resolving.

- `main` = upstream commit `b7fb7f7dea8a2469e6335d95a61b8f36d0dc83b2` ("Update ORT to 1.24.2 (#43)"), plus one commit.
- That commit only changes the two `binaryTarget` URLs to this repo's `assets-1.24.2` release. The SHA-256 checksums are the upstream values:
  - `pod-archive-onnxruntime-c-1.24.2.zip`: `f7100a992d2a8135168c8afd831e6a58b465349101982aa58b3e11d36e600b54`
  - `pod-archive-onnxruntime-extensions-c-0.13.0.zip`: `346522d1171d4c99cb0908fa8e4e9330a4a6aad39cd83ce36eb654437b33e6b5`

SwiftPM verifies these checksums, so it only accepts files identical to the original Microsoft releases.
