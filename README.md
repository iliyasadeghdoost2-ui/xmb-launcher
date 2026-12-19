# XMB Launcher (PSP and PS1 only)

PS3-style home screen that lists your PSP and PS1 games and starts them in an emulator.

## Build
1. Open this folder in Android Studio and let Gradle sync.
2. Run it on your phone, press Home, choose "XMB Launcher" > Always.
3. On first launch, open PSP or PS1 and tap "Allow file access".

## Put your games here (shared storage)
- PSP: Games/PSP  (.iso .cso .pbp .chd)
- PS1: Games/PS1  (.cue .bin .iso .img .pbp)
Other folders scanned: see FOLDERS at the top of MainActivity.kt.
For .cue/.bin games keep both files in the same folder; only the .cue is listed.

## Emulators
- PSP: PPSSPP (or PPSSPP Gold)
- PS1: ePSXe
If none is installed, tapping a game opens its store page.
You can change emulators and folders in the EMULATORS / FOLDERS maps in MainActivity.kt.

## Interface
Edit app/src/main/assets/xmb.html (colors in frame(), menus in MENU).

## Get an APK without Android Studio
1. Create a new GitHub repository and upload everything in this folder (including the hidden .github folder).
2. Open the Actions tab, choose "Build APK", press "Run workflow".
3. When it finishes (about 3 minutes), open the run and download the "XmbLauncher-apk" artifact. Unzip it to get app-debug.apk.
