The two officially-supported ways to install Brave on Android is through [Google Play](https://laptop-updates.brave.com/download/android/BRV002) and our F-Droid repositories.

Here are instructions on how to add our repositories to the [F-Droid app](https://f-droid.org/):
- [Release channel](https://brave-browser-apk-release.s3.brave.com/fdroid/repo/index.html)
- [Beta channel](https://brave-browser-apk-beta.s3.brave.com/fdroid/repo/index.html)
- [Nightly channel](https://brave-browser-apk-nightly.s3.brave.com/fdroid/repo/index.html)

# Alternatives

F-Droid users who prefer not to add a third-party repository can install Brave using the community-supported [FFUpdater](https://f-droid.org/en/packages/de.marmaro.krt.ffupdater/) app.

# Development

Development builds are available as GitHub [release assets](https://github.com/brave/brave-browser/releases).

There are different apks for different CPU architectures. Most modern tablets, smartphones are arm64 and should use `Bravearm64Universal.apk`<br>
* x86    - BraveMonox86.apk<br>
* x86_64 - BraveMonox64.apk<br>
* arm32  - BraveMonoarm.apk(that apk should be picked for Android 8, 8.1 devices even if they are arm64. arm64 builds use optimization 
           techniques that are not available on Android OS 8 and 8.1)<br>
* arm64  - Bravearm64Universal.apk<br>
There is another apk that could be used for arm64 `BraveMonoarm64.apk` but it contains both 32 bits and 64 bits libraries inside and been used on old arm devices. Modern arm64 should use `Bravearm64Universal.apk`<br>

Also see https://github.com/brave/brave-browser/wiki/Android-app-installation-on-64-bit-emulators for instructions on installing Brave inside an emulator.