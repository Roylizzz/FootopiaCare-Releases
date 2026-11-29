# Footopia Care (TypeScript) · ts-v0.3.20 — candidata de prueba

Construido desde `Roylizzz/FootopiaCare-Typescript`, rama `developer` (commit 60c3ac3), el 29-nov-2026. Versión de desarrollo: usar sólo datos ficticios.

## Novedades
- **Cámara renovada:** los productos, el QR de vinculación y la cédula se leen solos, sin pulsar el disparador y sin esperas fijas. Se añaden UPC-E, ITF-14, Code 93, Codabar y DataMatrix.
- **Menos lecturas erróneas:** los códigos de barras lineales sólo se aceptan cuando dos lecturas coinciden.
- **Cédula:** la amarilla (PDF417) y la digital (MRZ) se leen con la cámara, con enderezado y comprobación de los cuatro dígitos de control. Linterna en los escáneres.
- **Mejoras de uso:** «Agendar cita» y «Registrar consulta», y la cita de hoy desde la ficha del paciente.

## Importante
- El PC y el teléfono deben tener la misma versión.
- **Celular:** desde la 0.3.19 la app se actualiza sola; Android pide confirmar la instalación.
- **PC:** un Monitor 0.3.19 o posterior la instala sola. Desde una 0.3.18 o anterior, abre el asistente una vez.
- Instalador sin firma Authenticode: SmartScreen puede pedir «Más información» → «Ejecutar de todas formas».

## Verificado / pendiente
Verificado: 498 pruebas automáticas, 32 de 32 recorridos de escritorio y móvil (incluidos cámara y cédula con vídeo sintético), Monitor, app Android sin conexión y firma APK v2. Pendiente: probar la cámara en un teléfono físico y la webcam de la clínica con cédulas propias, sin guardar imágenes.
