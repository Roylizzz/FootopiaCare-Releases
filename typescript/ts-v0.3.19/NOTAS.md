# Footopia Care (TypeScript) · ts-v0.3.19 — candidata de prueba

Construido desde `Roylizzz/FootopiaCare-Typescript`, rama `developer` (commit e9c0d63), el 29-nov-2026. Versión de desarrollo: usar sólo datos ficticios.

## Novedades
- **Actualizar desde la propia aplicación:** la versión se ve al pie del menú y en «Mi cuenta». Cuando hay una nueva aparece un aviso; cualquier usuario puede pulsar «Actualizar». Se ve el avance de la descarga, se instala sola sin asistente y la página se recarga con la versión nueva.
- **La app Android se actualiza sola:** busca la versión nueva por internet, la descarga mostrando el avance, comprueba que sea la publicada y abre el instalador de Android para confirmar. La primera vez Android pide permitir «Instalar apps desconocidas» para Footopia Care.
- **Avisos propios al frente** (por ejemplo «Descartar cambios»), sin los cuadros de Windows ni del navegador; también en el Monitor.
- **Diseño más limpio:** sin franjas de color a la izquierda en el menú y las listas.

## Importante
- **Celular:** instala esta APK a mano una vez (la 0.3.18 no tiene el actualizador). Desde aquí se actualiza solo.
- **PC con 0.3.17 o 0.3.18:** el Monitor la encuentra y abre el instalador con asistente (el modo silencioso llega con esta versión). Desde la 0.3.19 se instala sola y sin ventanas.
- El PC y el teléfono deben tener la misma versión.
- Instalador sin firma Authenticode: SmartScreen puede pedir «Más información» → «Ejecutar de todas formas».

## Verificado / pendiente
Verificado: 492 pruebas automáticas, 30 de 30 recorridos de escritorio (incluida la actualización desde la app con un Monitor simulado), Monitor, app Android sin conexión y firma de la APK. Pendiente: instalación silenciosa real en Windows y actualización de la APK en un teléfono físico.
