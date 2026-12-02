# Operation Iron Spear — Android app

This repository turns the game (`index.html`) into an installable Android app.
GitHub builds the APK for you on every upload; nothing needs installing on your phone or PC.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole game in one compact file |
| `.github/workflows/build-apk.yml` | The build recipe GitHub follows |
| `package.json`, `capacitor.config.json` | App wrapper settings (Capacitor 8, app id `com.ironspear.game`) |
| `MainActivity.java` | Full-screen landscape window that keeps the screen awake |
| `icon.png`, `icon_foreground.png`, `splash.png` | App icon and start-up screen |
| `release.keystore` | The app's signing key — keep it, and keep this repository private |

## Getting the APK
1. Open the **Actions** tab and wait for "Build Android APK" to show a green tick (about 5–10 minutes).
2. Open **Releases** (right side of the repository's main page) and download `OperationIronSpear.apk`.
3. Open it on your phone and allow installing from your browser/files app when Android asks.

## Updating the game
Upload a new `index.html` (replace the old one). A new build starts by itself; install the new APK over the old one — your settings are kept.

## Notes
- Every build is signed with `release.keystore`, so updates install over the previous version. If you lose that file you'll have to uninstall before installing builds signed with a new key.
- Android Back pauses / resumes the match.
- To publish on Google Play you'd build an AAB instead of an APK; ask for the Play Store setup.
