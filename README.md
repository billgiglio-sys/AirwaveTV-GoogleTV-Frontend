# AirwaveTV Google TV Frontend

Lightweight Android TV / Google TV WebView client for the AirwaveTV server hosted on TrueNAS.

Server URL: `http://172.31.1.121:8088/`

The application contains no AirwaveTV HTML. It opens the TrueNAS-hosted application directly in an immersive WebView.

## Build
GitHub Actions builds a debug-signed APK on every push to `main`, or manually via Actions > Build AirwaveTV Frontend APK > Run workflow.

## Install
Download the `AirwaveTV-GoogleTV-Frontend` artifact, extract `app-debug.apk`, then:

    adb install -r app-debug.apk

## Change server URL
Edit `AIRWAVE_URL` in `app/build.gradle`, commit, and rebuild.
