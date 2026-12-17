# Video settings

These settings are under `Settings > Morphe > Playback > Video` in patched YouTube. They
are grouped into `Quality`, `Playback speed`, `Audio`, `Picture` and `Playback` categories.
Playback fixes such as `Spoof video streams` are under `Miscellaneous > Advanced` and are
covered in [common troubleshooting steps](../troubleshooting-common-steps.md).

## Quality

| Setting | What it changes |
| --- | --- |
| `Default video quality on mobile network` | The video quality used when starting a video on mobile data |
| `Default video quality on Wi-Fi network` | The video quality used when starting a video on Wi-Fi |
| `Remember video quality` | Applies your last manual quality selection to future videos instead of letting the app choose |
| `Quality change notifications` | Shows a notification when a new default quality is saved |
| `Show Quality button` | Adds a Quality button to the player. Tap and hold it to reset to the default quality |
| `Show resolution on Quality button` | Shows the resolution, such as `1080`, instead of a label such as `FHD` |

## Playback speed

| Setting | What it changes |
| --- | --- |
| `Default playback speed` | The speed used when a video starts |
| `Remember playback speed` | Applies your last manual speed selection to future videos |
| `Speed change notifications` | Shows a notification when a new default speed is saved |
| `Show Playback speed button` | Adds a speed button to the player. Tap and hold to reset the speed to default |
| `Tap Playback speed button to cycle speeds` | Makes a tap cycle through the configured speed list, while tap and hold opens the speed menu |
| `Playback speed button speeds` | The list of speeds used by the cycle button, one per line |
| `Channel speed whitelist` | Videos from listed channels always play at `1.0x` speed |
| `Speed whitelist in flyout menu` | Adds a flyout item to add the current video's channel to the speed whitelist |

## Audio

| Setting | What it changes |
| --- | --- |
| `Force original audio language` | Always plays the video's original audio track instead of an auto-dubbed translation |
| `Disable DRC audio` | Plays the original audio stream instead of the compressed dynamic range version |
| `Skip silence` | Skips silent pauses in video audio |
| `Minimum pause length` | Only pauses at least this long are shortened by Skip silence. Takes effect when the next video starts |

## Picture

| Setting | What it changes |
| --- | --- |
| `Edit video effects` | Opens the list of video effects (shader code) where you can change, rename, delete or add effects |
| `Disable HDR video` | Pretends the device does not support HDR so non-HDR streams are offered |
| `Force HDR video` | Forces the app to treat this device as HDR-capable |
| `Video codec` | Chooses which video codecs (such as VP9 or AV1) are allowed or preferred when YouTube offers multiple streams |

## Playback

| Setting | What it changes |
| --- | --- |
| `Playback buffer size` | Controls how much video is preloaded ahead to reduce buffering or save mobile data |
| `Remember live stream playback position` | Remembers your playback position in an ongoing live stream and resumes from there instead of jumping to the live edge |

## Related settings under Miscellaneous > Advanced

These playback settings live outside `Playback > Video`, but are often needed while tuning
playback:

| Setting | What it changes |
| --- | --- |
| `Spoof video streams` | Requests a compatible video stream client to fix videos that will not play, keep loading or show a playback error. `Default client` chooses which client is spoofed |
| `Spoof device dimensions` | Pretends the screen has a larger resolution so YouTube offers 1440p and 4K qualities. May cause stuttering or higher battery use |
| `Debug logging` | Enables Morphe debug logs, needed for `Feature flags manager` and bug reports |
