# RegistroSlep — Documentación 🏫

Bienvenido a la documentación técnica de RegistroSlep, una herramienta web para automatizar el registro de apoderados en colegios administrados por el SLEP en Chile.

## Páginas

- [[El Problema]] — Contexto, qué se hacía manualmente y por qué era un problema
- [[Arquitectura]] — Flujo del sistema, estructura del código y componentes
- [[Decisiones Técnicas]] — Por qué se eligió cada tecnología y enfoque
- [[Iteraciones]] — Cómo evolucionó el proyecto desde la idea hasta el estado actual

## Resumen rápido

| | |
|---|---|
| **Problema** | Transcripción manual de datos de apoderados, ~3 horas semanales |
| **Solución** | Subir archivo → IA mapea columnas → revisar → descargar Excel |
| **Stack** | Python · FastAPI · React · sentence-transformers · Anthropic API |
| **Resultado** | De 3 horas a menos de 1 minuto por archivo |

## Repositorio

- [Código fuente](https://github.com/victor-maureira/registroslep)
