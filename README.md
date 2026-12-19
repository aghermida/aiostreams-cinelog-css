# AIOStreams con la identidad de CineLog

Un archivo CSS que cambia el aspecto de AIOStreams (su cliente web): fondo oscuro, dorado `#e8c86a`, titulares en Playfair Display y texto en DM Sans.

Probado con AIOStreams 2.39.1 (nightly 2026.12.13.1639), en escritorio y con una pantalla de móvil simulada.

## Enlaces para copiar

Pega cada dirección donde se indica. En GitHub, cada bloque tiene arriba a la derecha un botón para copiarlo.

**Insignias** (pack completo, 90 insignias). En AIOStreams: **Badges → Packs → Add**.

```
https://raw.githubusercontent.com/aghermida/aiostreams-cinelog-css/main/badges/cinelog.json
```

**Filtros rápidos de idioma.** En AIOStreams: **Settings → Playback → Versions → Quick filters → Import**. Puedes importar uno, otro o los dos.

**Español**, **Inglés**, **No reconocido** y **Español Uncached**:

```
https://raw.githubusercontent.com/aghermida/aiostreams-cinelog-css/main/quick-filters/idiomas.json
```

**Latino** (opcional):

```
https://raw.githubusercontent.com/aghermida/aiostreams-cinelog-css/main/quick-filters/idiomas-extra.json
```

**Si AIOStreams rechaza la dirección de `raw.githubusercontent.com`** (la sirve como texto plano), usa la de jsDelivr, que la sirve como JSON. Su copia se renueva hasta cada 12 horas.

## Badges
```
https://cdn.jsdelivr.net/gh/aghermida/aiostreams-cinelog-css@main/badges/cinelog.json
```

## Quick Filters (ES/EN/UNK)
```
https://cdn.jsdelivr.net/gh/aghermida/aiostreams-cinelog-css@main/quick-filters/idiomas.json
```

## Quick Filters (ES/EN/UNK/ES unc)
```
https://cdn.jsdelivr.net/gh/aghermida/aiostreams-cinelog-css@main/quick-filters/idiomas-extra.json
```

## Usarlo

1. En AIOStreams: **Settings → Theme → Custom CSS**. Pon esta línea como **primera** del cuadro:

   ```css
   @import url("https://cdn.jsdelivr.net/gh/aghermida/aiostreams-cinelog-css@main/cinelog-aiostreams.css");
   ```

2. Pulsa **Apply CSS** y, antes de 15 segundos, **Keep** (si no, AIOStreams lo deshace solo).
3. Recomendado, en la misma pestaña Theme: **Accent** `#e8c86a`, **Background** `#08080f` y quitar las etiquetas de **Background from artwork**. El CSS no puede cambiar los ajustes de la cuenta, solo lo que se pinta.
4. Opcional, el reproductor: este CSS lleva un toque de color y de letra para el estilo «Youtube Player» de la comunidad de AIOStreams (versión 1.5.4, de otra persona; **no está incluido aquí**). Para verlo igual que en el diseño, enciéndelo aparte en la misma pestaña, en **CSS from the community or an address** → «Youtube Player». Sin él, el reproductor sigue siendo el de fábrica y solo cambian el color del progreso, la bolita, el volumen, el círculo de carga y el título; así no está probado.

## Insignias de las versiones (pack completo, opcional)

El pack con las 90 insignias de la lista de versiones: servicio, idioma, ediciones, streaming, codificador, calidad, resolución, IMAX, vídeo, audio y canales. Las 60 insignias de texto (idiomas, ediciones, codificador, calidad, resolución, vídeo, audio y canales) están dibujadas de nuevo con la letra DM Sans, sin iconos, en el negro de CineLog sobre un relleno liso con esquinas de 4 px. Los colores ya vienen dentro del pack: la escala de calidad es azul = lo mejor, luego verde, amarillo, naranja y rojo = lo peor. En los idiomas, ESPAÑOL va en dorado, ENGLISH en azul, MULTI en verde y LATINO en rojo. Los 30 logos de marca (los servicios de streaming, TorBox, RD, IMAX, Dolby y DTS) se quedan como son. Es independiente del CSS: funciona sin él. La insignia UNCACHED busca la palabra `UNCACHED` en el nombre de la versión, así que tu formateador tiene que escribirla (hay una plantilla en [`quick-filters/README.md`](quick-filters/README.md)).

1. En AIOStreams: **Badges → Packs**, pega esta dirección y pulsa **Add**:

   ```
   https://raw.githubusercontent.com/aghermida/aiostreams-cinelog-css/main/badges/cinelog.json
   ```

2. Tus propias insignias van **antes** que las de un pack, y las que comparten grupo son alternativas: solo sale la primera que encaje. Para ver este pack, borra las que tengas en **Your badges**.

Las 90 imágenes están en `badges/img/` (unos 660 KB), así que el pack no depende de ninguna otra web. Los logos son de sus autores (los packs de la comunidad de Xperience y la marca de cada servicio); aquí hay una copia solo para este uso. El texto de las demás es de este proyecto, dibujado con DM Sans (licencia SIL Open Font License). El texto negro tiene al menos 5,2:1 de contraste sobre cada relleno de idioma.

## Filtros rápidos de idioma (opcional)

Las pastillas de encima de la lista de versiones: **Español**, **Inglés**, **No reconocido** y **Español Uncached** (español que aún no está en caché), más una de regalo, **Latino**. **Español Uncached** busca la palabra `UNCACHED` en el nombre de la versión (igual que la insignia UNCACHED del pack), así que necesita que tu formateador la escriba. Se añaden pegando una dirección en **Quick filters → Import**. Qué hace cada una, cómo se probaron y sus límites están en [`quick-filters/README.md`](quick-filters/README.md).

## Quitarlo

- Para una visita: añade `?safe` al final de la dirección.
- Del todo: borra la línea `@import` y pulsa Apply CSS y Keep.

## Qué no está comprobado

Lo único que he visto del reproductor con vídeo es el estilo «Youtube Player» con este toque, en una película sin capítulos: barra, bolita, cápsula de controles, menú del engranaje y título. No lo he visto en pantalla: el círculo de carga, el elemento marcado de un menú, el volumen al arrastrarlo, una película con capítulos, el reproductor de fábrica sin ese estilo, las tarjetas de siguiente episodio, el mini-reproductor, Watch party, la televisión en directo, las pantallas de inicio de sesión, la interfaz de TV, un móvil real y el aro de foco con teclado. Esas reglas están escritas a partir de los nombres estables de AIOStreams, no mirando la pantalla. Ningún texto sobre dorado baja de 4,5:1 de contraste según mis cálculos.

## Notas

- Las tipografías se cargan desde Google Fonts; sin conexión a ellas, la app usa la letra del sistema.
- jsDelivr guarda copias de lo que sirve: su red las renueva cada 12 horas y el navegador puede conservar la suya hasta 7 días (cabeceras `s-maxage=43200` y `max-age=604800`). Un cambio nuevo puede tardar en verse. Para forzarlo en la red de jsDelivr, abre `https://purge.jsdelivr.net/gh/aghermida/aiostreams-cinelog-css@main/cinelog-aiostreams.css`; para saltarte la copia del navegador, recarga con Ctrl+Mayús+R.
- La dirección directa de GitHub (`raw.githubusercontent.com`) no sirve para `@import`: contesta como texto plano y el navegador se niega a aplicarlo como CSS.
- Tras actualizar AIOStreams conviene revisar que los nombres que usa este CSS siguen existiendo.
- Las insignias de color de la lista de versiones (resolución, fuente, audio…) se repintan con una paleta única de cinco colores: azul = lo mejor, luego verde, amarillo, naranja y rojo = lo peor. El CSS reconoce cada insignia por el color con el que viene; las que traen otro color, y las que son una imagen con su color dentro (plataformas, servicio), se quedan como están. Con el pack de arriba no hace falta: ya trae esos mismos colores; sirve para quien use otro pack. Solo comprobado en escritorio, con una película.
