# Lumen Legion

**Windows lighting controls for one or two Tapo L535B bulbs.** Match both lights to a single colour, give each side of the room its own look, or let brightness and white temperature change through the day.

[Download from GitHub Releases](https://github.com/ccardbordbox-source/lumen-legion/releases) · [Report a problem](https://github.com/ccardbordbox-source/lumen-legion/issues)

## Get started

1. On a Windows 10 or 11 PC with .NET Framework 4.8, open the latest release and download **DJ-Sambo.exe**. This is Lumen Legion’s original update filename. If you received **Lumen-Legion.exe** directly, use that copy instead. Keep the EXE in a writable folder.
2. Open the app in **Preview**. Try the colour wheel or choose a scene. The preview does not change any lights.
3. Connect the PC to the same local network as the bulbs. Open **Bulbs → Discover**. Check the IP and MAC against the Tapo app before adding each bulb. If discovery comes up empty, choose **Connect** and enter the addresses manually.
4. Enter the bulb owner’s Tapo email and password in the app. Connect each bulb separately. The first connection reads the current settings.
5. Choose **Control** for a single bulb or **Control both** for matching colours. For a two-tone room, open **Duets** and try **Wolf & fire**.

## Explore the studio

| Tab | What you can do |
| --- | --- |
| **Studio** | Pick a colour by wheel or hex code, tune white light from 2500 to 6500 K, adjust brightness and save up to 24 scenes. |
| **Bulbs** | Discover local Tapo lights, check each connected bulb and choose which lights respond. |
| **Duets** | Apply two different colours at once. Each scene shows which colour goes to each bulb. |
| **Rhythm** | Set six daily phases for Auto Biorhythm. Choose gradual transitions or changes at fixed times. |
| **Energy** | Request a snapshot of watts and kWh reported by each bulb. Enter a flat tariff in pence per kWh to estimate today's energy cost. |

**Mixer** blends two scenes using a manually chosen BPM. **Colour cycle** rotates through hues. **Sleep timer** switches off the selected lights after a delay.

Keep the PC awake, the app open and the bulbs connected for timers and effects. Auto Biorhythm follows the PC’s clock. The app saves the schedule locally and you start it each session. Manual adjustments stop the rhythm.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Toggle power |
| 1–6 | Apply a built-in scene |
| + / − | Adjust brightness by five percentage points |
| F5 | Refresh the selected bulb or group |
| Esc | Close a panel |

## Updates and privacy

Select **Update** to check GitHub. If a new version is available, select **Update & restart**. The app verifies the publisher’s signed manifest and the download, keeps a backup and restarts in preview. Sign in again to reconnect. The Windows EXE itself is not Authenticode-signed.

Bulb control uses the local network. The app does not save your Tapo email or password. Saving each bulb’s IP and MAC is optional. Use **Settings** to forget saved addresses. Preferences, scenes and the rhythm schedule stay under `%LOCALAPPDATA%\DJSambo`.

## Troubleshooting

- **No lights found** — Check the wall switch and network. A guest network or Wi-Fi extender can prevent discovery. Try the current IP and MAC from Tapo.
- **HTTP 403** — Verify the address and review [TP-Link’s Third-Party Compatibility guidance](https://www.tp-link.com/us/support/faq/4416/) before changing that setting.
- **Only one light changed** — Open **Bulbs** and check both connections. The two lights can respond independently.
- **Missing energy data** — A dash means the bulb did not supply a reading. Rolling 30-day usage and calendar-month usage are shown separately. Estimates exclude standing charges.

When reporting a problem, include the app version, bulb model, firmware and the steps that led to the issue. Leave out passwords, sign-in codes, network addresses and personal details.
