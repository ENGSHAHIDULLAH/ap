RsLive Go - launcher APK (opens the link in the phone's web browser)

BUILD OPTION A - GitHub (no Android Studio needed)
1. Create a new GitHub repository and upload ALL files of this folder
   (keep the .github folder).
2. Open the "Actions" tab -> "Build APK" -> wait for the green tick.
3. Open the finished run -> Artifacts -> download "RsLiveGo-apk" -> unzip -> app-debug.apk
4. Install it on your phone (allow "Install unknown apps").

BUILD OPTION B - Android Studio
File > Open this folder > Build > Build APK(s)
APK: app/build/outputs/apk/debug/app-debug.apk

CHANGE THE LINK: edit the URL constant at the top of
app/src/main/java/com/rslive/go/MainActivity.java
