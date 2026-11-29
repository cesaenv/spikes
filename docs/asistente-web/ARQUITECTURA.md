# Arquitectura del asistente de mi web

Estado a 29 de noviembre de 2026: el asistente está en producción en mi web. El código vive en un repositorio privado (`personal-assistant`); este documento y los de esta carpeta describen cómo está montado. Complementan la página [asistente-web](../../asistente-web/index.html).

## Qué hace

Responde preguntas sobre mi trabajo público (mis repositorios de GitHub) y cita siempre la fuente. Sus respuestas salen solo del texto publicado en esos repositorios. Si ningún fragmento respalda la respuesta, dice que no lo sabe y enlaza a la página de contacto.

No es un chat general: no tiene herramientas, no lee ficheros ni navega, y no habla en mi nombre.

## Motivación

Mis proyectos están repartidos en varios repositorios y quería un único punto donde cualquiera pudiera conocerlos. El modelo corre en local por interés en experimentar con modelos locales, aunque no sea la opción más potente.

Es una prueba de concepto, útil ya como asistente de una web. Con todos los repositorios de una organización podría convertirse en un MCP con la memoria de decisiones de un departamento (y su porqué), el mapa de sus proyectos y el inventario de sus recursos (clústeres, ubicación de los secretos, configuración de los repositorios): un *on-boarding* para la IA del equipo. La idea completa está en la [página del spike](../../asistente-web/index.html).

## Resumen

Hay tres caminos:

1. **Pipeline de corpus.** Una GitHub Action descarga el contenido público de mis repositorios marcados con un topic y genera el corpus.
2. **Recuperación y respuesta.** Dado un texto de pregunta, se buscan fragmentos del corpus y se pide a un modelo local que responda apoyándose solo en ellos.
3. **Interfaz y publicación.** Un widget en la web envía la pregunta a una API pública pequeña, protegida con captcha y límites, que ejecuta el paso 2 y devuelve la respuesta en streaming.

## Diagramas

```mermaid
flowchart LR
  subgraph GitHub
    R["Repos públicos con el topic rag-corpus"] -->|"descarga .md y cuadernos"| A["GitHub Action diaria"]
    A -->|"resumen por repo (Gemini)"| S["_summary.md"]
    A -->|"commit si cambia"| C[("corpus/")]
    S --> C
  end
  subgraph "Mi servidor (miniPC)"
    C --> L["Carga y troceado"]
    L --> I["Índice: BM25 + enrutado por embeddings"]
    I --> AN["Prompt con fragmentos numerados"]
    AN -->|"qwen2.5:3b"| M["Modelo local (Ollama)"]
    M --> F["Validar citas y filtrar salida"]
  end
  V["Visitante: widget en la web"] -->|"Turnstile"| CF["Cloudflare"]
  CF -->|"túnel saliente"| API["API: límites, filtros, registro"]
  API --> I
  F --> API
```

## El corpus

### Qué entra

Un repositorio entra en el corpus si es **público** y tiene el topic `rag-corpus`. De cada uno se descargan:

- Todos los ficheros `*.md`, a cualquier profundidad.
- Los cuadernos `.ipynb`, solo con sus celdas de markdown (sin código ni salidas).

La lista de tipos es deliberadamente positiva: lo que no encaja, no entra, aunque esté en un repositorio público. Además se descarta cualquier ruta con nombre de secreto (`.env`, `*secret*`, `*token*`, `*credential*`, `*.key`, `*.pem`).

Un repositorio que pierde el topic o pasa a privado desaparece del corpus en la siguiente ejecución.

### Cómo se organiza

```
corpus/
  manifest.json          último commit descargado de cada repo
  <repo>/
    _summary.md          resumen general del repo
    sources/             los .md del repo, aplanados
      README.md
      docs__guia__intro.md        docs/guia/intro.md
```

Cada fichero de `sources/` empieza con una cabecera que indica su origen (repositorio, ruta y commit). De ahí sale la URL exacta de GitHub que se cita en la respuesta.

### Regeneración

Una Action diaria (también manual o por evento) hace tres cosas:

1. Descarga solo los repositorios cuyo último commit ha cambiado (compara con `manifest.json`).
2. Escribe un resumen de 150 a 250 palabras por repositorio con un modelo de lenguaje remoto de nivel gratuito. Guarda un hash de las fuentes y solo vuelve a llamar a la API si cambian.
3. Hace commit del corpus solo si hay cambios.

## Recuperación

### Troceado

Cada documento se trocea por párrafos agrupados bajo su encabezado, con un máximo de 1 200 caracteres por fragmento. Cada fragmento guarda su repositorio, su ruta y la URL de origen.

### Búsqueda por palabras (BM25)

- Tokenización en minúsculas, sin acentos y sin palabras vacías, con *stemming* en español.
- Los resúmenes de repositorio puntúan ×1,5 frente al resto.
- Como máximo 2 fragmentos del mismo fichero, para que un cuaderno largo no ocupe todos los huecos.

### Enrutado por significado

La búsqueda por palabras no relaciona «formación» con «cursa el máster». Para eso se incrusta la pregunta con un modelo de embeddings pequeño (`bge-m3`) y se compara con los **resúmenes** de cada repositorio, que son pocos y se calculan una vez (con caché). El repositorio más cercano en significado pasa al primer lugar y su resumen se coloca al principio de los resultados. Si dos repositorios quedan casi empatados, desempata la búsqueda por palabras.

Si el servicio de embeddings no responde, el sistema sigue solo con BM25.

## Respuesta

1. **Saludos.** Se responden con un texto fijo, sin usar el modelo.
2. **Prompt.** Se recuperan 4 fragmentos, se numeran `[S1]`…`[S4]` y se pasan al modelo como **datos**, con una etiqueta corta, no la URL. El prompt de sistema pide citar cada afirmación, responder solo con esos fragmentos y decir «no lo sé» si ninguno trata el tema.
3. **Generación.** Un modelo pequeño ejecutado en local con Ollama (`qwen2.5:3b`), temperatura 0, contexto de 4 096 tokens y un tope de 300 tokens de salida.
4. **Validación.** El programa, no el modelo, comprueba la respuesta: elimina las citas que apuntan a fragmentos inexistentes y decide la lista de fuentes (las citadas o, si no hay ninguna, las recuperadas).
5. **«No lo sé».** Si la respuesta es una negativa, se sustituye por un mensaje fijo con el enlace de contacto. En streaming, los primeros caracteres se retienen hasta saber si la respuesta empieza así, para no enseñar la negativa del modelo tal cual.
6. **Filtro de salida.** Se eliminan direcciones IP privadas, correos no autorizados, tokens y nombres de host internos antes de enviar nada.

## Interfaz web

Una API HTTP mínima (biblioteca estándar de Python, sin framework) con un único endpoint de preguntas, que responde en streaming, y un endpoint de salud. En la web, un widget flotante la llama con `fetch`. Detalles de publicación y protección en [DESPLIEGUE.md](DESPLIEGUE.md); riesgos y controles en [RIESGOS.md](RIESGOS.md).

## Flujo de una pregunta

```
pregunta
  → captcha y límites           (rechazo antes de gastar CPU)
  → filtro de entrada           (intentos de extraer instrucciones)
  → saludo?                     → respuesta fija
  → búsqueda BM25 + enrutado por resumen
  → prompt: fragmentos [S1..S4] + pregunta
  → modelo local (qwen2.5:3b, temperatura 0)
  → validar citas, «no lo sé», filtro de salida
  → respuesta + «Fuentes:» con URLs de GitHub
```

## Evaluación

- Un conjunto de preguntas de referencia, cada una con el repositorio esperado y palabras clave. Algunas esperan «no lo sé» a propósito.
- Un script mide la recuperación (¿aparece el repositorio esperado entre los resultados?) y, opcionalmente, las respuestas: palabras clave, citas válidas y «no lo sé» solo cuando corresponde.
- Los tests incluyen un control de seguridad sobre el propio corpus: buscan IPs, claves privadas, tokens y contraseñas. Si el corpus contiene algo así, los tests fallan.

## Decisiones de diseño

| Decisión | Motivo |
|---|---|
| Modelo pequeño y local | Sin coste por pregunta ni dependencia de un proveedor para responder. A cambio, es lento y limitado. |
| Una generación a la vez | El servidor es pequeño y no tiene GPU. Si está ocupado, la API responde 429. |
| Corpus solo de repositorios públicos | Lo que el asistente puede decir ya es público. Una fuga desde el corpus no revela nada nuevo. |
| Fuentes decididas por el programa | Un modelo pequeño inventa citas. Se valida todo lo que sale. |
| Un resumen por repositorio con una API externa | La primera versión daba al modelo trozos de markdown tal cual y las respuestas quedaban inconclusas casi siempre: demasiado texto y poca información esencial para un modelo de 3B. Un modelo mejor extrae lo necesario. Se usa el nivel gratuito de Gemini porque mis repositorios cambian poco y cada llamada gasta pocos tokens; el hash de las fuentes evita llamadas innecesarias. |
| Embeddings solo de resúmenes | Pocos vectores, caché sencilla y suficiente para elegir el repositorio. |
| Sin base de datos vectorial | El corpus cabe en memoria; BM25 más enrutado bastan. |
| Sin cola ni Kafka | Una sola generación concurrente: un semáforo en memoria es suficiente. |
