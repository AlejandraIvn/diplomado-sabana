# ai · Módulo I: capa de IA

Clases 1–6 · Docente: Oscar Rodríguez. Los ejercicios sin resolver y las diapositivas están en la rama `feat/AgenteIA`.

## Instalación

Necesitas [uv](https://docs.astral.sh/uv/). Todo se ejecuta **desde la carpeta `ai/`**:

```bash
cd ai
uv sync                                  # la primera vez tarda varios minutos
cp secrets/.env.example secrets/.env     # escribe aquí tus claves; no se sube a Git
```

- `OPENROUTER_API_KEY`: créala en <https://openrouter.ai/keys>.
- `COMPOSIO_API_KEY` y `COMPOSIO_USER_ID`: solo para Gmail y Calendar. La clave está en [Composio](https://dashboard.composio.dev); el usuario es un nombre que eliges tú.

En Windows, ejecuta antes `$env:PYTHONUTF8=1` en cada terminal.

## Programas por clase

| Clase | Comando | Pregunta de ejemplo |
|---|---|---|
| 1 | `uv run python chat.py` | Mi código es SOL-014 |
| 1 | `uv run python ChatThinking.py` | ¿Cómo organizo una reunión de 30 minutos? |
| 1 | `uv run python ChatVS.py` | La IA debe usarse en los colegios |
| 2 | `uv run python IntroGrafos.py` | ¿Qué datos se necesitan para registrar una solicitud? |
| 3 | `uv run python IntroAgentes.py` | Analiza SOL-014 |
| 4 | `uv run python IntroRAG.py` | ¿Quién es Gandalf? |
| 5 | `uv run python Agente_MCP.py` (indexa antes) | ¿Quién es Frodo? |
| 5 | `uv run python Agente_Composio.py` | Resume mis últimos tres correos |

## Laboratorio (clase 6)

Indexa el documento una sola vez y enciende cada programa en su propia terminal:

```bash
uv run python -m MCP_Services_Teach.MCP_RAG --indexar    # Fragmentos indexados: 38
uv run python -m Agente_B_Teach.Grafo                    # opcional: correo y calendario
uv run python -m Agente_A_Teach.Grafo
uv run python main_Teach.py
```

Usa una cuenta de Google de prueba: el contenido de los correos se envía al modelo.

## Si algo falla

- `No module named ...`: ejecuta desde `ai/`.
- `OPENROUTER_API_KEY must be set`: falta la clave en `ai/secrets/.env`.
- Error 429 o `Especialista no válido`: es el modelo gratuito. Espera y repite.
