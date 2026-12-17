FUJI RUNNER 3D - Android Studio Project

આ Android app project છે. તેમાં WebView દ્વારા તમારી ગેમ offline રીતે Android appમાં ચાલે છે.
તમારો અપલોડ કરેલો ફોટો player sprite તરીકે assetsમાં સામેલ છે.

APK બનાવવા:
1. Android Studio (Giraffe અથવા નવું) ઇન્સ્ટોલ કરો.
2. આ ZIP extract કરો.
3. Android Studio માં File > Open પસંદ કરીને FujiRunnerAndroid folder ખોલો.
4. Gradle sync પૂરો થવા દો.
5. Build > Build Bundle(s) / APK(s) > Build APK(s) પસંદ કરો.
6. APK app/build/outputs/apk/debug/app-debug.apk માં મળશે.

નોંધ:
- આ project Android wrapper છે; game scene હાલ 2.5D canvas-based browser game છે, સંપૂર્ણ 3D engine નથી.
- આ environment માં Android SDK/Gradle build અને વાસ્તવિક device test ઉપલબ્ધ ન હોવાથી APK compile/test થયેલી નથી.
- Android Studio SDK 35 અને compatible JDK જરૂરી છે.

ONLINE APK BUILD (GitHub Actions):
1. GitHub account બનાવો અને New repository બનાવો (Public અથવા Private).
2. આ ZIP extract કરીને તેની અંદરની બધી ફાઇલો repositoryમાં upload કરો.
3. Commit changes કર્યા પછી repositoryના Actions tabમાં જાઓ.
4. "Build FUJI RUNNER Android APK" workflow પસંદ કરીને Run workflow દબાવો.
5. Build સફળ થાય પછી run ખોલો > Artifactsમાંથી FujiRunner-debug-apk ZIP download કરો.
6. ZIP extract કરીને app-debug.apk મોબાઇલમાં મોકલો અને install કરો.
GitHub Actions build cloudમાં ચલાવે છે; GitHub login અને upload તમારે કરવાના રહેશે.
