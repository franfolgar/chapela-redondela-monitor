# Monitor de eventos · Chapela y Redondela

Bot Python (`monitor.py`) que vigila VigoPeques (RSS/web) y Metropolitano (API EventON y sección "Qué hacer"), filtra por `KEYWORDS` (límites de palabra) y avisa por Telegram a los suscriptores.

## Ejecutar
- `pip install -r requirements.txt`
- Una pasada: `python monitor.py` · modo servidor/escucha: `python monitor.py --server` (`iniciar_escucha_segundo_plano.bat`)

## Configuración
`.env` (no versionado; plantilla en `.env.example`): `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`, `KEYWORDS`. En Render también `SUBSCRIBERS_SEED`.
`suscriptores.json` es local y está ignorado (hay copia de respaldo en `C:\Users\fran_\chapela-redondela-backup`).

## Producción
- GitHub Actions (`.github/workflows/monitor.yml`) cada 15 min + `repository_dispatch` (cron externo); restaura `suscriptores.json` desde la caché de Actions y hace commit de `estado_articulos.json`.
- Render (`render.yaml`): servicio web `chapela-redondela-bot` con `python monitor.py --server`.
- La agenda del Concello de Redondela (redondela.gal) se quitó como fuente el 08/12/2026: bloquea las IPs de centros de datos (403) y desde el 24/11/2026 su API REST responde 401 también desde casa. La tarea programada del PC que la exportaba se eliminó.
- Haz `git pull` antes de trabajar: CI hace commits automáticos ("chore: actualizar registro de eventos [skip ci]").

## Notas
- Repo **público**: nunca commitear `.env`, tokens ni `suscriptores.json`.
