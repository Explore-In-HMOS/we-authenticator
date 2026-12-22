# We Authenticator App

HarmonyOS smart watch codelab for Crypto Architecture Kit random numbers. A menu opens three tools: a strong password generator (length up to 12, optional uppercase, digits and special characters), a digit code generator (length up to 12, default 6, regenerated every 60 seconds) and a QR code generator that encodes a random 6-digit value and regenerates it on demand. Codes are random values, not RFC 6238 TOTP codes, so they cannot be used with a real 2FA service. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder in `Index.ets` |
| SDK | HarmonyOS 5.1.0(18), compatible only (no `targetSdkVersion` in `build-profile.json5`) |
| Kits | Crypto Architecture Kit (`cryptoFramework.createRandom`, `generateRandom`), ArkUI (`QRCode`, `Checkbox`), Ability Kit, Performance Analysis Kit, Core File Kit (backup ability only) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/pages/`.

| Path | Role |
|---|---|
| `Index.ets` | Entry page: menu with three buttons, hosts `Navigation` and the `PagesMap` builder (`StrongPassGenerator`, `DigitGenerator`, `QRCodeGenerator`) |
| `StrongPassGenerator.ets` | Character set built from the checkboxes; one random byte per character |
| `DigitGenerator.ets` | Digits from random bytes; `setInterval` of 60 s, cleared in `aboutToDisappear` |
| `QRCodeGenerator.ets` | 6 random digits shown with the ArkUI `QRCode` component |

## How the randomness works

- Each tool creates a `Random` instance, calls `setSeed` with the fixed bytes `[1, 2, 3]`, then `generateRandom(len)`.
- Bytes are mapped with `n % 10` or `n % chars.length`, which is slightly biased (256 is not a multiple of 10 or of most set sizes). Use rejection sampling if the sample is turned into a real password tool.
- Crypto Architecture Kit does not run in the previewer; use the emulator or a watch.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (README: 5.1.0.842); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never log or persist generated passwords or codes.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
