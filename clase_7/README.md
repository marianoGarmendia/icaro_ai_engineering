# Clase 7 – LangGraph: agentes con estado y grafos

Notebook de la clase:

- `7_LangGraph.ipynb`: un procesador de reclamos construido con `StateGraph`. Cubre state y reducers, ruteo condicional, persistencia (memoria y SQLite), `RetryPolicy` y fallbacks, human-in-the-loop con `interrupt()`, y un subgraph con nodos en paralelo.
- `visualizar.py`: el mismo helper de la clase 6 para dibujar grafos (`mostrar_grafo`). Usa mermaid.ink, así que necesita internet.

> **Ojo con los datos:** los diagramas se dibujan en mermaid.ink, un servicio público. `mostrar_camino` y `amostrar_camino` le envían, con la vista por defecto, fragmentos de los mensajes, de los argumentos de las tools y de las respuestas. No los uses con datos reales; para ver el recorrido sin enviar nada afuera, pasá `vista="texto"`.

## Requisitos

- Python 3.11 o superior (recomendado 3.12)
- Una API key de OpenAI: <https://platform.openai.com/api-keys>

## Paso a paso

Igual que en la [clase 6](../clase_6/README.md), dentro de `clase_7`:

```bash
uv venv --python 3.12
source .venv/Scripts/activate      # Linux / macOS: source .venv/bin/activate
uv pip install -r requirements.txt
python -m ipykernel install --user --name clase7-icaro --display-name "Python (clase7-icaro)"
cp .env.example .env               # y completá la clave
```

Sin `uv`: `python -m venv .venv`, activar y `pip install -r requirements.txt`.

Abrí el notebook, elegí el kernel **Python (clase7-icaro)** y ejecutá las celdas en orden.

## Problemas frecuentes

| Problema | Solución |
|---|---|
| `Falta la variable OPENAI_API_KEY` | Revisá que `.env` esté en `clase_7` y reiniciá el kernel. |
| `ModuleNotFoundError: langgraph.checkpoint.sqlite` | Estás usando el kernel de otra clase. Elegí **Python (clase7-icaro)**. |
| `InvalidUpdateError` | Dos nodos paralelos escribieron el mismo campo del state. Agregale un reducer (Bloque 7). |
| El `log` aparece duplicado | Reutilizaste un `thread_id`: el checkpointer conserva el state y el reducer suma las entradas nuevas. Usá un `thread_id` por reclamo. |

`reclamos.sqlite` se crea al ejecutar el Bloque 4.2 y no se sube al repositorio.
