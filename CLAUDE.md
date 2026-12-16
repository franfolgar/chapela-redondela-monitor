# Monitor de eventos · Chapela y Redondela

Bot Python (`monitor.py`) que vigila VigoPeques (RSS/web), Metropolitano (API EventON y sección "Qué hacer"), Vigo Plan (API de WordPress) y Páxinas Galegas (fiestas de Redondela), filtra por `KEYWORDS` (límites de palabra) y avisa por Telegram a los suscriptores.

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
- Frecuencia por fuente (`poll_source`): VigoPeques cada 4 h, Vigo Plan cada 2 h, Páxinas Galegas cada 12 h; si una web responde 401/403/429 se espera 12 h. Los turnos van en `fuentes_estado.json` (ignorado; en Actions, en una caché propia, separada de la de suscriptores). VigoPeques empezó a dar 403 a Actions el 16/12/2026 cuando se consultaba cada 15 min.
- Vigo Plan: su robots.txt prohíbe el buscador (`/?s=`); no usarlo. Páxinas Galegas: solo valen las fiestas con el año en el título del enlace; las demás llevan fecha orientativa sin confirmar.
- Duplicados entre fuentes: `is_same_event` (fecha, palabras comunes, sinónimos gallego/castellano).
- Haz `git pull` antes de trabajar: CI hace commits automáticos ("chore: actualizar registro de eventos [skip ci]").

## Notas
- Repo **público**: nunca commitear `.env`, tokens ni `suscriptores.json`.
