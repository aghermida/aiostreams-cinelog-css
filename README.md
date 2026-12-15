# AIOStreams con la identidad de CineLog

Un archivo CSS que cambia el aspecto de AIOStreams (su cliente web): fondo oscuro, dorado `#e8c86a`, titulares en Playfair Display y texto en DM Sans.

Probado con AIOStreams 2.39.1 (nightly 2026.12.13.1639), en escritorio y con una pantalla de móvil simulada.

## Usarlo

1. En AIOStreams: **Settings → Theme → Custom CSS**. Pon esta línea como **primera** del cuadro:

   ```css
   @import url("https://cdn.jsdelivr.net/gh/aghermida/aiostreams-cinelog-css@main/cinelog-aiostreams.css");
   ```

2. Pulsa **Apply CSS** y, antes de 15 segundos, **Keep** (si no, AIOStreams lo deshace solo).
3. Recomendado, en la misma pestaña Theme: **Accent** `#e8c86a`, **Background** `#08080f` y quitar las etiquetas de **Background from artwork**. El CSS no puede cambiar los ajustes de la cuenta, solo lo que se pinta.

## Quitarlo

- Para una visita: añade `?safe` al final de la dirección.
- Del todo: borra la línea `@import` y pulsa Apply CSS y Keep.

## Qué no está comprobado

No lo he visto en pantalla: el reproductor con vídeo, las tarjetas de siguiente episodio, el mini-reproductor, Watch party, la televisión en directo, las pantallas de inicio de sesión, la interfaz de TV, un móvil real y el aro de foco con teclado. Esas reglas están escritas a partir de los nombres estables de AIOStreams, no mirando la pantalla. Ningún texto sobre dorado baja de 4,5:1 de contraste según mis cálculos.

## Notas

- Las tipografías se cargan desde Google Fonts; sin conexión a ellas, la app usa la letra del sistema.
- jsDelivr guarda copias de lo que sirve: su red las renueva cada 12 horas y el navegador puede conservar la suya hasta 7 días (cabeceras `s-maxage=43200` y `max-age=604800`). Un cambio nuevo puede tardar en verse. Para forzarlo en la red de jsDelivr, abre `https://purge.jsdelivr.net/gh/aghermida/aiostreams-cinelog-css@main/cinelog-aiostreams.css`; para saltarte la copia del navegador, recarga con Ctrl+Mayús+R.
- La dirección directa de GitHub (`raw.githubusercontent.com`) no sirve para `@import`: contesta como texto plano y el navegador se niega a aplicarlo como CSS.
- Tras actualizar AIOStreams conviene revisar que los nombres que usa este CSS siguen existiendo.
