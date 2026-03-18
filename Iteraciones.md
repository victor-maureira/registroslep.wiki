# Iteraciones

El proyecto no nació completo — evolucionó a través de decisiones
y problemas reales encontrados en el camino.

---

## Iteración 1 — La idea inicial

**Problema identificado:** Mi mamá perdía ~3 horas semanales
transcribiendo archivos de apoderados a Excel manualmente.

**Primera decisión de diseño:**
- Backend en Python por su ecosistema de procesamiento de datos
- La parte más difícil no era leer el archivo, sino entender
  qué columna es qué — ahí nació la idea del mapeo con IA

**Stack inicial:**
```
Archivo → parser.py → Claude API → Excel
```

---

## Iteración 2 — MVP funcionando

**Lo que se construyó:**
- Parser que detecta CSV, XLSX, ODS y PDF automáticamente
- Mapeo de columnas usando la API de Anthropic (Claude Sonnet)
- Vista previa editable en el frontend antes de confirmar
- Excel maestro con 18 hojas, una por curso

**Primer resultado validado:**
- CSV con columnas completamente distintas al esquema estándar
  → mapeado correctamente al 100%
- PDF generado por un sistema externo con nombres en formato
  `"Apellido, Nombre"` → reordenado y mapeado correctamente

---

## Iteración 3 — Infraestructura y robustez

**Problemas encontrados:**
- La API key se perdía cada vez que se reiniciaba el backend
- No había forma de recuperar datos si algo salía mal

**Soluciones:**
- Archivo `.env` con `python-dotenv` para persistir la API key
- Backup automático con timestamp antes de cada modificación
  del Excel maestro, manteniendo los últimos 10 backups

---

## Iteración 4 — Privacidad y modo local

**El detonante:**
Un colega comentó en LinkedIn que enviar datos de menores de edad
a servidores externos era una práctica cuestionable, aunque la
API de Anthropic no almacene ni use esos datos para entrenamiento.

**La solución:**
- Implementación de mapeo local con `sentence-transformers`
  usando el modelo `paraphrase-multilingual-MiniLM-L12-v2`
- Los datos nunca salen del PC en el modo normal
- Variable de entorno `MAPPING_MODE` para controlar el modo

**Resultado de las pruebas:**
| Archivo | Resultado modo local |
|---|---|
| CSV con columnas distintas | ✅ |
| PDF de sistema externo | ✅ |
| ODS con columnas en inglés | ✅ |
| CSV desordenado con columnas irrelevantes | ✅ |
| ODS con columnas ultra abreviadas (`Nom. Est.`) | ❌ |

---

## Iteración 5 — Fallback automático

**Problema:**
El modo local fallaba con columnas muy abreviadas o ambiguas.
Opciones evaluadas:

1. Dejar que el usuario cambie manualmente el `.env` → mala UX
2. Mostrar un botón "Reintentar con API" → requiere intervención
3. **Fallback automático transparente** → mejor experiencia

**Solución implementada:**
Sistema de detección de calidad que evalúa el resultado del mapeo
local. Si no cumple los criterios mínimos, reintenta con la API
automáticamente sin intervención del usuario.

**Badge visual** en el frontend para transparencia:
- 🟢 Procesado en local
- 🟡 Procesado con API (fallback)
- 🔵 Procesado con API

---

## Iteración 6 — Mejora del esquema semántico

**Problema:**
El fallback se activaba con demasiada frecuencia porque el esquema
semántico inicial tenía descripciones muy cortas.

**Solución:**
Se enriquecieron las descripciones del esquema con sinónimos,
abreviaciones y variantes en inglés:
```python
"telefono_1": (
    "teléfono móvil celular cel fono contacto móvil telefono principal "
    "cel apoderado mobile phone phone number número de contacto"
)
```

**Resultado:** El modo local pasó a manejar correctamente la mayoría
de los casos, reduciendo las llamadas a la API al mínimo necesario.

---

## Estado actual

| Feature | Estado |
|---|---|
| Subida CSV, XLSX, ODS, PDF | ✅ |
| Mapeo inteligente local (offline) | ✅ |
| Fallback automático a API | ✅ |
| Vista previa editable | ✅ |
| Excel maestro con 18 cursos | ✅ |
| Backup automático | ✅ |
| Variables de entorno `.env` | ✅ |
| Script de inicio `.bat` | ✅ |
| Badge de modo de procesamiento | ✅ |
| Datos de menores 100% locales | ✅ |

## Posibles mejoras futuras

- Deploy en la nube para acceso desde cualquier PC del colegio
- Autenticación para múltiples usuarios
- Historial de cargas para auditoría
- Soporte para más colegios SLEP con configuración de cursos personalizada

---

← [[Decisiones Técnicas]]