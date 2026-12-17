# Download settings

These settings are under `Settings > Morphe > Content > Downloads` in patched YouTube and
YT Music. For a short walkthrough of setting up an external downloader, see
[how to use an external downloader](../troubleshooting_questions.md#121-how-do-i-download-videos-or-music-with-an-external-downloader).

## Download mode

`Download mode` chooses what tapping the download button does:

| Mode | Behavior |
| --- | --- |
| `Default` | Uses the app's unmodified download behavior. This is the stock download button and may require the app's own subscription |
| `Download in-app` | Saves the video or song inside the app using its offline download storage |
| `Export to documents` | Downloads the video directly to a folder on your device without saving it in the app |
| `External downloader` | Opens an installed external downloader app with the link |

## YouTube

| Setting | What it changes |
| --- | --- |
| `Force flyout download menu item` | Adds a download item to the menus of feed videos that do not have one |
| `Show download in Shorts menu` | Adds a download item to the three-dot menu of the Shorts player |
| `Force 4K download availability` | Offers 1440p and 4K download qualities even if YouTube thinks this device cannot play them |
| `Preferred download audio language` | Picks the audio track to save when the video has a track in that language. Videos without one save the default track |
| `1080p not available` | Information row: if in-app downloads do not offer 1080p, turn on `Spoof device dimensions` in `Miscellaneous > Advanced` |
| `Export saved videos` | Opens the folder picker for exporting in-app saved videos to device storage. The in-app downloads flyout has an export action |
| `Show player overlay download button` | Adds a download button to the video player that opens your external downloader |
| `Downloader package name` | Which installed external downloader to open. YTDLnis is selected by default; choose from the list or enter another app's package name |
| `Quick download on tap` | Prompts to queue a download in the background when tapping the download button. Tap and hold to open the downloader normally. Works with YTDLnis and YTindir |
| `Mark downloads as watched` | Adds videos you download to your YouTube watch history |

## YT Music

| Setting | What it changes |
| --- | --- |
| `Show downloaded songs` | Shows `Downloaded` in song menus for downloaded songs, and makes the Download action ask to remove a downloaded song instead |
| `Force 4K download availability` | Saves 1440p and 4K downloads even if YouTube Music decides this device cannot play them |
| `Export downloads` | Opens the folder picker for exporting in-app saved songs and videos to device storage |
| `Use external downloader for Download menu` | Makes the `Download` option in song, album and playlist menus open your external downloader |
| `Downloader package name` | Which installed external downloader to open, as described above |

If the selected external downloader is not installed, or its package name is wrong, the
patched app shows a warning instead of opening the downloader.
