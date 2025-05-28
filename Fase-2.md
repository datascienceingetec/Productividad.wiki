# Diseño Técnico Mínimo  
**Historia de Usuario: HU-AUTO-001**  
**Título**: Automatización de extracción y procesamiento de datos de productividad desde Google Drive

---

## 1. Objetivo

Desarrollar un sistema automatizado que:

- Se conecte a una carpeta en Google Drive.
- Descargue archivos específicos necesarios para el reporte.
- Valide que los archivos estén presentes y correctamente formateados.
- Procese los datos y genere un archivo `.xlsx` de productividad.
- Genere un log de ejecución y errores.
- Realice todo este flujo sin intervención manual.

---

## 2. Arquitectura General


---

## 3. Componentes del Sistema

### 3.1. DriveConnector

**Responsabilidad**: Conectarse a Google Drive vía API, identificar y descargar archivos requeridos.  
**Tecnología sugerida**: Python + `google-api-python-client` o `pydrive2`  
**Entradas**: `folder_id`, lista de archivos requeridos  
**Salidas**: Archivos descargados a carpeta local temporal

**Funciones clave**:

- `authenticate()`
- `list_files(folder_id)`
- `download_file(file_id, destination)`

---

### 3.2. FileValidator

**Responsabilidad**: Verificar que los archivos requeridos estén presentes, tengan el formato correcto y las columnas necesarias  
**Entradas**: Rutas locales de los archivos descargados  
**Salidas**: Validación booleana + errores al log

**Funciones clave**:

- `check_presence()`
- `check_format()`
- `check_columns()`

---

### 3.3. DataProcessor

**Responsabilidad**: Leer y combinar los datos desde los archivos descargados  
**Tecnología sugerida**: `pandas`  
**Entradas**: Diccionario `{nombre_archivo: DataFrame}`  
**Salida**: DataFrame consolidado con métricas de productividad

**Funciones clave**:

- `load_data()`
- `transform_data()`
- `calculate_metrics()`

---

### 3.4. ReportGenerator

**Responsabilidad**: Crear el archivo Excel de salida (`reporte_productividad.xlsx`)  
**Entradas**: DataFrame procesado  
**Salidas**: Archivo `.xlsx` en carpeta de salida o Google Drive

**Funciones clave**:

- `generate_xlsx(dataframe)`
- `save_to_drive()` *(opcional)*

---

### 3.5. Logger

**Responsabilidad**: Registrar errores, advertencias y logs de ejecución en `log.txt`  
**Entradas**: Mensajes desde cualquier componente  
**Salida**: `log.txt` en local o Google Drive

---

## 4. Archivos Requeridos

| Archivo              | Formato | Validaciones mínimas                          |
|----------------------|---------|-----------------------------------------------|
| `data_cleaned.xlsx`  | Excel   | Columnas: Email, Username, Sent emails, Email last use, Edited files, Viewed files, Drive last use, Added files, Other added files|
| `chat_source.csv`    | CSV     | Columnas: Fecha, Actor|
| `Meetings.xlsx`      | Excel   | Columnas: `Fecha`, `Duración`, etc.           |
| `Autodesk.xlsx`      | Excel   | Columnas: `Proyecto`, `Horas`, etc.           |
| `VPN.csv`            | CSV     | Columnas: `Empleado`, `Conexiones`, etc.      |

---

## 5. Ejecución y Automatización

**Opciones de ejecución automática**:

- Script programado localmente (`cron`, `Task Scheduler`)
- Job en nube (Google Cloud Function, AWS Lambda)

**Configuración**:

- Ejecutar diariamente a una hora fija
- Usar archivo `.env` o `config.json` para credenciales y parámetros

---

## 6. Seguridad

- Autenticación vía OAuth 2.0 o cuenta de servicio
- Uso de variables de entorno para manejar claves
- Nunca almacenar credenciales directamente en el código

---

## 7. Manejo de Errores

**Todos los errores y eventos se registran en `log.txt`**


