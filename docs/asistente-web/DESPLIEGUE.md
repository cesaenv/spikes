# Despliegue del asistente

Estado a 29 de noviembre de 2026: en producción desde ese día. Este documento cuenta cómo se publica el asistente de mi web y qué cambió respecto al plan inicial. Es la versión pública: no incluye direcciones, rutas, usuarios ni nombres de variables del servidor.

## Objetivo

Que cualquiera que visite mi web pueda hacer preguntas al asistente sin exponer mi red doméstica y sin que nadie pueda agotar los recursos del servidor.

## Punto de partida

El servidor de la versión local era de prueba: sin límite de peticiones, sin captcha, un hilo por conexión, un timeout de 900 s hacia el modelo y errores internos devueltos tal cual al navegador. Publicarlo así habría sido un riesgo, por eso el despliegue empezó endureciéndolo.

## Hardware

Un miniPC con CPU Intel de 4 núcleos, 8 GB de RAM y SSD, **sin GPU**. Comparte máquina con otros servicios de uso personal. Eso condiciona todo lo demás: una sola generación a la vez, un modelo pequeño y límites estrictos.

## Piezas

| Pieza | Decisión |
|---|---|
| Entrada a internet | Cloudflare Tunnel: el servidor abre una conexión de salida hacia Cloudflare. No hay ningún puerto abierto en el router. |
| Dominio | Sigue donde estaba. Solo se delega el DNS en Cloudflare (plan gratuito). |
| Web | Sigue siendo un sitio estático en GitHub Pages (Astro). El widget llama a la API por HTTPS. |
| API | Servidor de la biblioteca estándar de Python, endurecido. Escucha solo en loopback. |
| Modelo | Ollama, también solo en loopback. Nunca expuesto. |
| Anti-abuso | Turnstile verificado en el servidor, límite por IP propio y regla de límite de peticiones en Cloudflare. |
| Registro | SQLite con retención de 30 días y hash de IP con sal. |
| Despliegue | Servicio de systemd con usuario sin privilegios. Un workflow de GitHub Actions con un runner propio actualiza el código. |

### Lo que se desvió del plan

- **No se migró a FastAPI.** Se mantuvo el servidor de la biblioteca estándar y se endureció: era suficiente para una generación concurrente y evitaba una dependencia más.
- **El túnel es propio del asistente**, separado del que usa el resto de mis servicios, y se ejecuta como servicio con un usuario sin privilegios.
- **systemd en vez de contenedor**, por simplicidad.
- **Sin Cloudflare Access.** El asistente es público a propósito; la protección es Turnstile más límites.

## Protección contra abuso

Cada pregunta pasa por varias capas antes de gastar CPU:

1. **Cloudflare:** regla de límite de peticiones sobre el endpoint de preguntas.
2. **Turnstile:** cada pregunta lleva un token de un solo uso que el servidor verifica con Cloudflare. Sin token válido, 403. Si Cloudflare no responde, se rechaza (503) en lugar de dejar pasar.
3. **Límite por IP** en la aplicación, a partir de la IP que Cloudflare añade a la petición (solo se confía en esa cabecera cuando la API está detrás del proxy).
4. **Validación de la entrada:** longitud mínima y máxima de la pregunta, tamaño máximo del cuerpo y filtro de intentos de extraer las instrucciones.
5. **Una generación a la vez:** si el servidor está ocupado, 429 con un mensaje claro.
6. **Topes de coste:** máximo de 300 tokens de salida y 90 s de timeout hacia el modelo. No sirve subir más el timeout: Cloudflare corta las conexiones sin tráfico pasados unos 100-120 s.

Turnstile no es autorización: un bot con un navegador real puede resolverlo. Por eso los límites se mantienen aunque haya captcha.

Los errores nunca llegan al navegador con detalle: el cliente recibe un mensaje genérico y el detalle va al registro del servidor.

## Registro y privacidad

- Se guardan la fecha, la pregunta, la respuesta, las fuentes, la duración y el estado (respuesta, «no lo sé», rechazo o error).
- La IP **no** se guarda en claro: solo un hash con sal, suficiente para ver si varias preguntas vienen del mismo origen.
- Retención de 30 días, con borrado automático.
- Las preguntas rechazadas por el captcha no se guardan.
- El aviso de privacidad del widget dice que las preguntas se guardan 30 días.

El registro sirve para detectar preguntas sin respuesta (huecos en el corpus), alimentar el conjunto de evaluación y vigilar abusos.

## Medidas reales

Todas en el miniPC, con el equipo en reposo salvo que se diga otra cosa.

- **Velocidad de generación:** unos 8,5 tokens/s. La estimación inicial, sin medir, era de 3 a 6.
- **Arranque en frío** (modelos fuera de memoria): unos 36 s hasta el primer token, con un prompt de unos 650 tokens. De ellos, 4 s de embedding, 7 s de carga del modelo y 28 s de procesar el prompt.
- **Pregunta con los modelos calientes:** entre 11 y 31 s en total. La primera tras un rato de inactividad tardó 46 s.
- **Memoria:** con los dos modelos cargados queda poco margen. Se descartó mantener los modelos siempre cargados, porque costaría unos 3,5 GB fijos.

La consecuencia práctica: el primer visitante tras un rato de inactividad espera más. Es una limitación asumida.

## Operación

- **Ver el registro:** un script de solo lectura resume las peticiones por estado y muestra las últimas preguntas.
- **Apagar el asistente sin tocar el servidor:** desactivar la ruta del túnel en Cloudflare, o quitar la dirección de la API de la configuración de la web y republicar. El widget deja de mostrarse.
- **Si el servidor está apagado:** la web muestra un error amable; no hay dependencias críticas.
