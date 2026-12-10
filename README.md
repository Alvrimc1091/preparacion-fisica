# Preparación física · Maratón de Santiago 2027

App web para planificar y registrar entrenamientos rumbo a la Maratón de Santiago (16 de mayo de 2027).

- Cada persona entra con su cuenta y ve solo sus propios datos.
- La pestaña **Equipo** muestra únicamente el resumen semanal que cada una decida compartir.
- El acceso es por invitación.

Los datos viven en una base de datos con reglas de acceso por usuario; este repositorio solo contiene la página.

## Lectura de pantallazos (OCR)

La carpeta `ocr/` contiene Tesseract.js, su núcleo WebAssembly y los datos de idioma (todo Apache-2.0).
Permite leer en el propio teléfono el pantallazo de una actividad de Garmin Connect o Strava. Ninguna imagen sale del dispositivo.
