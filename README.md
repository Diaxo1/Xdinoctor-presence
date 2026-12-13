# Xdinoctor Presence

A small Windows companion that adds Dinoctor activity to Discord Rich Presence. The interface is a compact, clay styled control panel that opens automatically when the app starts.

## Run

1. Install Node.js 18 or newer.
2. Download `xdinoctor-presence.js` from this repository.
3. Open a terminal in the download folder and run:

   ```powershell
   node .\xdinoctor-presence.js
   ```

The app opens in your default browser. Leave its terminal running. It detects the Dinoctor Windows process and publishes while Dinoctor is open, provided the Discord desktop client is running. It clears the activity when Dinoctor closes or when you pause presence in the app.

## What it shares

The default activity is “Directing a scene.” Project, scene and detail are optional and blank by default. You can customize these in the panel; they are stored in browser local storage. The app does not read Dinoctor project files.

Rich Presence adds a Discord activity and does not edit your Discord custom status. Activity is sent through Discord's local desktop IPC connection. This version is for Windows and requires Node.js and the Discord desktop app.

The Discord application ID is included in the JavaScript. The activity name and icon shown by Discord come from that application's settings in the Discord Developer Portal.
