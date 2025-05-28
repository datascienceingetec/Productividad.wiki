# Documentación del Script de Productividad

## Archivos de Entrada

- **`Productividad_Google.xlsx`**: Archivo principal con datos de productividad diaria.
- **`INFORME_PERSONAL.xlsx`**: Contiene información de los empleados (email y categoría).
- **`chats_source.csv`**: Registros de chats de los empleados.
- **`VPN.csv`**: Datos de conexiones VPN.
- **`Autodesk.xlsx`**: Datos de uso de software Autodesk.
- **`Meetings.xlsx`**: Registro de reuniones.

## Archivos de Configuración

- **`initial_parameters.json`**: Contiene:
  - Lista de correos a excluir (`EMAILS_TO_DELETE`)
  - Año y mes de análisis (`YEAR`, `MONTH`)
  - Coeficientes de productividad para diferentes categorías de empleados

## Estructura de Carpetas Esperada

- La ruta base se pasa como parámetro (por ejemplo: `C:\Productividad\2025-03\`).
- Todos los archivos de entrada deben estar ubicados en esta ruta.

## Formato de Datos Esperado

### `INFORME_PERSONAL.xlsx`

Debe contener al menos las siguientes columnas:

- `Email`: Correo electrónico del empleado
- `Cat`: Categoría del empleado

### `data_cleaned.xlsx`

Se genera a partir de `Productividad_Google.xlsx`. Debe contener hojas nombradas por fecha (formato `YYYY-MM-DD`) que incluyan las siguientes métricas:

- Sent emails
- Email last use
- Edited files
- Viewed files
- Drive last use
- Added files
- Other added files

## Fuentes de Datos por Métrica

| Métrica             | Filename            | Fuente                     |
|---------------------|---------------------|-----------------------------|
| Correo electrónico  | `data_cleaned.xlsx` | Datos de correo electrónico (Drive) |
| Uso de archivos     | `data_cleaned.xlsx` | Actividad en archivos (Drive)      |
| Chats               | `chats_source.csv`  | Registros de chat    (Drive)       |
| Reuniones           | `Meetings.xlsx`     | Calendario y reuniones  (Drive)    |
| Uso de Autodesk     | `Autodesk.xlsx`     | [Actividad en Software](https://manage.autodesk.com/login?t=/reports)|
| Conexiones VPN      | `VPN.csv`           | Accesos remotos vía VPN  (Drive)   |

