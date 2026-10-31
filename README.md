# Card Score Android App

## Version 1.3.1 (versionCode 5)

- Preserves the default Call 8 Bumper scoring: +160 on success and -80 on failure.
- Adds locally saved custom bumper presets with editable success and failure points.
- Persists selected custom bumper details with active-game state and history.
- Adds a hand-throwing multi-card fan animation.
- Supports swipe-left to advance after the current player's results are complete and swipe-right to revisit the previous player.
- Counts successful submitted results as Court, including successful After Call results, and displays Court totals during result entry and round summary.

## Automated build

GitHub Actions runs unit tests and builds a debug APK on every push to `main`.
Open the repository's Actions tab, select the latest **Android Build** run, and download the `Card-Score-debug-v1.3.1` artifact after the run succeeds.

The workflow installs Gradle directly because this project archive did not contain the Gradle wrapper scripts or wrapper JAR.
