# Llegué

App Android para que la familia se entere cuando un hijo o hija sale o llega a un lugar.

El iPhone queda para más adelante. Esta versión se instala con APK (sideload).

## Cómo funciona

- El **hijo/a** comparte ubicación **Siempre**. El celular vigila los lugares y avisa llegadas y salidas, también con la pantalla apagada.
- El **adulto** no usa GPS. Recibe los avisos. Un aviso fijo “Llegué activo” mantiene la app despierta porque todavía no hay Firebase.
- Cada instalación tiene su propio id. Dos celulares del mismo modelo no se pisan.
- Actualizar el APK **encima** (misma firma) no borra la familia. Ver `android/SIDELOAD-SIGNING.md`.

## Sesión y reinstalación

Si la sesión del servidor ya no vale (401), la app vuelve al inicio.

Al desinstalar, Android no debería restaurar el token (`allowBackup=false`). Si después de instalar sigue la cuenta vieja:

1. Ajustes → Apps → Llegué → Almacenamiento → **Borrar datos** en cada celular.
2. Instalá el APK de nuevo.

## Servidor

La app habla con `https://llegue-api.onrender.com`.

## Desarrollo

```bash
flutter pub get
flutter test
flutter build apk --release
```

El APK de release exige `android/key.properties` y el keystore fijo. Publicar: `scripts/publish-apk-release.ps1`.
