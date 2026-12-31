# Beast Catcher — proyecto Android

Este proyecto envuelve el juego web Beast Catcher en una app Android nativa basada en WebView. Incluye ícono, pantalla completa y archivos del juego empaquetados localmente.

## Compilar desde un celular usando GitHub Actions
1. Crea un repositorio nuevo en GitHub.
2. Sube el CONTENIDO de esta carpeta `BeastCatcherAndroid` (incluida la carpeta oculta `.github`). Los archivos `settings.gradle` y `build.gradle` deben quedar en la raíz del repositorio.
3. En GitHub abre la pestaña **Actions** y habilita los workflows si te lo pide.
4. Ejecuta **Build Beast Catcher APK** con **Run workflow**, o espera a que termine la compilación automática tras subir los archivos.
5. Abre la ejecución terminada y descarga el artefacto **BeastCatcher-APK**.
6. Extrae el ZIP descargado: contiene `app-debug.apk`.

## Compilar en una PC con Android Studio
Abre esta carpeta (la que contiene `settings.gradle`), espera la sincronización de Gradle y selecciona **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Requisitos
- JDK 17.
- Android Gradle Plugin 8.7.3.
- Gradle 8.9.
- Android SDK Platform 35.
