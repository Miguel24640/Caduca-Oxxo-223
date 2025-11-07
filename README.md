# CaducaOxxo (Flutter)
App para controlar productos por caducar en tiendas Oxxo.

## Funcionalidades incluidas
- Android & iOS (Flutter)
- Agregar productos manualmente o escanear código de barras
- Guardar cantidad por producto
- Notificaciones programadas (local):
  - 3 días antes (a las 10:30 AM del día correspondiente)
  - El día de caducidad a las 10:30 AM
- Exportar lista a CSV y compartir con compañeros
- Opción preparada para integrar Firebase (sin archivos de configuración)

---

## Cómo compilar el .apk (en tu máquina)
1. Instala Flutter SDK: https://flutter.dev/docs/get-started/install
2. Clona o extrae este proyecto.
3. En la terminal, dentro de la carpeta del proyecto:
   ```
   flutter pub get
   flutter build apk --release
   ```
   El APK compilado quedará en `build/app/outputs/flutter-apk/app-release.apk`.

### Notas sobre Firebase (opcional, para sincronización y push reales)
- Si quieres sincronizar entre compañeros y enviar push cuando alguien marca productos, integra Firebase:
  1. Crea un proyecto en Firebase.
  2. Agrega Android & iOS apps y descarga `google-services.json` (Android) y `GoogleService-Info.plist` (iOS).
  3. Sigue la guía de FlutterFire: https://firebase.flutter.dev/docs/installation
  4. Habilita Cloud Firestore y Firebase Cloud Messaging para push.

---

## Archivos clave
- `lib/main.dart` - app principal (lista, añadir producto, escáner, programación de notificaciones).
- `pubspec.yaml` - dependencias.
- `.github/workflows/build.yml` - workflow opcional para compilar APK en GitHub Actions (requiere secrets and setup).

---

Si quieres, yo puedo:
- Generar un `build.yml` de GitHub Actions para que subas el repo y el APK se compile automáticamente.
- Guiarte paso a paso para abrir el proyecto y compilar en tu PC.
- Ayudarte a integrar Firebase y crear un sistema de cuentas para que varios compartan la misma tienda.

¿Quieres que además genere el archivo de workflow de GitHub Actions y un ejemplo de `google-services.json` placeholder?
