# Decisiones Técnicas

## 1. Mapeo de columnas con IA en vez de reglas hardcodeadas

### El problema
Los archivos del sistema SLEP llegan con columnas nombradas de formas
distintas cada vez. La solución obvia sería escribir una lista de reglas:
```python
# Enfoque hardcodeado — frágil y no escalable
if columna in ["Apoderado", "Tutor Legal", "Apoderado Titular", "Apod."]:
    campo = "nombre_apoderado"
```

El problema es que esta lista nunca estaría completa. Cada colegio,
cada funcionario, cada versión del sistema puede generar nombres distintos.

### La solución
Usar un modelo de lenguaje que entienda el **significado** de cada columna,
no solo sus palabras exactas. Así `"Guardian Name"`, `"Tutor Legal"` y
`"Apod."` se mapean correctamente aunque nunca hayan sido vistas antes.

---

## 2. Modo local por defecto — privacidad de datos de menores

### El problema
La primera versión usaba directamente la API de Anthropic para el mapeo.
Un colega señaló un punto válido al ver el proyecto en LinkedIn:

> *"Ojo con el tratamiento de los datos — al usar la API de Claude
> la información viaja a sus servidores y estás usando datos personales
> y de menores de edad."*

### La respuesta técnica
La API de Anthropic no usa los datos enviados para entrenar modelos
ni los almacena de forma persistente (fuente: privacy.claude.com).
Esto la diferencia del uso consumer de Claude.ai.

Sin embargo, para un contexto con datos de menores de edad, lo más
correcto es mantener todo en local siempre que sea posible.

### La solución
Se implementaron dos modos de mapeo controlados por variable de entorno:

| Modo | Tecnología | Datos salen del PC | Costo |
|---|---|---|---|
| `local` (default) | sentence-transformers | ❌ Nunca | Gratis |
| `api` | Anthropic Claude Sonnet | ✅ Solo headers | ~$0.001 por archivo |

**El modo local es el default.** La API solo se usa como fallback.

---

## 3. Fallback automático local → API

### El problema
El modo local falla con columnas muy abreviadas o ambiguas como
`"Nom. Est."` o `"Cel."` — el modelo semántico no tiene suficiente
contexto para hacer el mapeo correctamente.

### La solución
Se implementó un sistema de detección de calidad que evalúa el
resultado del mapeo local antes de mostrárselo al usuario:
```
Criterios de baja calidad (cualquiera activa el fallback):
- Más del 50% de los registros tienen nombre_alumno vacío
- Algún nombre_alumno contiene solo números (ej: "912341001")
- Más del 60% de todos los campos son None
```

Si se detecta baja calidad:
1. Se loguea en consola: `"⚠️ Mapeo local de baja calidad, reintentando con API..."`
2. Se llama automáticamente al modo API
3. Se retorna el resultado con `mapping_mode = "api-fallback"`

El usuario ve un badge 🟡 indicando que se usó el fallback,
pero **nunca ve un error ni tiene que intervenir**.

---

## 4. Excel como almacenamiento en vez de base de datos

### La pregunta obvia
*"¿Por qué no usar una base de datos como PostgreSQL o SQLite?"*

### La respuesta
El flujo de trabajo del colegio ya está construido alrededor de Excel.
La secretaria abre Excel, imprime desde Excel, comparte por Excel.

Agregar una base de datos habría resuelto un problema técnico inexistente
y creado un problema de adopción real — la usuaria tendría que aprender
una nueva herramienta para hacer lo mismo que ya hacía.

> **La mejor solución es la que se adapta al usuario,
> no la que obliga al usuario a adaptarse.**

### Mitigación de riesgos
El riesgo real de usar un archivo como almacenamiento es la pérdida
de datos. Se mitigó con backups automáticos con timestamp antes de
cada modificación, manteniendo los últimos 10:
```
backend/data/backups/
├── registro_maestro_2026-03-17_10-30-00.xlsx
├── registro_maestro_2026-03-17_11-45-22.xlsx
└── registro_maestro_2026-03-17_14-20-11.xlsx
```

---

## 5. Vista previa editable antes de confirmar

### Por qué es importante
Ningún sistema de mapeo con IA es perfecto. Si los datos se escribieran
directamente al Excel sin validación, un error de mapeo contaminaría
el registro oficial del colegio.

La vista previa editable actúa como una capa de validación humana —
el usuario siempre tiene la última palabra antes de que cualquier
dato llegue al Excel maestro.

---

## 6. Modelo multilingüe para el mapeo local

### Por qué `paraphrase-multilingual-MiniLM-L12-v2`
- Soporta español e inglés nativamente — algunos sistemas exportan
  columnas en inglés (`"Student Name"`, `"Guardian Email"`)
- Liviano (~470MB) comparado con modelos más grandes
- Corre completamente offline después de la descarga inicial
- Buena precisión semántica para nombres de columnas cortos

---

← [[Arquitectura]] · [[Iteraciones]] →