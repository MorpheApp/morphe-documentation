# Common troubleshooting steps

Before reporting an issue in the [Morphe patches repository](https://github.com/MorpheApp/morphe-patches/issues), try the steps below. They answer most bug reports and help narrow down whether the cause is a specific patch, a feature flag, or the app itself.

## Try these first

- **Use the latest patches.** Patch and install the app again, see item [50](troubleshooting_questions.md#50-youtube-or-yt-music-playback-does-not-work).
- **Clear the app data.** Open Android's App info for the patched app and clear its storage. This resets the app and Morphe settings, so export your settings first, see item [113](troubleshooting_questions.md#113-how-do-i-backup-my-youtube-morphe-settings).
- **Try a different YouTube account.** If the issue only happens with one account, it is likely server-side or account-specific rather than caused by a patch.
- **Patch an older supported app version.** Sometimes a very recent app version has a bug the patches do not support yet. The oldest currently supported versions are listed in item [21](troubleshooting_questions.md#21-youtube-now-looks-different-and-i-want-the-old-ui). Always use the latest patches even with an older app version.
- **Turn on version spoofing.** In the patched app open `Settings > Morphe > Miscellaneous > Advanced > Spoof app version`. This makes the app tell the server it is an older version, which can restore the old UI and avoid server-side experiments.

## Find the patch causing an issue (Expert mode)

If the issue appears only with some patches enabled, use Expert mode in Morphe Manager to find it:

1. In Morphe Manager open `Settings` and enable `Expert mode` in the `Patching` section.
2. Choose the app and APK version as usual, then on the patch selection screen tap `Disable all` so no patches are selected.
3. Enable only `GmsCore support`, then patch and install the app.
   - If the issue **is still present**, it is not caused by an optional patch. Continue with the other troubleshooting steps instead of testing further patches.
   - If the issue **is gone**, the problem is caused by one of the patches you normally use.
4. Return to the patch selection screen. Tap `Enable recommended patches` and patch and install again.
   - If the issue is still gone, add the extra patches you normally enable. You can test them in halves as described below.
   - If the issue is back, the culprit is among the patches in the recommended selection.
5. **Binary search the candidate patches.** Always keep `GmsCore support` enabled so the patched app installs and runs. Enable half of the candidate patches and disable the other half, then patch, install and test the issue. Keep the half that still contains the culprit and repeat, dividing it in half each time, until one patch is left.
6. That patch is the cause. Leave it disabled for now, or report the issue with the patch name and debug logs, see item [116](troubleshooting_questions.md#116-capture-logs).

Patching and installing over the existing patched app keeps your app settings, so you do not need to repeat the setup for every test.

## Find the feature flag causing an issue (Feature flags manager)

Some layout and behavior changes come from the YouTube app's own client-side feature flags rather than from a Morphe patch. The `Feature flags manager` can block those flags so you can test whether one of them is causing the issue.

1. In the patched app open `Settings > Morphe > Miscellaneous > Advanced > Debugging` and enable `Debug logging`. Do not enable other logging options unless asked to. Restart the app.
2. Open the screen or play the video where the issue happens so the app logs the feature flags it uses, and reproduce the issue once.
3. Open `Settings > Morphe > Miscellaneous > Advanced > Debugging > Feature flags manager`.
   - The tabs show `Active`, `Inactive`, `Blocked` and `Forced` flags. Only `Active` flags can cause a behavior that is currently happening.
   - If the manager says debug logging is disabled or asks you to restart the app, go back and complete step 1 or 2.
4. **Test whether feature flags are involved.** On the `Active` tab, use the select-all button at the bottom of the dialog, tap `Block`, then tap `Save`. Restart the app and check the issue.
   - If the issue **is still present**, it is not controlled by these feature flags. Tap `Reset` and `Save`, then restart the app to restore the defaults.
   - If the issue **is gone**, a feature flag is controlling the behavior. Continue below to find which one.
5. **Find the single flag with binary search.** Open the `Feature flags manager` and tap the binary search button at the bottom of the dialog, then tap `Start`. The manager blocks half of the active flags and restarts the app. Check whether the issue is still there, reopen the manager and answer `Behavior is present` or `Behavior is not present`. It repeats, halving the candidates each step, until it identifies the flag and leaves it blocked. If the issue disappeared and later came back during the search, more than one flag is involved or one answer was wrong; tap `Cancel binary search` to stop and restore your previous flags.
6. **Manual search.** Instead of the built-in search you can do the same by hand: block half of the active flags, tap `Save`, restart the app and check the issue. If the issue is gone, the culprit is in the blocked half; if it is still there, it is in the unblocked half. Block or unblock groups of flags, halving the group each time (or adding/removing a few flags at a time if there are only a few candidates), until one flag remains. You can search and multi-select flags, and tap and hold to select a range.
7. If a single flag causes the issue, leaving it blocked is a workaround. To restore normal behavior, select it on the `Blocked` tab and remove the override, or tap `Reset`.

If an issue only happens with a specific feature flag, mention the flag ID in your bug report. Feature flag IDs are shown in the manager and can be copied with the copy button.
