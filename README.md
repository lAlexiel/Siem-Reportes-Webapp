# SIEM Reportes Webapp

Versión de prueba de SIEM Reportes para navegador, con diseño para escritorio y móvil.

- [Abre la aplicación como trabajador](https://lalexiel.github.io/Siem-Reportes-Webapp/).
- [Abre la demostración de trabajador y administrador](https://lalexiel.github.io/Siem-Reportes-Webapp/demo/).

Los registros y fotos de prueba se guardan en el navegador usado. Cada navegador tiene sus propios datos. Esta versión carece de cuentas reales y sincronización entre dispositivos.

Este repositorio contiene la compilación que sirve GitHub Pages. El código fuente se mantiene en el repositorio privado de SIEM Reportes. Esta publicación se generó desde `32bee15c248d7cf0b4622e8c782be82876cb37cc`.

Para actualizar la publicación, genera una nueva compilación desde el repositorio de origen con Flutter.

```sh
flutter build web --no-web-resources-cdn --pwa-strategy=none --base-href /Siem-Reportes-Webapp/ --dart-define=SIEM_LOCAL_TRIAL=true --dart-define=SIEM_WORKER_ONLY=true --output build/siem-worker
node tool/prepare_offline_web.cjs build/siem-worker
flutter build web --no-web-resources-cdn --pwa-strategy=none --base-href /Siem-Reportes-Webapp/demo/ --dart-define=SIEM_WEB_SHOWCASE=true --output build/siem-demo
node tool/prepare_offline_web.cjs build/siem-demo
```

Publica el contenido de `build/siem-worker` en la raíz de `main` y el de `build/siem-demo` dentro de `demo/`. Conserva `.nojekyll`. La primera visita con internet prepara la apertura sin conexión.
