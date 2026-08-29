# El incidente: falla real y arreglo real

Esta es la evidencia observable que la corrección de la Entrega 2 pidió explícitamente: *"Sin rerun, el cambio está razonado pero no validado por evidencia observable."* Acá hay un rerun real, con una falla real de por medio.

## 1. El diseño original (post-Entrega 2)

Al automatizar el contrato con GitHub Actions, el cron despertaba **cada hora** (`cron: "7 * * * *"`) y el script decidía puertas adentro si correspondía llamar a Gemini, comparando la hora contra `DAILY_SEND_HOUR` (por defecto 8, hora Argentina). Si no coincidía, el script cortaba enseguida sin llamar a ninguna API. Esto generó ruido: ~24 runs/día en la pestaña Actions, aunque solo 1 llamaba de verdad a Gemini. No gastaba más cuota de API — pero era difícil de leer, y sin reintento ante una falla transitoria.

## 2. La falla real

El [run #46](https://github.com/Veropugliese/entrega-2/actions/runs/32719648584), 24/08/2026 a las 11:00 UTC (08:00 ART) — la corrida que sí debía llamar a Gemini — terminó con `conclusion: "failure"`. Un HTTP 503 transitorio de la API de Gemini hizo caer el script, sin ningún reintento. Ese día, el briefing no se generó ni se envió, y nadie se enteró hasta revisar la pestaña Actions más tarde.

## 3. Cómo se pidió el arreglo

Prompt textual, enviado a otra sesión de Claude Code con acceso al repositorio `Veropugliese/entrega-2`:

> "necesito arreglar esto en la entrega 2. se esta ejecutando demasaidas veces el workflow o acttion y deberia ser 1 sola vez al dia, vos podes acceder a eso y ver que pasa? consume mas api? no me lelgan bien los correos ademas. no seria mas facil que solo corra cuando realmente tiene que correr? y que ahi si falla corra de nuevo?"

## 4. El arreglo

Commit [`507f6be`](https://github.com/Veropugliese/entrega-2/commit/507f6be1ebb1aacaea2ee3aea93046ca902d0670), autor `Claude <noreply@anthropic.com>`, en la rama `claude/workflow-execution-email-delivery-do27fn`, mergeado a `main` vía [PR #2](https://github.com/Veropugliese/entrega-2/pull/2). Toca 3 archivos (`.github/workflows/daily-briefing.yml`, `scripts/daily_briefing.py`, `tests/test_daily_briefing.py`) — **no toca el contrato** (`system_prompt.md` / `user_prompt.md` quedan intactos).

Dos cambios, exactamente los dos que se pidieron:

1. **"que solo corra cuando realmente tiene que correr"** → el cron pasó de disparar cada hora a disparar una única vez al día: `cron: "7 11 * * *"` (11:07 UTC = 08:07 ART).
2. **"que ahí si falla corra de nuevo"** → se agregó reintento con backoff exponencial (hasta 3 intentos) para errores HTTP 429 y 5xx de Gemini, dentro de la misma corrida.

## 5. Verificación de que el arreglo funciona

- El archivo `.github/workflows/daily-briefing.yml` en `main` confirma el cron nuevo (`"7 11 * * *"`).
- Se disparó una corrida manual de prueba después del merge: [run #103](https://github.com/Veropugliese/entrega-2/actions/runs/33281420829), 29/08 23:37 UTC, sobre el commit ya arreglado (`e130adc`) — `conclusion: success`.
- La corrida programada de ese mismo día ([run #89](https://github.com/Veropugliese/entrega-2/actions/runs/33249475392), 11:09 UTC, todavía sobre el código pre-arreglo) también fue exitosa y generó el JSON que está en [`../corridas/con-herramienta_2026-08-29.json`](../corridas/con-herramienta_2026-08-29.json) — o sea que la falla del 24/08 fue puntual (un 503 transitorio), no un problema estructural del contrato ni de la búsqueda.

## 6. Lo que sigue abierto

Al momento de escribir esto, todavía se está diagnosticando un problema separado con la recepción de los correos (no es el mismo issue que el de la frecuencia del workflow — el paso de envío figura exitoso en los logs de GitHub Actions, así que el fallo, si existe, está en otro punto: bandeja de spam, dirección de destino, o formato). Se deja documentado como abierto en vez de darlo por resuelto sin evidencia.
