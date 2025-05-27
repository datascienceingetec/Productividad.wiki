# Automatización
Gaps Detectados:
**Sin extracción automática de datos**
**Proceso manual de generación de informes**

### Historia de Usuario - Automatización de Procesamiento

**ID**: HU-AUTO-001  
**Título**: Automatización de extracción y procesamiento de datos de productividad

**Como** gerente,  
**quiero** que el sistema extraiga y procese automáticamente los archivos de entrada desde una ruta predefinida,  
**para** generar los informes de productividad sin intervención manual y de forma recurrente.

---

### Criterios de Aceptación

- [ ] El sistema debe escanear automáticamente una carpeta en drive configurada para detectar archivos nuevos o actualizados.
- [ ] El sistema debe generar un archivo de reporte (`.xlsx`) con métricas de productividad por empleado, en la ruta de salida definida.
- [ ] En caso de errores (archivos faltantes, formatos inválidos, columnas incorrectas), el sistema debe registrar logs detallados en un archivo (`log.txt`) dentro de la misma ruta base.
- [ ] El sistema debe validar que el archivo necesario (`data_cleaned.xlsx`) esté presentes antes de procesar.
- [ ] El sistema debe validar que el archivo necesario (`chat_source.csv`) esté presentes antes de procesar.
- [ ] El sistema debe validar que el archivo necesario (`Meetings.xlsx`) esté presentes antes de procesar.
- [ ] El sistema debe validar que el archivo necesario (`Autodesk.xlsx`) esté presentes antes de procesar.
- [ ] El sistema debe validar que el archivo necesario (`VPN.csv`) esté presentes antes de procesar.

---

### Notas Técnicas

- Lenguaje: Python 3.x  
- Requiere módulos: `pandas`, `openpyxl`, `os`, `logging`, `schedule` (o similar para programación)  
- Estructura de carpetas y nombres de archivos deben mantenerse según documentación actual  
- Debe permitir configuración externa vía `initial_parameters.json`

