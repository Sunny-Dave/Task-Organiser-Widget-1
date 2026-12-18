# Organiser Widget (Android)

A home-screen widget with an analogue clock on the left (Classic, Dark modern or
Bold face, numbers 1 to 12) and today's task list on the right, under a bold
day-number header.

Built for Android 13 (minSdk 26, compileSdk 34). No third-party libraries.

## Build and install

1. Install Android Studio Hedgehog (2023.1.1) or newer.
2. File > Open, and choose this `OrganiserWidget` folder. Let Gradle sync finish.
3. On your phone, enable Developer options and USB debugging, then connect it.
4. Press Run (the green triangle) with `app` selected, or use
   Build > Build Bundle(s) / APK(s) > Build APK(s) to get an installable file at
   `app/build/outputs/apk/debug/app-debug.apk`.
5. On the phone: long-press an empty spot on the home screen, tap Widgets, find
   Organiser, and drag it onto the screen. It defaults to 4 x 3 cells and can be resized.

## Build without Android Studio (GitHub)

1. Create a free account at github.com and make a new repository (Add a README is not needed).
2. Unzip this project. In the new repository click "uploading an existing file", then drag in
   the CONTENTS of the `OrganiserWidget` folder (app, gradle, build.gradle.kts and the rest),
   not the folder itself. Commit.
3. Open the repository's Actions tab. A run named "Build APK" starts by itself. If there is no
   workflow, click Add file > Create new file, name it `.github/workflows/build.yml`, paste the
   contents of the same file from this project, and commit.
4. When the run shows a green tick (about 5 minutes), open it and download
   `organiser-widget-apk` from Artifacts. Unzip it to get `app-debug.apk`.
5. Send the APK to your phone and open it. Android will ask you to allow installs from
   that app (Files or Chrome); allow it once. Then add the widget as described below.

## Using it

- Tap a task to tick it off. Tap again to untick.
- Tap + to add a task for today (title and time). The list is sorted by time.
- Tap the gear for settings: pick the clock face, or clear completed tasks.
- Tasks belong to the day they were added. They clear automatically at midnight.

## Notes

- Android widgets cannot update every second, so the clock moves once a minute
  and has no second hand.
- Updates use a once-a-minute alarm that fires when the phone is awake. If your
  phone's battery optimisation is aggressive, set Organiser to "Unrestricted"
  in Settings > Apps > Organiser > Battery.
