# Record remote voice separately

Use Remote Voice Split to capture other players' voices on a separate OBS track.

## Installation

Install a release package through a compatible mod manager, or copy these files
from the package into the same plugin directory:

```text
Lethal Company/BepInEx/plugins/RemoteVoiceSplit/RemoteVoiceSplit.dll
Lethal Company/BepInEx/plugins/RemoteVoiceSplit/RemoteVoiceSplit.AudioHost.exe
Lethal Company/BepInEx/plugins/RemoteVoiceSplit/RemoteVoiceSplit.AudioHost.exe.config
```

Do not rename or separate these files. Do not copy build-time BepInEx,
Harmony, Unity, game, or .NET reference assemblies.

## OBS setup

1. Start Lethal Company and wait for the audio-host window to appear.
2. In OBS, add an **Application Audio Capture (BETA)** source.
3. Select the window named **Lethal Company Remote Voice Split**.
4. Capture `Lethal Company.exe` separately for game audio.
5. In Advanced Audio Properties, assign the two sources to different recording
   tracks.

Disable global Desktop Audio or otherwise exclude duplicate monitoring when it
would record the same sounds a second time. The companion process renders to
the current Windows multimedia default output, so players still hear remote
voice normally. Its OBS-selectable window remains available across temporary
audio-device or connection recovery while Lethal Company keeps running.

## Configuration

BepInEx creates
`BepInEx/config/com.aoirint.remotevoicesplit.cfg` after the first launch.

| Setting | Default | Behavior |
| --- | --- | --- |
| `General.Enabled` | `true` | Separates remote voice. Set it to `false` to keep remote voice on the normal game output. |
| `General.FallbackToGameOutput` | `false` | Keeps remote voice silent when separate output is unavailable. Set it to `true` to use the normal game output during those failures. |

Either setting can place remote voice in the game-audio track. Changes made
through a BepInEx configuration UI apply to the next voice block. Disabling
the mod keeps its process-lifetime routing infrastructure available, so it can
be enabled again without restarting the game. The mod does not watch direct
edits to the generated configuration file.

## Troubleshooting

- **The audio-host window does not appear:** keep all three installed files
  together and inspect `BepInEx/LogOutput.log` for
  `com.aoirint.remotevoicesplit`. Remote voice is silent with the default
  fallback setting until the host is available.
- **OBS shows the window but receives no voice:** join a lobby with another
  player, confirm that the source targets `RemoteVoiceSplit.AudioHost.exe`, and
  check that the source is not muted.
- **Remote voice remains in the game source:** confirm that
  `General.Enabled` is `true` and `General.FallbackToGameOutput` is `false`.
- **Remote voice is duplicated:** avoid capturing global Desktop Audio
  alongside both application sources, and remove other voice-routing mods
  while testing.

Include the package version, Lethal Company build, configuration, and relevant
log entries when [reporting a problem](../../CONTRIBUTING.md#reporting-issues).
