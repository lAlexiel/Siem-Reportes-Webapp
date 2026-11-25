# Demostración de SIEM Reportes

[Probar las dos vistas](https://lalexiel.github.io/Siem-Reportes-Webapp/demo/)

El selector permite entrar como trabajador o administrador. En Inicio, Cambiar vista vuelve al selector. Usa ejemplos ficticios y conserva el recorrido en un solo navegador.

Esta carpeta contiene la compilación de demostración. El código fuente queda en el repositorio privado. La compilación corresponde a `b95f7d19f21f9a43cfa2543dcd83dd2600d98540`.

```sh
flutter build web --no-web-resources-cdn --pwa-strategy=none --base-href /Siem-Reportes-Webapp/demo/ --dart-define=SIEM_WEB_SHOWCASE=true
```

Para actualizar la demo, publica la nueva compilación dentro de `demo/`.

Antes de publicar, ejecuta "node tool/prepare_offline_web.cjs build/web" en el repositorio de origen. La primera visita con internet prepara la apertura sin conexión.
