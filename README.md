# SIEM Reportes Webapp

Versión de prueba de SIEM Reportes para navegador, en modo trabajador.

[Abre la aplicación](https://lalexiel.github.io/Siem-Reportes-Webapp/).

Los registros y fotos de prueba se guardan en el navegador usado. Cada navegador tiene sus propios datos. Esta versión carece de cuentas reales y sincronización entre dispositivos.

Este repositorio contiene la compilación que sirve GitHub Pages. El código fuente se mantiene en el repositorio privado de SIEM Reportes. Versión de origen: `59b45200eb988b6a478a81f3055cecbe2563d003`.

Para actualizar la publicación, genera una nueva compilación desde el repositorio de origen con Flutter.

```sh
flutter build web --no-web-resources-cdn --pwa-strategy=none --base-href /Siem-Reportes-Webapp/ --dart-define=SIEM_WORKER_ONLY=true
```

Publica el contenido de `build/web` en la raíz de `main` y conserva `.nojekyll`. GitHub Pages sirve la raíz de esa rama.

Antes de publicar, ejecuta "node tool/prepare_offline_web.cjs build/web" en el repositorio de origen. La primera visita con internet prepara la apertura sin conexión.
