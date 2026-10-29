# Updating

iONemu checks once a day, a few seconds after it starts, whether a newer release exists. Nothing but the version number is sent, and nothing is downloaded until you ask.

When there is a newer version, a dialog shows how far behind you are, both versions with their dates, the download size and the release notes. **Download and Install** fetches the new version with a progress bar, puts it in place of the running copy and restarts iONemu:

- on Linux the AppImage file is replaced;
- on Windows the program folder is updated;
- on macOS the app bundle is replaced.

**Skip This Version** hides that version; **Remind Me Later** asks again next time. **Help > Check for Updates** checks right away, and the General settings page turns the daily check off.
