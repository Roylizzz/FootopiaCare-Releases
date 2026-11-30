# Footopia Care (TypeScript) · ts-v0.3.22 — candidata de prueba

Construido desde `Roylizzz/FootopiaCare-Typescript`, rama `developer` (commit b315d48), el 29-nov-2026. Versión de desarrollo: usar sólo datos ficticios.

## Correcciones y novedades
- **Actualizar la app del celular:** las versiones 0.3.19 a 0.3.21 rechazaban toda actualización con «La versión publicada no es válida» (el tamaño de la APK se leía como 0). Corregido.
- **Escanear el código del producto:** en «Nuevo producto» y «Editar producto», botón «Escanear» junto al código; lo rellena con la cámara y avisa si ya pertenece a otro producto.

## Importante
- **Celular con 0.3.19, 0.3.20 o 0.3.21: instala esta APK a mano una vez** (descárgala desde esta página en el navegador del celular e instálala encima; los datos se conservan). A partir de aquí las actualizaciones vuelven a instalarse desde la app.
- El PC y el teléfono deben tener la misma versión. **PC:** un Monitor 0.3.19 o posterior la instala solo.
- Instalador sin firma Authenticode: SmartScreen puede pedir «Más información» → «Ejecutar de todas formas».

## Verificado / pendiente
Verificado: `npm run check`, los 32 recorridos E2E de escritorio y móvil (el de comercio pasó al repetirlo; el fallo intermitente está en el ajuste de stock, no tocado aquí) y, en Android 16 emulado, que la APK publicada antes rechazaba la versión y la corregida la acepta. Pendiente: la descarga completa desde el celular (el emulador de pruebas no tiene internet).
