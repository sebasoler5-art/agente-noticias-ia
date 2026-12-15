# Tarea diaria: noticias de IA con Claude

Instrucciones para la tarea programada de Claude Code que reemplaza al LLM gratuito.
Claude hace la eleccion y la redaccion; el script se encarga de juntar fuentes, validar y publicar.

## Requisitos del entorno
- Red: los hosts de los feeds de `FEEDS` en `scripts/generate_news.py` y `api.telegram.org`.
- Variables de entorno: `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID`.

## Pasos
0. Trabajar sobre la rama `feat/scheduled-news-by-claude` (`git fetch origin feat/scheduled-news-by-claude && git checkout feat/scheduled-news-by-claude`).
1. Instalar dependencias en un entorno virtual (el pip del sistema no compila `sgmllib3k`):
   `python3 -m venv .venv && .venv/bin/pip install -q -r requirements.txt`
2. Juntar candidatas: `.venv/bin/python scripts/generate_news.py collect`
   Deja `candidates.json` (no se commitea). Si falla o hay menos de 3, terminar y avisar.
3. Leer `candidates.json`. Para las 8-10 candidatas mas prometedoras, abrir la nota (WebFetch del `url`)
   para conocer el detalle real. Si una nota no abre, usar solo el titulo y el resumen.
4. Elegir entre 3 y 5 noticias siguiendo las reglas de `SYSTEM_PROMPT` en `scripts/generate_news.py`
   (son el contrato editorial y de formato: espanol rioplatense, sin sesgo politico, texto plano para TTS,
   brief de 15 a 25 palabras, detail de 2 a 4 oraciones, al menos un VIDEO si hay, no inventar datos).
   Priorizar lanzamientos, decisiones de empresas, avances tecnicos y tendencias, evitando temas repetidos.
5. Escribir `/tmp/items.json` con la forma `{"items":[{"ref": n, "title": "...", "brief": "...", "detail": "..."}]}`
   donde `ref` es el campo `ref` de la candidata.
6. Publicar: `.venv/bin/python scripts/generate_news.py publish /tmp/items.json`
   Valida, escribe `docs/news.json` y manda el Telegram. Si la validacion falla, corregir los items y reintentar.
7. Commitear solo `docs/news.json` con el mensaje `Actualizar noticias` y pushear a `feat/scheduled-news-by-claude`
   (no a `main`: el merge se decide aparte).

## Respaldo
El workflow `daily-news` de GitHub Actions sigue funcionando a mano con el LLM gratuito.
