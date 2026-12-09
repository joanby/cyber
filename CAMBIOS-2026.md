# Cambios de 2026 (rama `update-2026`)

Este es el proyecto de los Días 1 y 2 de la Semana 3 de «Ingeniería de IA y MLOps en Producción». En diciembre de 2026 lo hemos vuelto a montar desde cero para ver qué se ha roto desde la grabación (diciembre de 2025). La regla ha sido tocar lo mínimo: los vídeos no se regraban, así que el código tiene que seguir pareciéndose a lo que ves en pantalla.

## Versiones con las que se ha verificado

| Qué | Versión |
|---|---|
| Backend (desde `uv.lock`, Python 3.12) | `openai-agents` 0.2.4, `mcp` 1.12.2 |
| Servidor MCP de Semgrep | `semgrep-mcp` 0.8.1 con `semgrep` 1.135.0, `pydantic` 2.13.5 y `setuptools` 80.10.2 |
| Imagen Docker | `node:20-alpine` + `python:3.12-slim`, construida para `linux/amd64` |
| Terraform | 1.14.2, con `azurerm` 3.117.1 y `google` 5.45.2 (los que fija el repo) |
| uv | 0.9.14 |

## 1. El servidor MCP de Semgrep ya no arranca

**Qué pasaba.** `backend/mcp_servers.py` lanza el servidor con `uvx --with mcp==1.12.2 semgrep-mcp`. `uvx` instala en ese momento las versiones más recientes de todo lo que no está fijado, y hoy eso falla en capas:

1. `pydantic` 2.14 quitó una función interna que usa `mcp` 1.12.2: el servidor muere al arrancar (`ImportError: cannot import name 'eval_type_backport'`) y la app solo ve `Connection closed`.
2. Arreglado eso, `semgrep` 1.135.0 no arranca porque necesita `pkg_resources`, que las versiones nuevas de `setuptools` ya no traen.
3. Y la última versión de `semgrep-mcp` (0.9.0) ya no tiene `semgrep_scan`: Semgrep la deprecó y solo publica una herramienta, `deprecation_notice`. Con el filtro del curso, el agente se quedaría sin herramientas.

Además, si tu `uv` usa por defecto Python 3.14, `semgrep` 1.135.0 tampoco se importa en esa versión.

**Qué cambia.** Solo los argumentos de `uvx` en `backend/mcp_servers.py`:

```python
"args": [
    "--python", "3.12",
    "--with", "mcp==1.12.2",
    "--with", "pydantic<2.14",
    "--with", "setuptools<81",
    "--quiet",
    "semgrep-mcp==0.8.1"
],
```

El resto del código (el filtro `semgrep_scan`, el prompt, el servidor) no cambia.

**Cómo se ha comprobado.** En local y dentro de la imagen Docker del proyecto: el servidor arranca, publica `semgrep_scan` (más otras 7 herramientas que el filtro deja fuera) y un escaneo de `airline.py` con la misma forma que pide el prompt (`code_files` con `filename`, `content` y `config: "auto"`) devuelve 5 hallazgos (las dos consultas SQL formateadas y el `eval`). Con el comando original, el mismo arranque da `Connection closed`.

**Por qué no el servidor nuevo.** Semgrep recomienda ahora `semgrep mcp`, que viene con el propio `semgrep`. Lo probamos: arranca bien, pero su `semgrep_scan` ya no recibe el código como texto sino rutas de ficheros, así que habría que cambiar el prompt y el servidor del curso. Eso se aparta demasiado del vídeo.

## 2. Enlaces y restos de la versión original

- `README.md` y `week3/day1.part0.md`: el `git clone` apuntaba al repositorio del curso original en inglés; ahora apunta a `https://github.com/joanby/cyber.git`, el que se clona en el vídeo.
- `README.md`: «Escribe en Udemy o por correo (ed@…)» pasa a «Escribe en Frogames Formación o por correo (juangabriel@frogames.es)».
- `week3/day2.part2.md`: el enlace a la guía de configuración de GCP apuntaba a `setup_gcp.md`, que no existe; ahora apunta a `day2.part1.md`.

## 3. `gpt-4.1-mini` se apaga el 14 de enero de 2027 (9 de diciembre de 2026)

**Qué pasaba.** Según la tabla «Upcoming deprecations» de la [página de retiradas de OpenAI](https://developers.openai.com/api/docs/deprecations), consultada el 9 de diciembre de 2026, `gpt-4.1-mini` se apaga el **14 de enero de 2027** y su sustituto recomendado es `gpt-6-luna`. A partir de esa fecha, el agente del analizador falla en cada análisis.

**Qué cambia.** `backend/server.py`: `model="gpt-4.1-mini"` → `model="gpt-6-luna"`. También `airline.py` (`MODEL = "gpt-6-luna"`), aunque en el curso solo es el código de ejemplo que se sube para analizar.

`gpt-6-luna` es un modelo de razonamiento. Según [su ficha](https://developers.openai.com/api/docs/models/gpt-6-luna), por Chat Completions solo admite *function calling* con `reasoning_effort` en `none`, pero el Agents SDK va por la Responses API, que admite herramientas y *structured outputs* con este modelo. En `openai-agents` 0.2.4 (la de `uv.lock`), `ModelSettings` deja `temperature` y `top_p` en `None` y no los envía. No hay que tocar nada más.

**Cómo se ha comprobado.** Con el entorno de `uv.lock` (`openai` 1.98.0, `openai-agents` 0.2.4), el agente que crea `create_security_agent` (sin el servidor de Semgrep y con una herramienta de prueba) contra un servidor falso local: la petición va a `/v1/responses` con `model: "gpt-6-luna"`, la herramienta, el esquema de `SecurityReport` y sin `temperature` ni `top_p`, y la respuesta se convierte en un `SecurityReport`. **No se ha probado con una llamada real a OpenAI**, porque no tenemos clave: que el análisis con `gpt-6-luna` dé los mismos resultados que en el vídeo no está comprobado.

## Lo que puede verse distinto al vídeo

- La lista de `args` de `mcp_servers.py` es más larga (cuatro líneas más).
- El modelo del agente es `gpt-6-luna` en lugar de `gpt-4.1-mini`. Razona antes de responder, así que el análisis puede tardar más y el informe salir distinto; no lo hemos medido.
- El número de hallazgos de Semgrep puede no coincidir con el del vídeo: las reglas de `config: "auto"` se descargan del registro de Semgrep y cambian con el tiempo.

## Lo que no se ha ejecutado

- El análisis con un token real de Semgrep: se probó sin token. Con un token falso, el registro de Semgrep responde 403; con el tuyo debería funcionar, pero no lo hemos comprobado.
- El agente completo, porque necesita una clave de OpenAI.
- Los despliegues en Azure y en Google Cloud (`terraform apply`). Sí se ha pasado `terraform validate` a los dos directorios, con éxito.

## Lo que sigue roto o pendiente

- `semgrep-mcp` está deprecado: lo fijamos a la 0.8.1 para que siga funcionando, pero no recibirá arreglos.
- `week3/day2.part1.md` y `day2.part2.md` siguen activando `containerregistry.googleapis.com` y limpiando imágenes `gcr.io/…`. Google apagó Container Registry en 2025; el Terraform del repo ya usa Artifact Registry, así que esos comandos sobran. No se ha podido comprobar sin cuenta de Google Cloud.
- El `Dockerfile` usa `node:20-alpine`, y Node 20 ya no tiene soporte. La imagen se sigue construyendo bien.
