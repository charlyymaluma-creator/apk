# Generar el APK de Vecindad 72

## Opción A — GitHub (sin instalar nada)
1. Crea un repo en GitHub y sube todo este proyecto (incluida la carpeta `.github`).
2. Pestaña **Actions → Build APK → Run workflow**.
3. Al terminar (~5-8 min), descarga `vecindad72-apk` → dentro está `app-debug.apk`.
4. Pásalo al celular e instálalo (activa "instalar apps desconocidas").

## Opción B — En tu PC (Node 20+, JDK 17/21 y Android Studio/SDK)
```
npm install
npm run build
npx cap add android
# en android/app/src/main/AndroidManifest.xml agrega a <activity>: android:screenOrientation="portrait"
npx cap sync android
cd android && ./gradlew assembleDebug
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk`
(o `npx cap open android` y Build > Build APK en Android Studio).

Nota: las fuentes de Google (Pixelify Sans / JetBrains Mono) se cargan por internet; sin conexión caen a una fuente por defecto.
