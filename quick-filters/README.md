# Filtros rápidos de idioma

Los filtros rápidos son las pastillas que salen encima de la lista de versiones de AIOStreams. Cada una es una búsqueda con nombre: al pulsarla solo quedan las versiones que cumplen, y la pastilla dice cuántas hay. Se eligen de una en una (para quitar el filtro se pulsa otra vez, o **All**) y funcionan junto con lo que escribas en el buscador.

Aquí hay dos archivos. Importa solo el que quieras.

| Archivo | Pastillas |
|---|---|
| `idiomas.json` | **🇪🇸 Español**, **🇬🇧 Inglés**, **🌍 No reconocido**, **🇪🇸 Español UNCACHED** |
| `idiomas-extra.json` (opcional) | **Latino** |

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
| **🇪🇸 Español** | Versiones con audio en español: idioma «Spanish», o «castellano», «español», `[ESP]`, `ES-EN`, `ES_ES` o «Spanish» entre corchetes en el nombre del archivo o de su carpeta | idioma, archivo y carpeta |
| **🇬🇧 Inglés** | Versiones con audio en inglés (también las que traen más idiomas) | idioma |
| **🌍 No reconocido** | Versiones a las que AIOStreams no ha podido poner idioma (lista vacía o «Unknown») | idioma |
| **🇪🇸 Español UNCACHED** | Español **y** sin caché en el servicio de descarga: las que habría que bajar antes de ver | nombre e idioma |
| **Latino** | «Latino» como idioma, o `latino` / `latam` en el nombre del archivo | idioma, archivo y carpeta |

**🇪🇸 Español UNCACHED** son dos palabras (`uncached spanish`) que tienen que aparecer las dos: «UNCACHED» en el nombre y «Spanish» en el idioma. Como una pastilla no se puede combinar con otra, las dos condiciones van en la misma búsqueda. Para el idioma solo usa el que AIOStreams ha detectado (no mira el nombre del archivo), así no se cuelan títulos como *The Spanish Princess*.

## Qué necesita de tu formateador

Los filtros rápidos no tienen ningún campo de «está en caché»: lo único que ven es el texto que escribe tu formateador. Por eso **🇪🇸 Español UNCACHED** (y la insignia UNCACHED del pack de insignias de este repositorio) buscan una palabra concreta, `UNCACHED`, en el nombre de la versión. Si tu formateador no la escribe, esa pastilla no encontrará nada.

Una forma de que la escriba es esta plantilla para el **nombre** del formateador. Marca solo lo que está **sin** caché y deja en paz lo demás:

```
{stream.library["📚LIBRARY - "||"{?[{service.shortName}] ?}{service.cached::isfalse["🌐 UNCACHED "||""]}"]}🧩 {?{addon.name} ?}
```

Lo que se vería:

| Caso | Nombre de la versión |
|---|---|
| De tu biblioteca | `📚LIBRARY - 🧩 Library` |
| Con caché | `[TB] 🧩 Comet` |
| Sin caché | `[TB] 🌐 UNCACHED 🧩 Comet` |
| Torrent sin servicio | `🧩 Torrentio` |

Dos detalles de la sintaxis de AIOStreams, porque fallan sin avisar (el trozo roto sale escrito tal cual en el nombre): cada rama de un condicional `["...."||"...."]` tiene que ir **entre comillas**, también cuando dentro lleva otra plantilla; y `::isfalse` solo se cumple con `false` de verdad, no con un valor desconocido (un torrent sin servicio no sale como UNCACHED).

## Lo que se probó y lo que no

Las cinco expresiones las lee el lector de filtros de AIOStreams (una copia de su lógica, sacada de su código) y se probaron así:

- **2.216 versiones reales.** 🇪🇸 Español, 🇬🇧 Inglés, 🌍 No reconocido y Latino dan 630, 1.203, 723 y 22 (Español sube a unas 639 con el campo de carpeta de AIOStreams, que esa muestra no tenía). **🇪🇸 Español UNCACHED da 0 con esa muestra**, porque sus nombres son de otro formato de formateador y ninguna estaba marcada.
- **Esas mismas versiones con el nombre de la plantilla de arriba**, marcando una de cada tres como sin caché y una de cada 17 como de biblioteca: de 695 sin caché, 189 están en español y la pastilla encuentra esas 189, ni una más ni una menos.
- **9 casos inventados** para las trampas (sin caché pero en inglés, de biblioteca, español solo en subtítulos, un título con «Spanish», mayúsculas distintas…). Los 9 salen bien.

No se pudo comprobar:

- **Que la lista de versiones use esa plantilla.** No se ha usado ninguna instancia de AIOStreams: mira una versión sin caché en tu lista y comprueba que su nombre lleva `UNCACHED`.
- **El campo de idioma de la app real.** La prueba lo dedujo de la línea de idiomas que enseña cada versión.
- **El botón Import.** Sus pasos salen de la documentación de AIOStreams, no de haberlo pulsado.

## Límites conocidos

- «Spanish» suelto en el nombre del archivo sin corchetes (por ejemplo `Pelicula.DVDRip.Spanish.avi`) no cuenta en **🇪🇸 Español**, porque se confundiría con títulos de películas. En la prueba eran 2 de 2.216. Tampoco cuenta `ESP` sin corchetes; sí `[ESP]`.
- «🌍 No reconocido» no quiere decir que no tenga idioma: muchas de esas versiones (casi una de cada tres) son simplemente archivos cuyo nombre no dice nada del idioma.
