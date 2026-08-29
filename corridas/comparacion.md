# Comparación: sin herramienta vs. con herramienta

Dos corridas reales del mismo contrato (`Agente Argentina — Daily Intelligence`), con el mismo schema de salida, en dos momentos distintos de su evolución:

| | `sin-herramienta_2026-08-21.json` | `con-herramienta_2026-08-29.json` |
|---|---|---|
| Versión del contrato | v1 (`version_contrato: "1.0"`) | v3 (`version_contrato: "1.2"`) |
| Cómo se ejecutó | A mano, en una sesión de chat: un humano pegaba el `user_prompt`, el modelo usaba herramientas de búsqueda/navegación del chat, resultado copiado a mano al archivo | Sola: GitHub Actions dispara `scripts/daily_briefing.py`, que llama a la API de Gemini con la tool `googleSearch` activada, valida el JSON, y lo guarda como artefacto |
| Quién orquesta cada paso | Un humano, corrida por corrida | Nadie — corre desatendida, programada |
| Reproducibilidad | Depende de que alguien se siente a correrla ese día | Corre todos los días a la misma hora, con o sin que nadie la mire |
| Validación del schema | Manual (se verificó con PowerShell que las claves coincidieran) | Automática — `validate_briefing()` corre antes de guardar y el job falla si no coincide |
| Naturaleza de las URLs | URLs directas a los medios (ej. `infobae.com/...`) | URLs de redirección de grounding de Google (`vertexaisearch.cloud.google.com/grounding-api-redirect/...`) — el rastro que deja una tool call real de búsqueda vía API, distinto de una navegación manual |
| noticias_evaluadas_total / incluidas | 13 / 7 | 30 / 11 |

**Nota importante sobre esta comparación**: no aísla *solo* el efecto de la herramienta — la corrida "sin herramienta" es de la v1 del contrato y la "con herramienta" es de la v3 (con las dos iteraciones de `entrega-2` ya aplicadas). Así que parte de la diferencia en calidad de descarte (ver `motivo_descarte` en cada corrida) también refleja esas iteraciones, no solo la automatización. Lo que sí es atribuible pura y exclusivamente a la herramienta:

1. **Nadie tuvo que sentarse a correrla.** La del 29/08 se disparó sola a las 08:07 ART vía cron; la del 21/08 existe porque un humano decidió correrla ese momento.
2. **El schema se valida solo, antes de guardar.** Si Gemini hubiera devuelto un JSON incompleto, el job de GitHub Actions habría fallado (`validate_briefing()` levanta `RuntimeError`) en vez de guardarse un archivo corrupto — algo que en la corrida manual dependía del ojo del humano.
3. **Las URLs prueban la búsqueda real de otra forma.** En la corrida manual, la evidencia de que "buscó de verdad" es que las URLs son artículos reales verificables uno por uno. En la corrida automática, las URLs son redirects de grounding de Gemini — es la propia API la que deja constancia de que ejecutó una búsqueda real (`groundingMetadata.webSearchQueries`, chequeado en `scripts/daily_briefing.py::used_google_search()` antes de aceptar la respuesta).

## Evidencia adicional: segunda corrida real (post-arreglo)

Además de estas dos, existe una tercera corrida real, disparada manualmente el 29/08 a las 23:37 UTC ([run #103](https://github.com/Veropugliese/entrega-2/actions/runs/33281420829), `conclusion: success`), ya sobre el commit con el arreglo de reintentos aplicado (ver [`../incidente/README.md`](../incidente/README.md)). No se pudo incluir su JSON completo en este repo porque el artefacto se descarga desde un dominio de Azure Blob Storage al que esta sesión no tiene acceso de red — queda citada por su link y metadata (artefacto `briefing-33281420829`, 6110 bytes) como prueba de que el pipeline sigue funcionando después del fix, sin inventar contenido que no pude verificar yo mismo.
