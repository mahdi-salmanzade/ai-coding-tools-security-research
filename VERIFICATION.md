# Verification record

This record keeps the independently reproducible provenance checks separate from the interpretive findings in the main report. It deliberately excludes application bundles, npm tarballs, extracted code, and other vendor-owned artifacts.

## Environment

```text
Analysis date: 2026-08-30
Operating system: macOS 26.6.2 (build 25G83)
Architecture: arm64
```

## Desktop artifacts

| Artifact | Version | Distribution / architecture | SHA-256 |
|---|---:|---|---|
| ChatGPT / Codex DMG | 26.825.41651 | OpenAI CDN; arm64 | `58351d043470c641241c853872140eaca0256d8b2d6908975153349dfb6e0c1f` |
| Grok Bot DMG | 0.30.0 | `downloads.cursor.com/grokbot/stable/darwin-arm64`; arm64 | `255116458e104203f045a21e5310161f3600eb751c06879a6efe3487f08fd53e` |
| Claude Desktop DMG | 1.40609.0 | `downloads.claude.ai/releases/darwin/universal`; universal | `ebbe3bb2da3a02d27ffbf2de1991855996bafee848197f593f2d2d3470ac3f7a` |

The following commands were rerun immediately before publication:

```sh
shasum -a 256 <artifact.dmg>
codesign --verify --verbose=2 <artifact.dmg>
codesign -dv --verbose=4 <artifact.dmg>
spctl -a -vv -t install <artifact.dmg>
```

Selected results:

| Artifact | Developer ID | Team ID | Gatekeeper result |
|---|---|---|---|
| ChatGPT / Codex | OpenAI OpCo, LLC | `2DC432GLL2` | Accepted; Notarized Developer ID |
| Grok Bot | Anysphere Incorporated | `DCNK4UB866` | Accepted; Notarized Developer ID |
| Claude Desktop | Anthropic PBC | `Q6L2SF6YDW` | Accepted; Notarized Developer ID |

The DMGs were then mounted read-only for bundle-level inspection. The `.app` bundles passed `codesign --verify --deep --strict` in the original analysis. The Electron ASAR header hashes matched the `ElectronAsarIntegrity` values embedded in each app's `Info.plist`.

## CLI native payloads

The native payload signatures were inspected with:

```sh
codesign -dv --verbose=4 <native-payload>
```

| Package | Payload identifier | Developer ID | Team ID |
|---|---|---|---|
| `@anthropic-ai/claude-code` 2.1.251 | `com.anthropic.claude-code` | Anthropic PBC | `Q6L2SF6YDW` |
| `@openai/codex` 0.151.0 | `codex` | OpenAI OpCo, LLC | `2DC432GLL2` |
| `@xai-official/grok` 1.0.13 | `xai-grok-pager` | X.AI Corporation | `5Y6N3AJ54S` |

`@moonshot-ai/kimi-code` 0.39.1 shipped its product code as JavaScript rather than a signed macOS native payload, so Developer ID verification did not apply to it.

## Reading these results correctly

A valid signature and notarization establish artifact provenance and integrity relative to the named developer. They do not prove that software is free of vulnerabilities or unwanted behavior. Likewise, a clean static pattern scan means that the inspected files did not contain the searched indicators; it is not an exhaustive malware proof.

Because no vendor binaries are stored here, reproduction requires obtaining the same versions independently and confirming that their hashes match before comparing results.
