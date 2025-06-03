
## Supuestos 

* **Tarifa hora-hombre**: \$118.000 COP
* **Duración por punto**: **2 horas**
* **Refactorización**: se asume que la lógica base ya existe
* **Equipo**: 2 personas

---

## HU-AUTO-001 (Refactorización)

| Tarea                                             | Puntos | Horas  | Costo Estimado  |
| ------------------------------------------------- | ------ | ------ | --------------- |
| Escaneo automático de carpeta en Drive            | 3      | 6      | \$708.000       |
| Generación de reporte `.xlsx` con métricas        | 3      | 6      | \$708.000       |
| Registro de logs                                  | 1      | 2      | \$236.000       |
| Validación de archivos requeridos                 | 2      | 4      | \$472.000       |
| Configuración externa (`initial_parameters.json`) | 1      | 2      | \$236.000       |
| **Total HU-AUTO-001**                             | **10** | **20** | **\$2.360.000** |

---

## HU-API-001 (sin cambios de lógica base)

| Tarea                                | Puntos | Horas  | Costo Estimado  |
| ------------------------------------ | ------ | ------ | --------------- |
| Refactorización API base + endpoints | 5      | 10     | \$1.180.000     |
| Autenticación con API Key            | 2      | 4      | \$472.000       |
| Validación y manejo de errores       | 2      | 4      | \$472.000       |
| Documentación Swagger o `.md`        | 2      | 4      | \$472.000       |
| **Total HU-API-001**                 | **11** | **22** | **\$2.596.000** |

---

## HU-DASH-001 (con rediseño principal de interfaz)

| Tarea                                      | Puntos | Horas  | Costo Estimado  |
| ------------------------------------------ | ------ | ------ | --------------- |
| Diseño e implementación visual completo    | 5      | 10     | \$1.180.000     |
| Filtros dinámicos + conectividad diaria    | 3      | 6      | \$708.000       |
| Tabla + alertas de baja conectividad       | 3      | 6      | \$708.000       |
| Responsive design + interactividad con API | 3      | 6      | \$708.000       |
| **Total HU-DASH-001**                      | **14** | **28** | **\$3.304.000** |

---

## RESUMEN TOTAL

| Historia    | Puntos | Horas  | Costo Estimado  |
| ----------- | ------ | ------ | --------------- |
| HU-AUTO-001 | 10     | 20     | \$2.360.000     |
| HU-API-001  | 11     | 22     | \$2.596.000     |
| HU-DASH-001 | 14     | 28     | \$3.304.000     |
| **Totales** | **35** | **70** | **\$8.260.000** |

**Duración estimada**:

* 2 personas × 40 h/semana = 80 h/semana
  → **Se completa en 1 semana (aprox. 70 h)**

