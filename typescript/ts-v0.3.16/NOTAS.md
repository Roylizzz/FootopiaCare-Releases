# Footopia Care (TypeScript) · ts-v0.3.16 — candidata de prueba (sólo Android)

Construido desde `Roylizzz/FootopiaCare-Typescript`, rama `developer` (commit abcf116), el 28-nov-2026. Versión de desarrollo: usar sólo datos ficticios.

## Novedades
- **Clientes que no son pacientes:** registro sin duplicados, ventas a crédito, abonos y pago total, saldo e historial; se pueden vincular con un paciente o registrar como paciente conservando su historial. Pantalla Comercio → Clientes y opción «Cliente» al vender.
- **Puesta en marcha** sin el paso «Vincula este teléfono» (la vinculación está al abrir la app por primera vez y en Administración).
- **Más rápida en Android:** las pantallas ya no repiten lecturas que hacían cola en la base del teléfono.
- **Filtros con nombre visible** y selector de período en Ventas; interruptor de estado activo en los diálogos; «Nueva cita» en Uso diario; listas vacías a toda altura.

## Importante
- **El PC y el teléfono deben tener la 0.3.16** para sincronizar: hay cambios de base de datos (migración 025 / local 25) y de sincronización.
- APK con la misma firma que las anteriores (versionCode 316): se instala encima sin borrar datos.
- **Windows no se publica en esta versión:** el instalador 0.3.16 no tiene firma Authenticode y las reglas del proyecto exigen firma para distribuirlo. Se genera localmente para pruebas (`release/local-unsigned/0.3.16/`).

## Verificado / pendiente
Verificado: 487 pruebas automáticas (incluida la sincronización PC↔Android de clientes por HTTPS), 28 de 29 recorridos de escritorio (el escaneo de cédula falla igual con la versión anterior), app Android sin conexión a 360/390/768 px, firma v2 y certificado de la APK. Pendiente: instalar en un teléfono físico y comprobar la migración local 25 con datos reales de prueba.
