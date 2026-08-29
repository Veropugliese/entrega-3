# Agente Argentina Daily Intelligence, conectado a una herramienta real

## Qué construí
Conecté el contrato de la Entrega 2 (`Agente Argentina — Daily Intelligence`, v3) a una herramienta real: la API de Gemini con Google Search activado, orquestada por un GitHub Action que corre una vez al día sin supervisión, valida su propia salida, y la deja como evidencia descargable. Es para cualquiera que necesite un briefing ejecutivo diario de Argentina sin tener que armarlo a mano.

## Cómo se lo pedí
Prompt textual, a otra sesión de Claude Code con acceso al repo de la Entrega 2, para arreglar la automatización (ver el detalle completo en [`incidente/README.md`](incidente/README.md)):

> "necesito arreglar esto en la entrega 2. se esta ejecutando demasaidas veces el workflow o acttion y deberia ser 1 sola vez al dia, vos podes acceder a eso y ver que pasa? consume mas api? no me lelgan bien los correos ademas. no seria mas facil que solo corra cuando realmente tiene que correr? y que ahi si falla corra de nuevo?"

Para armar esta entrega (documentación, comparación de corridas, y verificación de todo lo anterior), a esta sesión:

> "hace todo lo que puedas de la entrega 3 para que cumpla las consigas y que quede entregado, haceme preguntas si encesitas y propone ideas si queres"

## Qué funciona
- El contrato v3 sigue intacto — esta entrega no le tocó una línea, solo lo conectó a una herramienta real.
- La automatización corre sola, una vez al día (11:07 UTC = 08:07 ART), llama a Gemini con Google Search real, valida el JSON contra el schema antes de guardarlo, y lo deja como artefacto descargable en GitHub Actions.
- Hay evidencia de tres corridas reales verificadas: [run #89](https://github.com/Veropugliese/entrega-2/actions/runs/33249475392) (29/08, JSON completo en [`corridas/con-herramienta_2026-08-29.json`](corridas/con-herramienta_2026-08-29.json)), la corrida manual de la Entrega 2 del 21/08 (JSON en [`corridas/sin-herramienta_2026-08-21.json`](corridas/sin-herramienta_2026-08-21.json)), y [run #103](https://github.com/Veropugliese/entrega-2/actions/runs/33281420829) (29/08, post-arreglo).
- La comparación campo a campo entre corrida manual y automática está en [`corridas/comparacion.md`](corridas/comparacion.md).
- Retención de la falla real del 24/08 y su arreglo, documentados con links verificables, en [`incidente/README.md`](incidente/README.md).

## Qué falta o qué falló
- El 24/08, la corrida real falló (HTTP 503 transitorio de Gemini, sin reintento) y el briefing de ese día no se generó ni se envió. Se detectó tarde, no en el momento. Ya está arreglado (reintento con backoff), pero es la falla real que sostiene esta entrega, no algo hipotético.
- No pude descargar el contenido completo del artefacto de la segunda corrida post-arreglo (run #103) porque el archivo se aloja en un dominio de Azure Blob Storage bloqueado por el proxy de esta sesión — quedó citado por metadata y link, no con su JSON completo.
- Al momento de escribir esto, la recepción de los correos todavía se está diagnosticando (el paso de envío figura exitoso en los logs, así que si hay un problema está en otro punto — spam, dirección de destino, formato). Documentado como abierto en vez de darlo por resuelto.
- La automatización (script + Action) la construyó originalmente Joaquín Gonzalez Zanotti, familiar de la autora, como ayuda técnica sobre el contrato de la Entrega 2; el arreglo del incidente lo hizo otra sesión de Claude Code a pedido de la autora. El reparto completo está detallado en [`incidente/README.md`](incidente/README.md).

## Qué aprendí
Un contrato puede estar perfectamente escrito y aun así fallar en producción por algo que no tiene nada que ver con el contrato — un 503 transitorio de una API externa. La diferencia entre "razonado" y "validado por evidencia observable" (como decía la devolución de la Entrega 2) no se cierra escribiendo mejor el prompt: se cierra corriendo el sistema de verdad, dejando que falle, y documentando la falla en vez de esconderla. Un pipeline que corre solo y no le avisa a nadie cuando algo sale mal es peor que uno que requiere supervisión manual — la automatización sin observabilidad solo mueve el problema de "quién corre esto" a "quién se entera si dejó de funcionar".

## Integrante
- Verónica Pugliese
