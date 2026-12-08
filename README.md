# KDNA Reader — Official Binary Releases

Official public distribution repository for signed and Apple-notarized **KDNA Reader** macOS desktop app binaries (Apple Silicon / `arm64`).

官方 **KDNA Reader** 桌面阅读器（macOS Apple Silicon，Developer ID 签名并已通过 Apple 公证）二进制发布仓库。

## About KDNA Reader

- **Permanently Free & Offline-First**: Bundles the canonical bilingual *AIKDNA Whitepaper* (`2.1.0`, `en` & `zh-CN`, 40 judgments, 5 sections, 54 relations, 6 conditional exceptions; also published standalone via [`aikdna/kdna-assets`](https://github.com/aikdna/kdna-assets/releases/tag/kdna-whitepaper-2.1.0) and [`dl.aikdna.com`](https://dl.aikdna.com/whitepaper/latest.json)) and opens any local public or password-protected Container `0.6.0` `.kdna` file completely offline without signing in.
- **Optional Free `AIKDNA ID`**: Enables multi-tab side-by-side comparison.
- **Platform**: macOS Apple Silicon (`aarch64-apple-darwin`). For Windows, Linux, Intel Mac, or AI Agent workflows, use the open-source CLI (`@aikdna/kdna-cli`) or browse static pages on [`aikdna.com/en/explore`](https://aikdna.com/en/explore).
- **Source & Open Protocol**: The KDNA open file format specification, schemas, conformance suites, Core/Read SDKs, official CLI, public `.kdna` works, and local-first workstation are open source at [`aikdna/kdna`](https://github.com/aikdna/kdna), [`aikdna/kdna-cli`](https://github.com/aikdna/kdna-cli), [`aikdna/kdna-skills`](https://github.com/aikdna/kdna-skills), [`aikdna/kdna-assets`](https://github.com/aikdna/kdna-assets), and [`aikdna/kdna-work`](https://github.com/aikdna/kdna-work). The KDNA Reader desktop application source repository remains private; this repository hosts public signed release binaries and SHA-256 checksums only.

## Latest Release

| Version | Build | Architecture | File | Bytes | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `0.3.8` | `34` | macOS Apple Silicon (`arm64`) | `KDNA-Reader-0.3.8-build34-arm64.zip` | `6,383,853` (`6.38 MB`) | `9719ecd8f831719ba43a7c9c34b6bdfe2f59bf22cedc3feb2473259333b78ffa` |

- Direct CDN download (`dl.aikdna.com`): [KDNA-Reader-0.3.8-build34-arm64.zip](https://dl.aikdna.com/reader/0.3.8/KDNA-Reader-0.3.8-build34-arm64.zip) · [latest.json](https://dl.aikdna.com/reader/latest.json)
- Download page: [aikdna.com/en/downloads](https://aikdna.com/en/downloads) · [aikdna.com/zh/downloads](https://aikdna.com/zh/downloads)
- GitHub Releases: [github.com/aikdna/kdna-reader-releases/releases](https://github.com/aikdna/kdna-reader-releases/releases)

## Verify Checksum & Code Signature (macOS)

```sh
# 1. Verify SHA-256 checksum
shasum -a 256 -c KDNA-Reader-0.3.8-build34-arm64.zip.sha256

# 2. Unzip and verify Apple Developer ID signature & Gatekeeper notarization
ditto -xk KDNA-Reader-0.3.8-build34-arm64.zip ./KDNA-Reader-App
codesign --verify --deep --strict --verbose=2 "./KDNA-Reader-App/KDNA Reader.app"
spctl --assess --type execute --verbose "./KDNA-Reader-App/KDNA Reader.app"
```

## Security & Support

- Security reporting: [`aikdna/kdna` SECURITY.md](https://github.com/aikdna/kdna/blob/main/SECURITY.md)
- Public documentation: [`aikdna/kdna`](https://github.com/aikdna/kdna)
