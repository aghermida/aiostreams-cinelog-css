# Filtros rápidos de idioma

Los filtros rápidos son las pastillas que salen encima de la lista de versiones de AIOStreams. Cada una es una búsqueda con nombre: al pulsarla solo quedan las versiones que cumplen, y la pastilla dice cuántas hay. Se eligen de una en una (para quitar el filtro se pulsa otra vez, o **All**) y funcionan junto con lo que escribas en el buscador.

Aquí hay dos archivos. Importa solo el que quieras.

| Archivo | Pastillas |
|---|---|
| `idiomas.json` | **Español**, **Inglés**, **No reconocido**, **Español Uncached** |
| `idiomas-extra.json` (opcional) | **Español Cached**, **Latino** |

## Cómo añadirlos

En AIOStreams: **Settings → Playback → Versions**, en la parte de **Quick filters**, pulsa **Import** y pega una de estas direcciones. Con una dirección el filtro queda enlazado y la app lo vuelve a pedir de vez en cuando, así que si aquí se corrige algo te llega solo. También vale pegar el contenido del archivo.

```
https://raw.githubusercontent.com/aghermida/aiostreams-cinelog-css/main/quick-filters/idiomas.json
https://raw.githubusercontent.com/aghermida/aiostreams-cinelog-css/main/quick-filters/idiomas-extra.json
```

Tus propios filtros salen antes que los de un pack.

## Qué hace cada uno

AIOStreams guarda el idioma de cada versión como una lista, un idioma por línea. Casi todos los filtros miran esa lista y no el texto de la ficha, porque en la ficha la palabra «Spanish» también aparece en la línea de **subtítulos**: en la prueba, 138 versiones tenían el español solo en subtítulos y no eran en español.

| Pastilla | Qué enseña | Dónde mira |
|---|---|---|
| **Español** | Versiones con audio en español: idioma «Spanish», o «castellano», «español», `[ESP]`, `ES-EN`, `ES_ES` o «Spanish» entre corchetes en el nombre del archivo o de su carpeta | idioma, archivo y carpeta |
| **Inglés** | Versiones con audio en inglés (también las que traen más idiomas) | idioma |
| **No reconocido** | Versiones a las que AIOStreams no ha podido poner idioma (lista vacía o «Unknown») | idioma |
| **Español Uncached** | Español **y** sin caché en el servicio de descarga: las que habría que bajar antes de ver | nombre e idioma |
| **Español Cached** | Español **y** ya en caché: las que se ven al momento | nombre e idioma |
| **Latino** | «Latino» como idioma, o `latino` / `latam` en el nombre del archivo | idioma, archivo y carpeta |

Como una pastilla no se puede combinar con otra, «Uncached» y «Cached» llevan el idioma dentro de la misma expresión. Para el idioma solo usan el que AIOStreams ha detectado (no miran el nombre del archivo): así no se cuelan títulos como *The Spanish Princess*.

### Cómo se reconoce «sin caché»

Cada formato de nombre lo escribe a su manera, y el filtro entiende estas formas:

- `[TB] ⚡ - Comet` es una versión en caché y `[TB] - Comet` (el mismo nombre **sin** ⚡) es una sin caché. Es el formato de las versiones con las que se probó.
- Un ⏳ (lo usan algunos formateadores de AIOStreams), o las palabras «sin caché», «uncached» o «not ready».
- Si la versión viene de tu biblioteca y su nombre empieza por «📚LIBRARY», se trata igual.

Si tu formateador marca la caché de otra manera, esa pastilla no encontrará nada: cambia la parte que dice `⚡` o `⏳` en el archivo por la marca que escriba el tuyo.

## Lo que se probó y lo que no

Se probó con 2.216 versiones reales y con 16 casos inventados para las trampas (español solo en subtítulos, una película con «Spanish» en el título, `Es.Esperanza` con «Es» suelto, mayúsculas, la «ñ»…). Los 16 salen bien. Además, para las 593 versiones con español, «Cached» + «Uncached» suman exactamente 593 y ninguna sale en las dos. Las expresiones se probaron con la misma lógica que usa la app de AIOStreams (la sacada de su código), y el lector de filtros de AIOStreams acepta los seis.

No se pudo comprobar:

- **«Español Uncached» con versiones sin caché de verdad**: en la muestra todas estaban en caché, así que ahí salía 0. El resto de pruebas de esa pastilla fueron con nombres inventados con el mismo formato.
- **El campo de idioma de la app real**: la prueba lo dedujo de la línea de idiomas que enseña cada versión. Si en tu AIOStreams un idioma sale distinto, mira el número de la pastilla frente a lo que esperas.
- **Un filtro dentro de la interfaz**: no se ha usado ninguna instancia de AIOStreams para esto; se comprobó contra su código, no pulsando.

## Límites conocidos

- «Spanish» suelto en el nombre del archivo sin corchetes (por ejemplo `Pelicula.DVDRip.Spanish.avi`) no cuenta, porque se confundiría con títulos de películas. En la prueba eran 2 de 2.216.
- «No reconocido» no quiere decir que no tenga idioma: muchas de esas versiones (casi una de cada tres) son simplemente archivos cuyo nombre no dice nada del idioma.
- En el nombre del archivo, `ESP` sin corchetes tampoco cuenta; sí `[ESP]`.
