# El Problema

## Contexto

En Chile, los colegios administrados por el SLEP (Servicio Local de Educación 
Pública) utilizan un sistema centralizado de matrícula online donde los 
apoderados ingresan sus datos al momento de matricular a sus hijos.

El problema es que ese sistema genera archivos de exportación en distintos 
formatos (CSV, Excel, PDF, ODS) y con columnas nombradas de formas 
inconsistentes dependiendo de quién exporta y desde qué módulo.

## El proceso manual

La secretaria del colegio recibía esos archivos semanalmente y debía:

1. **Imprimir** el archivo recibido
2. **Leer** cada fila manualmente
3. **Transcribir** los datos a un Excel maestro organizado por curso
4. **Verificar** que no hubiera errores de transcripción

**Tiempo perdido: ~3 horas semanales, todas las semanas del año escolar.**

## El problema real detrás del problema

Lo más frustrante no era el volumen de datos — eran las inconsistencias. 
El mismo dato llegaba con nombres distintos dependiendo del archivo:

| Dato | Nombres que podía tener en el archivo |
|---|---|
| Nombre del apoderado | `Apoderado Titular`, `Tutor Legal`, `Nombre del Apoderado`, `Apod.` |
| Teléfono | `Celular`, `Móvil`, `Cel.`, `Fono Contacto`, `Mobile Phone` |
| Correo | `Email`, `Correo`, `Mail`, `Correo Electrónico` |
| Nombre del alumno | `Nombre Estudiante`, `Nom. Est.`, `Student Full Name`, `Apellidos y Nombre` |

Para una persona transcribiendo manualmente, esto significa tener que 
identificar visualmente qué columna es cuál en cada archivo nuevo.

## Por qué era automatizable

El problema tenía tres características que lo hacían ideal para automatizar:

- **Repetitivo** — el mismo proceso todas las semanas
- **Estructurado** — los datos siempre son los mismos, solo cambia cómo se llaman
- **Con margen de error** — la transcripción manual introduce errores inevitables

La solución no requería un sistema complejo. Solo necesitaba:
1. Leer el archivo
2. Entender qué columna es qué
3. Escribir los datos en el formato correcto

## Impacto

| | Antes | Después |
|---|---|---|
| Tiempo por archivo | ~3 horas | < 1 minuto |
| Errores de transcripción | Frecuentes | Eliminados |
| Formatos soportados | Solo manual | CSV, XLSX, PDF, ODS |
| Validación | Ninguna | Vista previa editable |

---

← [[Home]] · [[Arquitectura]] →