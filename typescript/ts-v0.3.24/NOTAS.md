# Footopia Care (TypeScript) · ts-v0.3.24 — candidata de prueba

Construido desde `Roylizzz/FootopiaCare-Typescript`, rama `developer` (commit 5b9d104), el 29-nov-2026. Versión de desarrollo: usar sólo datos ficticios.

## Novedades
- **Actualizar el PC desde el celular:** en la app de Android, «Mi cuenta → PC vinculado» muestra la versión del PC y permite buscar e instalar la nueva, con el avance en pantalla. También aparece un aviso cuando el PC tiene versión nueva. Usa la vinculación segura existente (HTTPS con el certificado del PC); el Monitor del PC instala en silencio y el celular sigue funcionando.
- **Web:** cualquier navegador que entre al PC (también desde el celular) puede seguir actualizándolo.

## Importante
- **Primera vez:** actualiza el PC a esta 0.3.24 desde el propio PC o su web; desde entonces podrás hacerlo también desde el celular. El PC debe estar encendido, en la misma red y con el Monitor abierto.
- **Celular con 0.3.19 a 0.3.21:** instala a mano una vez esta APK (descárgala desde esta página); desde la 0.3.22 la app se actualiza sola.
- El PC y el teléfono deben tener la misma versión.
- Instalador sin firma Authenticode: SmartScreen puede pedir «Más información» → «Ejecutar de todas formas».

## Verificado / pendiente
Verificado: `npm run check` (incluidas pruebas nuevas del PC con HTTPS real y dispositivo vinculado, y del servicio Android: sin vincular, PC caído, sin Monitor, vinculación revocada), E2E de actualización del PC y app Android sin conexión a 390/360/768 px. Pendiente: probar la actualización del PC desde un celular real vinculado.
