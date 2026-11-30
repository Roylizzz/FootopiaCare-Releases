# Footopia Care (TypeScript) · ts-v0.3.21 — candidata de prueba

Construido desde `Roylizzz/FootopiaCare-Typescript`, rama `developer`, el 29-nov-2026. Versión de desarrollo: usar sólo datos ficticios.

## Correcciones
- **Cédula digital en Android:** al empaquetar la APK, Android descomprimía el modelo del OCR (`.gz`) y la app no lo encontraba, así que la lectura de las tres líneas se quedaba esperando. Ahora se usa el modelo empaquetado y, si el OCR no arranca, se avisa en lugar de quedarse colgado. Probado en la APK con cédulas ficticias y con una cédula real (sin guardar imagen ni datos): por foto y por cámara.
- **Nombres de la cédula:** si el separador «<<» entre apellidos y nombres se lee como dos letras, se repone.
- **Escáner de cédula en el celular:** el visor ya no se estira con el vídeo vertical; estado y controles quedan a la vista.
- **Escáner de productos:** la linterna pasa a la esquina del visor y el texto de ayuda recupera el ancho.
- **Pantallas:** buscador de Usuarios a 320 px y títulos de Tareas más fáciles de tocar.

## Importante
- El PC y el teléfono deben tener la misma versión.
- **Celular:** la app se actualiza sola; Android pide confirmar la instalación.
- **PC:** un Monitor 0.3.19 o posterior la instala sola.
- Instalador sin firma Authenticode: SmartScreen puede pedir «Más información» → «Ejecutar de todas formas».

## Verificado / pendiente
Verificado: `npm run check`, recorridos E2E de cámara y cédula, auditoría responsive web (320–2560 px) y Android (320–1280 px) sin avisos bloqueantes, y la nueva prueba de cédula dentro de la APK en Android 16 emulado. Pendiente: confirmar en el teléfono de la clínica.
