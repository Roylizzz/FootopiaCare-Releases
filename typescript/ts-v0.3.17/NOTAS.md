# Footopia Care (TypeScript) · ts-v0.3.17 — candidata de prueba

Construido desde `Roylizzz/FootopiaCare-Typescript`, rama `developer` (commit 9b730e0), el 28-nov-2026. Versión de desarrollo: usar sólo datos ficticios.

## Novedades
- **Actualizaciones automáticas sin token:** el Monitor lee `typescript/latest.json` de este repositorio (debe ser público), descarga el instalador y comprueba su tamaño y su huella SHA-256 antes de instalar.
- **Cuentas por cobrar** en Estadísticas: quién debe, cuánto y desde hace cuánto, con recordatorio por WhatsApp (envío manual).
- **Pagos** con filtro por fecha; la **búsqueda** encuentra también clientes.
- **Atajos de teclado en el PC:** Alt+N nueva cita, Alt+P nuevo paciente, Alt+V nueva venta, Alt+A agenda, Ctrl+K buscar.
- **Corrección:** en Nueva atención, al elegir paciente ya no se pierde el motivo que se estaba escribiendo.
- Incluye lo de la 0.3.16: clientes que no son pacientes, con deudas, abonos e historial.

## Importante
- **El PC y el teléfono deben tener la 0.3.17.**
- **Primera vez:** un Monitor 0.3.16 o anterior no ve esta actualización (buscaba GitHub Releases). Instala `FootopiaCare-Servidor-Setup-0.3.17.exe` a mano una vez; las siguientes llegarán solas.
- Instalador de Windows **sin firma Authenticode** (decisión de la usuaria): Windows SmartScreen puede pedir confirmación («Más información» → «Ejecutar de todas formas»).
- APK con la misma firma que las anteriores (versionCode 317): se instala encima sin borrar datos.

## Verificado / pendiente
Verificado: 489 pruebas automáticas, 29 de 29 recorridos de escritorio, Monitor, app Android sin conexión a 360/390/768 px y firma de la APK. Pendiente: instalar en Windows real y en un teléfono físico.
