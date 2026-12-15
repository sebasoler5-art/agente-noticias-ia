# agente-noticias-ia

Junta noticias de IA (sitios + canales de YouTube), un LLM (Claude, via tarea programada de Claude Code; o un modelo gratuito como respaldo) elige las 3-5 mas importantes (con al menos un video si hay), y publica:
- `docs/news.json` (GitHub Pages, contrato `news_format.md`) para Jarvis.
- Un mensaje de Telegram con titulo, resumen, detalle y link de cada noticia.

## Modo principal: tarea programada de Claude Code
Corre con el plan de Claude (sin API key). Ver [CLAUDE_TASK.md](CLAUDE_TASK.md).
El script tiene dos modos para eso: `collect` (junta candidatas) y `publish items.json` (valida, escribe news.json y manda Telegram).

## Respaldo: GitHub Actions con modelo gratuito
Secrets necesarios: `GROQ_API_KEY` y/o `OPENROUTER_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`.

Ejecucion manual: Actions > daily-news > **Run workflow** (no "Re-run": ese reusa el commit viejo).
El cron del workflow esta desactivado; la corrida diaria la hace la tarea programada de Claude.

Si fallan los LLMs o hay muy pocas noticias, se conserva el `news.json` anterior.
