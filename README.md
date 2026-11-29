# FootopiaCare-Releases
Distribución privada de versiones y actualizaciones de FootopiaCare para servidor y cliente.

## Footopia Care (TypeScript)

Versiones en `typescript/ts-v<versión>/` (instalador del servidor + monitor para Windows, monitor suelto y APK Android). Cada carpeta incluye `NOTAS.md` y `SHA256SUMS.txt`. Para las actualizaciones automáticas del Monitor (desde la 0.3.17) basta con actualizar `typescript/latest.json` (lo genera `npm run release:windows`); no hace falta un GitHub Release ni un token, pero el repositorio debe ser público.

**Última:** `ts-v0.3.18` (candidata de prueba: instalador de Windows sin firma, monitor y APK). El Monitor se actualiza solo leyendo `typescript/latest.json` (requiere que este repositorio sea público). `ts-v0.3.0` está retirada para Android (no abre el almacenamiento local); se conserva sin cambios como registro.
