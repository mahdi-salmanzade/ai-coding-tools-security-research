# Inside Seven AI Coding Tools: A macOS Security Teardown

**Research by [@mahdi-salmanzade](https://github.com/mahdi-salmanzade) · August 30, 2026**

I started this research with a simple question: when an AI coding tool can run commands, inspect files, control desktop apps, or bundle code capable of updating connected hardware, what am I actually trusting?

To find out, I took apart three macOS desktop apps and four npm-distributed command-line tools from OpenAI, Anthropic, xAI, Cursor/Anysphere, and Moonshot AI. I checked their trust chains, install behavior, embedded capabilities, telemetry destinations, Electron hardening, and source-map exposure.

This is a point-in-time analysis of the exact versions and hashes listed below. It is not a blanket verdict on every release from these vendors.

The repository's [verification record](VERIFICATION.md) contains the environment, complete DMG hashes, signer identities, and the commands used to re-check them without redistributing vendor artifacts.

## The short version

I found no indicators of tampering, malware, backdoors, leaked credentials, or recoverable first-party source maps using the checks described here. All of the native artifacts I expected to be signed were signed by the corresponding vendor.

The more useful findings were less dramatic, but more practical:

1. The desktop app named **Grok Bot** was signed by **Anysphere**, contained Anysphere packages, and was configured to use Cursor infrastructure despite its Grok/xAI branding. The npm package `@xai-official/grok`, despite its slightly suspicious-looking name, installed a native payload carrying a genuine xAI signature.
2. **Claude Desktop had the strongest measured fuse and App Transport Security configuration** of the three desktop apps. Codex and Grok Bot left several fuses at their permissive defaults, including `RunAsNode`.
3. All four npm CLIs used straightforward install paths. I found no download-and-execute chains, obfuscated lifecycle scripts, or attempts to collect environment secrets.
4. Codex Desktop included a Work Louder hardware integration for a narrow set of USB devices. Its bundled device library contained ESP32 programming and firmware-download code, although I found no call path from the Codex application to those programming APIs in this build.

## What I analyzed

### Desktop applications

| App | Version | Bundle ID | Signer | Team ID |
|---|---:|---|---|---|
| ChatGPT / Codex | 26.825.41651 | `com.openai.codex` | OpenAI OpCo, LLC | `2DC432GLL2` |
| Grok Bot | 0.30.0 | `com.anysphere.sand` | Anysphere Incorporated | `DCNK4UB866` |
| Claude Desktop | 1.40609.0 | `com.anthropic.claudefordesktop` | Anthropic PBC | `Q6L2SF6YDW` |

### npm command-line tools

| Package | Version | Payload |
|---|---:|---|
| `@anthropic-ai/claude-code` | 2.1.251 | Anthropic-signed native binary |
| `@openai/codex` | 0.151.0 | OpenAI-signed native binary |
| `@moonshot-ai/kimi-code` | 0.39.1 | JavaScript bundle from Moonshot AI |
| `@xai-official/grok` | 1.0.13 | xAI-signed native binary |

## How I approached the teardown

For each desktop app, I recorded the download provenance and SHA-256 hash, checked the Developer ID signature and notarization status, mounted the DMG read-only, and ran a strict deep signature verification against the application bundle. I also reviewed its entitlements, `Info.plist`, provisioning data, Electron fuses, ASAR integrity record, bundled dependencies, network destinations, telemetry SDKs, source maps, and common secret patterns.

For the npm packages, I used `npm view` and `npm pack` before installation. That let me inspect each tarball and its top-level lifecycle scripts without executing package code. Only after reviewing those scripts did I install each CLI under a separate prefix, verify any native binary signature, and run a version smoke test. These prefixes kept the package trees separate, but they were not OS-level sandboxes; Grok's installer also wrote its payload under `~/.grok` as designed.

One ASAR detail is worth calling out. Electron's `ElectronAsarIntegrity.hash` covers the serialized ASAR header, not the entire `app.asar` file. A whole-file SHA-256 will therefore differ by design. I verified the header hash using the format Electron expects.

## Desktop trust chains

| App | DMG SHA-256 | Gatekeeper / notarization | Deep signature check | ASAR integrity |
|---|---|---|---|---|
| ChatGPT / Codex | `58351d043470c641241c853872140eaca0256d8b2d6908975153349dfb6e0c1f` | Accepted | Valid | Matched (`e5a9c8f3…`) |
| Grok Bot | `255116458e104203f045a21e5310161f3600eb751c06879a6efe3487f08fd53e` | Accepted | Valid | Matched (`81dcb095…`) |
| Claude Desktop | `ebbe3bb2da3a02d27ffbf2de1991855996bafee848197f593f2d2d3470ac3f7a` | Accepted | Valid | Matched (`f888250e…`) |

All three samples passed the local authenticity and integrity checks I performed. That means their signed contents matched what the named developers shipped; it does not, by itself, prove that every behavior is safe or desirable.

## Finding 1: the Grok Bot label did not tell the whole story

The most surprising result was not a vulnerability. It was a mismatch between the app's branding and the provenance signals in the artifact.

The app presented itself as “Grok Bot” and used “SpaceXAI” branding, while the artifact itself carried several clear Anysphere identifiers:

- The app was signed by **Anysphere Incorporated**, with Team ID `DCNK4UB866`.
- Its bundle ID was `com.anysphere.sand`.
- Its package metadata pointed to `https://cursor.com`.
- Its internal packages used the `@anysphere/*` namespace.
- The bundle's hard-coded default backend endpoint was `https://api2.cursor.sh`, with updates and other services also tied to Cursor infrastructure.

The build included Grok-oriented model names and features, including voice and Slack-related components. Static endpoint discovery does not prove which service handles every request, but it does show that a user should not infer an xAI-only data path from the “Grok” label.

The command-line package was the opposite case. The npm scope `@xai-official` initially looked like the sort of name a package impersonator might choose. Its provenance held up under scrutiny: the publisher was `security@x.ai`, the native binary carried X.AI Corporation's Developer ID (`5Y6N3AJ54S`), and the package documentation linked to xAI-owned domains.

The lesson is simple: branding is not a trust chain. Signers, bundle identifiers, publishers, and network destinations are.

## Finding 2: Claude Desktop made better use of Electron's hardening controls

Electron applications ship with configurable fuses that can remove risky runtime behavior at build time. The three desktop apps made very different choices.

| Electron fuse | Codex | Grok Bot | Claude Desktop |
|---|---|---|---|
| `RunAsNode` | Enabled | Enabled | **Disabled** |
| `EnableNodeCliInspectArguments` | Enabled | Enabled | **Disabled** |
| `EnableNodeOptionsEnvironmentVariable` | Enabled | Enabled | **Disabled** |
| `EnableEmbeddedAsarIntegrityValidation` | Disabled | Disabled | **Enabled** |
| `OnlyLoadAppFromAsar` | Disabled | Disabled | **Enabled** |
| `EnableCookieEncryption` | Disabled | Disabled | **Enabled** |

Claude was the only app in this sample that disabled the Node-oriented entry points, required embedded ASAR validation, restricted loading to the packaged ASAR, and enabled cookie encryption.

Why does `RunAsNode` matter? If an attacker already has the ability to execute code as the logged-in user, an Electron helper with this fuse enabled can potentially be repurposed as a Node runtime. Code launched through that helper may inherit the app's signature identity and some permissions the user previously granted it, such as camera, microphone, file access, or Apple Events automation.

I verified the fuse configuration, but the runtime proof of concept for permission inheritance was inconclusive in these builds. This should therefore be read as a potential local permission-reuse path and a defense-in-depth gap, not a confirmed exploit, a remote-code-execution bug, or an initial foothold. It still matters because agentic desktop apps may receive unusually broad permissions. Codex's packaged `package.json` listed Electron Forge's fuse plugin among its build dependencies, so the build was at least configured with access to the relevant control.

## Finding 3: broad capability was common, but the designs differed

These applications are powerful by design. A long entitlement list is not proof of malicious behavior, but it is part of the threat model.

### ChatGPT / Codex Desktop

The outer Codex app declared or enabled access related to the camera, microphone, calendar, reminders, Apple Events, JIT, and unsigned executable memory. App Transport Security allowed arbitrary loads, and a nested Codex Service helper disabled library validation. Its local execution stack included the native Codex agent, `node-pty`, ripgrep, a code-mode host, and a bundled Node 24 runtime used by computer-control features.

I also found references to several analytics and product services, including Statsig, Segment, Sentry, Amplitude, Datadog, Braze, VGS, and Mapbox, alongside OpenAI-owned API and update endpoints. I did not find hard-coded credentials or inline source maps.

#### The Work Louder integration

Codex bundled `@worklouder/device-kit-oai`, a proprietary integration for Work Louder's OpenAI-branded input hardware. Underneath it were `node-hid`, `serialport`, and `esptool-js`.

The component was loaded only when the corresponding hardware service was needed. Its HID filter targeted Espressif vendor ID `0x303A`, a small set of Work Louder product IDs, and vendor-defined HID usage page `0xFF00`. Normal keyboards use usage page `0x07`, so the implementation I reviewed was not positioned to monitor ordinary keyboard input.

The active Codex service imported communication, RPC, lighting, and device types. It could control per-conversation lighting and report the focused app to the connected device, subject to macOS Input Monitoring permission. I did not identify a reference from Codex code outside `node_modules` to the library's firmware-programming or eFuse-reading APIs.

Those APIs were still present in the bundled `wl-device-kit` dependency. Its release helper could retrieve firmware from the Work Louder GitHub organization, while its programmer could read ESP32 eFuses and flash images. The path used transfer and image checksums, but I did not find an independent publisher signature or pinned release digest authenticating the firmware. In this build, that is a latent supply-chain capability rather than an observed Codex firmware-update path.

### Grok Bot

The outer Grok Bot app used a comparatively small set of declarations and entitlements: Apple Events, JIT, camera, and audio input. App Transport Security allowed arbitrary loads, and its four nested Electron helpers enabled unsigned executable memory and disabled library validation. The app could run local commands through Anysphere's execution and MCP components, and it ran as a normal, unsandboxed Developer ID application.

Its embedded client identifiers and Statsig SDK key appeared to be publishable client-side values, not server credentials. I found no leaked secrets.

### Claude Desktop

Claude had the strongest measured fuse configuration and enforced App Transport Security. That advantage was specific rather than universal: its Plugin helper enabled unsigned executable memory and disabled library validation, while its GPU and Renderer helpers allowed JIT. The bundle strongly indicated that computer-use components were designed to run in a dedicated virtualized environment: it contained architecture-specific VM images, a sandbox profile, helper binaries, and Apple's virtualization entitlement.

The app also shipped bundled GitHub and Microsoft 365 MCP servers, a Chrome native-messaging host, and native Claude components. It declared access related to the camera, microphone, Bluetooth, USB, location, photos, speech, local network, common user folders, and Apple Events; whether those capabilities are granted remains under macOS and user control. Enterprise Microsoft sign-in support brought additional MSAL and keychain integration.

Those capabilities substantially expand what the app can do. Two private-key-looking strings from the static scan were false positives: one was a test key in a JOSE dependency, and the other was code that parses and serializes OpenSSH key formats.

## Finding 4: the npm installers were uneventful in the best way

Three of the four CLIs used the increasingly common pattern of a small npm wrapper plus a platform-specific binary delivered through `optionalDependencies`. Kimi Code was the exception: its product code shipped as a JavaScript bundle.

Their install behavior was straightforward:

- **Claude Code:** `install.cjs` detected the platform and hard-linked or copied the sibling native binary over the command stub. It did not make a network request or evaluate downloaded code.
- **Codex:** there were no lifecycle scripts. Its JavaScript entry point simply launched the platform binary.
- **Kimi Code:** the post-install script only handled a global-install edge case, renaming a recognized legacy Python shim so the npm command could own the `kimi` name. It did not download anything or modify unknown files.
- **Grok:** the post-install script decompressed its bundled binary into a versioned directory under `~/.grok/bin`, updated a symlink, and recorded the npm installer in its config. Shell-completion changes were opt-in.

I searched the install paths for common supply-chain warning signs: shell downloaders, webhook or paste-site exfiltration, encoded evaluation, environment-variable harvesting, and silent shell-profile edits. I found none. The few suspicious-looking command strings were documentation or help text, not executed code.

All four tools passed a basic version smoke test:

```text
claude 2.1.251
codex-cli 0.151.0
grok 1.0.13
kimi 0.39.1
```

## Source maps and source exposure

I found no first-party `.map` files and no inline base64 source maps in the desktop or CLI product code.

| Target | Shipped `.map` files | Inline maps | Dangling references |
|---|---:|---:|---:|
| Claude Code CLI | 0 | 0 | 0 |
| Codex CLI | 0 | 0 | 0 |
| Grok CLI | 0 | 0 | 0 |
| Kimi Code CLI | 20 vendored maps | 0 | Vendored dependencies only |
| Codex Desktop | 0 | 0 | 5,095 |
| Claude Desktop | 0 | 0 | 150 |
| Grok Bot | 0 | 0 | 0 |

The Kimi maps belonged to public, vendored open-source libraries such as `node-pty` and `get-caller-file`; its own application bundle remained minified and unmapped. The desktop dangling-reference counts cover the first-party application JavaScript reviewed for this comparison and exclude vendored `node_modules` and unrelated resource trees.

The thousands of `sourceMappingURL` comments in the desktop bundles pointed to files that were not present. A dangling comment does not contain the referenced original map content, although the shipped and often minified JavaScript remains inspectable. There is a separate, server-side possibility that a vendor could accidentally host the missing maps on a CDN, but nothing in the local artifacts demonstrated that.

## What I would change

For vendors:

- **OpenAI and Anysphere:** disable `RunAsNode`, Node environment options, and CLI inspection; enable embedded ASAR validation, ASAR-only loading, and cookie encryption where compatibility allows.
- **Work Louder:** have the programming library verify firmware with a vendor-controlled cryptographic signature before flashing.
- **Anysphere:** clearly identify the operating and data path associated with the Grok Bot build.

For users and security teams:

- Use the code signer, package publisher, and observed endpoints as evidence to verify against the product's own disclosures.
- Re-check signatures and hashes after every update; these findings do not automatically carry forward.
- Grant camera, microphone, Apple Events, USB, and broad file access only when the corresponding feature needs them.
- Review npm lifecycle scripts before installation, especially when a package downloads or unpacks native code.

## Limits of this research

This was a local, mostly static analysis. It covered the artifacts on disk, their signatures, packaged code, metadata, and obvious network destinations. It did not include source-code access, vendor infrastructure testing, authenticated API testing, full native-binary reverse engineering, or a long-running capture of every possible runtime request.

“No evidence found” should be read literally. It means the checks described here did not reveal a problem in these samples; it is not a mathematical guarantee that a sufficiently hidden behavior could not exist.

I have not included vendor binaries, extracted application bundles, or npm tarballs in this repository. They remain the property of their respective vendors and can change between releases.

## Final takeaway

The provenance evidence was consistent with first-party distribution for all seven samples, with Developer ID signatures providing the strongest evidence for the native artifacts. The more important differences emerged after provenance was established: whose signer and infrastructure appeared in the build, which permissions it might be able to reuse, how its runtime was hardened, and which privileged capabilities its dependency tree contained.

That is the standard I would use for any agentic development tool. “Is it malware?” is only the first question. “What can it do, whose infrastructure does it trust, and what happens if one layer is compromised?” is where the useful security review begins.

---

If you reproduce or extend this work, please include the exact artifact version, SHA-256 hash, architecture, and analysis date. Small release changes can materially alter the result.
