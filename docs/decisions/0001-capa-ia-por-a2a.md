# 0001 · El backend consume la capa de IA por A2A

- **Estado:** propuesta
- **Fecha:** 2026-12-15
- **Clase:** 7
- **Aprobada por:** pendiente

## Contexto

`steering.md` prevé que el backend importe `ai.engine.build_engine()`, que todavía no existe. El laboratorio del Módulo I entregó dos agentes que ya se publican como servicios A2A.

## Decisión

Desde la clase 7, el backend habla con el Agente A por HTTP, con el protocolo A2A. No importa código de `ai/`.

## Consecuencias

- `ai/` y `backend/` son procesos y entornos separados; hay que encender ambos.
- El backend debe traducir los fallos del agente (apagado o lento) a errores propios.
- El agente no guarda memoria: el historial es responsabilidad del backend.
- El Agente B pide permiso en su terminal y escribe en Gmail y Calendar, lo que contradice la regla «ninguna escritura ocurre dentro de `ai/`». Hasta resolverlo en la clase 10, desde la API solo se usan lecturas.
- Si se aprueba, hay que actualizar las fronteras de `steering.md` y del README.
