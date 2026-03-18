# Arquitectura

## Visión general

RegistroSlep está dividido en dos partes independientes que se comunican 
a través de una API REST:
```
[Navegador - React]  ←→  [API - FastAPI]  ←→  [Archivos locales]
```

El frontend nunca toca los archivos directamente — todo pasa por el backend.

## Flujo completo
```
1. Usuario sube archivo + selecciona curso
        ↓
2. parser.py detecta el tipo de archivo y extrae el contenido
        ↓
3. mapper.py mapea las columnas al esquema estándar
   (modo local con sentence-transformers, o API como fallback)
        ↓
4. Backend retorna JSON con los datos mapeados + modo usado
        ↓
5. Frontend muestra tabla editable con badge 🟢🟡🔵
        ↓
6. Usuario revisa, edita si es necesario, confirma
        ↓
7. excel_manager.py hace backup → abre Excel maestro → agrega filas
        ↓
8. Usuario descarga el Excel actualizado
```

## Estructura del proyecto
```
ProyectoSLEP/
├── backend/
│   ├── main.py              # API REST (endpoints)
│   ├── parser.py            # Extracción de archivos
│   ├── mapper.py            # Mapeo inteligente de columnas
│   ├── excel_manager.py     # Gestión del Excel maestro
│   ├── data/
│   │   ├── registro_maestro.xlsx   # Excel maestro (no en Git)
│   │   └── backups/                # Backups automáticos (no en Git)
│   ├── .env                 # Variables de entorno (no en Git)
│   └── requirements.txt
└── frontend/
    └── src/
        ├── App.jsx
        └── components/
            ├── UploadForm.jsx
            ├── PreviewTable.jsx
            └── DownloadButton.jsx
```

## Componentes del backend

### main.py — API REST
Tres endpoints:

| Endpoint | Método | Qué hace |
|---|---|---|
| `/upload` | POST | Recibe archivo + curso, retorna datos mapeados |
| `/confirm` | POST | Recibe datos validados, escribe en Excel |
| `/download` | GET | Retorna el Excel maestro para descarga |

### parser.py — Extracción de archivos
Detecta el tipo de archivo por extensión y lo convierte a un DataFrame de pandas:

| Formato | Librería |
|---|---|
| CSV | `pandas.read_csv` |
| XLSX / XLS | `pandas.read_excel` con openpyxl |
| ODS | `pandas.read_excel` con motor odf |
| PDF | `pdfplumber` (tablas primero, texto como fallback) |

El resultado siempre es un string CSV estándar que el mapper puede procesar.

### mapper.py — Mapeo inteligente
El componente más importante. Recibe el contenido extraído y devuelve 
una lista de diccionarios con el esquema estándar:
```python
[
  {
    "nombre_alumno": "Martina González Rojas",
    "nombre_apoderado": "Carmen Rojas Muñoz",
    "correo_apoderado": "carmen.rojas@gmail.com",
    "telefono_1": "56912345678",
    "telefono_2": "56223456789"
  },
  ...
]
```

Retorna además el `mapping_mode` usado: `"local"`, `"api"` o `"api-fallback"`.

### excel_manager.py — Gestión del Excel
- Si el Excel maestro no existe, lo crea con 18 hojas (Pre-Kinder → 8°B)
- Antes de modificar, crea un backup con timestamp en `/data/backups/`
- Mantiene solo los últimos 10 backups
- Agrega las filas nuevas con N° autoincremental por hoja

## Componentes del frontend

| Componente | Responsabilidad |
|---|---|
| `UploadForm.jsx` | Selector de curso + drag & drop de archivo |
| `PreviewTable.jsx` | Tabla editable + badge de modo de procesamiento |
| `DownloadButton.jsx` | Trigger de descarga del Excel |
| `App.jsx` | Estado global y navegación entre los 3 pasos |

## Esquema estándar del Excel maestro

| N° | Curso | Nombre Alumno | Nombre Apoderado | Correo Apoderado | Teléfono 1 | Teléfono 2 |
|---|---|---|---|---|---|---|
| 1 | 3°A | Martina González | Carmen Rojas | correo@gmail.com | 912345678 | 221234567 |

---

← [[El Problema]] · [[Decisiones Técnicas]] →