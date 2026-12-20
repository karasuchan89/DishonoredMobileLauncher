Dishonored Mobile Launcher — Project Status

Current version

0.2.0

Project goal

Create an Android launcher capable of running the original PC version of Dishonored (2012) on ARM64 Android devices.

The launcher should eventually include:

- Game folder selection.
- Automatic Dishonored.exe detection.
- Integrated x86-64 translation.
- Wine compatibility layer.
- Graphics backend and driver configuration.
- Touchscreen controls and gamepad support.
- In-app graphics and performance settings.

Current development state

Completed

- Android project created.
- Basic launcher interface implemented.
- Game folder selection implemented.
- Dishonored.exe detection implemented.
- Version 0.2.0 source archive created.
- GitHub Actions workflow configured.
- Debug APK successfully built.

Current APK

- File: app-debug.apk
- Version: 0.2.0
- Version code: 2
- Package: com.example.dishonoredlauncher
- Size: approximately 15.58 MB

Important limitations

The current application is only a launcher interface.

RuntimeBridge is currently a placeholder.
Wine, Box64/FEX and graphics translation are NOT integrated yet.
The game has NOT been launched successfully through this application.

Build system

- GitHub repository.
- GitHub Actions.
- Gradle 8.9.
- Java 17.
- Android debug APK.

Workflow currently builds app-debug.apk from DishonoredMobileLauncher-0.2.0-source.zip.

Next development stages

1. Stabilize APK signing for future updates.
2. Integrate a real ARM64 x86-64 translation runtime.
3. Integrate Wine.
4. Implement graphics backend and driver configuration.
5. Implement audio and input handling.
6. Connect the runtime to the launcher interface.
7. Test with the original Dishonored game files.
8. Optimize performance and compatibility.

Development rules

- Do not require the user to upload the entire game folder.
- Keep instructions simple and sequential.
- Do not claim that the game works until it has been tested.
- Preserve the existing project structure whenever possible.
- Document significant changes in this file.
