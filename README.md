# PocketWord
Daily devotionals and Bible reading.
Pocket Word — Android + Web (Pocket Suite)

Biblia en un año (66 libros, 1,189 capítulos, Reina-Valera 1909), devocional diario, narración por voz (TTS), música ambiental y estampa diaria compartible (1080×1350 PNG), diseñado con la estética de Pocket Suite (azul noche, acento dorado, tarjetas de papel y lector editorial adaptado a teléfono y Samsung DeX).

Cómo compilar el APK desde Samsung DeX (sin PC)





Crea un repositorio nuevo en GitHub desde Chrome en Samsung DeX.



Descomprime PocketWord-Android-Web.zip y sube el contenido a la rama main (puedes arrastrar las carpetas en la web de GitHub o usar GitHub Codespaces / Termux).



Abre la pestaña Actions en tu repositorio: el flujo Build Pocket Word APK compilará automáticamente el proyecto con JDK 17 y Gradle 8.7.



Cuando termine (2–3 minutos), entra a la ejecución y descarga el artefacto PocketWord-debug-apk.



Descomprime el archivo descargado e instala app-debug.apk en tu Samsung.

Cómo publicar la versión Web (PWA)





En tu repositorio de GitHub ve a Settings → Pages → Source: GitHub Actions.



El flujo Deploy Pocket Word Web publicará la carpeta web/ automáticamente como Progressive Web App instalable.

Estructura del proyecto





web/ — Versión web / PWA (index.html, manifest.webmanifest, sw.js, icon.svg).



app/src/main/assets/www/index.html — Interfaz compartida embebida en Android.



app/src/main/java/com/pocketsuite/pocketword/ — Puente nativo en Kotlin:





MainActivity.kt — WebView con WebViewAssetLoader, soporte DeX y botón Atrás.



TtsController.kt — Motor Google TextToSpeech nativo con AudioFocus.



PocketWordBridge.kt — Compartir PNG+texto con FileProvider y guardar en Galería (MediaStore).



ReminderScheduler.kt, ReminderReceiver.kt, BootReceiver.kt — Recordatorio diario en segundo plano con AlarmManager.



.github/workflows/build-apk.yml — Compilación automática del APK en la nube.



.github/workflows/deploy-web.yml — Publicación automática de la versión web en GitHub Pages.
