# Footopia Care (TypeScript) · ts-v0.3.23 — candidata de prueba

Construido desde `Roylizzz/FootopiaCare-Typescript`, rama `developer` (commit 973d070), el 29-nov-2026. Versión de desarrollo: usar sólo datos ficticios.

## Novedades
- **Crear desde el escaneo:** si el código escaneado no existe, «Crear producto con este código» abre el alta con el código puesto; al guardar se muestra su ficha para venderlo. Un código de más de 32 caracteres se crea con el consecutivo; sin conexión se ofrece «Reintentar».
- **«Producto no encontrado»:** vista centrada con el código en grande y las acciones a mano.
- **Agenda:** un día sin citas muestra un aviso centrado con «Agendar cita».
- **Inventario en el celular:** «Escanear» y «Nuevo» lado a lado, filtros tras «Filtros» y tarjetas de producto más cortas.

## Importante
- **Celular con 0.3.19 a 0.3.21:** instala a mano una vez la 0.3.22 o esta 0.3.23 (descárgala desde esta página); desde la 0.3.22 la app se actualiza sola.
- El PC y el teléfono deben tener la misma versión. **PC:** un Monitor 0.3.19 o posterior la instala solo.
- Instalador sin firma Authenticode: SmartScreen puede pedir «Más información» → «Ejecutar de todas formas».

## Verificado
E2E de agenda, comercio, ficha y lista de pacientes, cámara y escaneo (1440 y 390 px), y auditorías responsive web (320–2560 px) y Android (320–1280 px) sin avisos bloqueantes.
