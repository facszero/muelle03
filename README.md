# Muelle 03 — versión Android

FPS en three.js creado por Fernando Cañete, empaquetado como app Android con [Capacitor](https://capacitorjs.com).

Esta es la rama `android`. La versión web sigue en `main` (publicada en GitHub Pages) y la versión web
congelada antes de crear esta rama está en la rama `web-v1.0`.

## Descargar e instalar

Última versión: <https://github.com/facszero/muelle03/releases/latest/download/muelle03.apk>

1. Abrir el enlace desde el teléfono y descargar `muelle03.apk`.
2. Abrir el archivo descargado. Android pide permiso para instalar apps de origen desconocido desde el navegador: aceptarlo.
3. Cada APK nuevo se instala encima del anterior y conserva el nivel guardado.

## Diferencias con la versión web

- Todo va dentro del APK (three.js, fuente, modelos 3D): funciona sin conexión y no espera descargas.
- Pantalla completa inmersiva y orientación horizontal fijas; la pantalla no se apaga mientras se juega.
- Sin botón de pantalla completa.

## Estructura

- `www/`: el juego (`index.html`, modelos `.glb`, `lib/` con three.js r128 y complementos, `fonts/` con Saira Condensed).
- `android/`: proyecto Android generado por Capacitor y ajustado (`MainActivity.java`, `AndroidManifest.xml`, `app/build.gradle`, íconos y pantalla de inicio).
- `.github/workflows/android-apk.yml`: compila el APK en GitHub Actions con cada cambio de la rama y lo publica como release.

## Compilar localmente

Requiere Node 22, JDK 21 y el SDK de Android.

```
npm ci
npx cap sync android
cd android && ./gradlew assembleDebug
```

El APK queda en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Firma

El APK se firma con una clave de depuración fija (`android/app/muelle03-debug.keystore`) para que las actualizaciones
se instalen sin desinstalar. No sirve para publicar en Play Store: para eso hace falta una clave propia, guardada como
secreto del repositorio y nunca dentro del código.
