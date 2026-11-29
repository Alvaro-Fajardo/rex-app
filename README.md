# Calculadora Balística REX — versión offline (PWA)

App instalable que funciona **sin conexión**. Todos los datos del tirador (rifles,
munición, dianas, ajustes) se guardan en el propio dispositivo.

## Archivos

| Archivo | Qué hace |
|---|---|
| `index.html` | La app completa en un solo archivo (incluye portada, armas, tarjeta, datos, tabla, dianas, visor, retículas). |
| `sw.js` | Service worker: guarda la app en el dispositivo y la sirve sin red. |
| `manifest.webmanifest` | Nombre, iconos y modo aplicación (pantalla completa, sin barra del navegador). |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | Iconos para el móvil y el escritorio. |
| `vercel.json` | Cabeceras: el service worker y el HTML siempre se revalidan, el manifiesto se sirve con su tipo correcto. |

## Cómo se instala

- **Android / Chrome**: al abrir la web aparece el botón **Instalar app** dentro de la propia app, o bien menú ⋮ → *Instalar aplicación*.
- **iPhone / Safari**: botón Compartir → *Añadir a pantalla de inicio*.
- **Ordenador (Chrome/Edge)**: icono de instalar en la barra de direcciones.

Una vez instalada, se abre desde su icono y arranca **sin internet**. En la primera
visita conviene abrirla una vez con conexión para que se guarde todo.

## Qué funciona sin conexión

- Cálculo balístico completo (caída, viento, Coriolis, Eötvös, ángulo de inclinación, clics…).
- Tus rifles, municiones y dianas guardados en el dispositivo.
- Visor, retículas, tabla de tiro y tarjeta.

## Qué necesita internet (y solo eso)

- **Tiempo actual (GPS)**: consulta la previsión (Open-Meteo). Si no hay red, avisa y los datos se meten a mano.
- **Buscar fotos de rifle o de dianas**: usa Wikimedia/Bing para traer imágenes.
- **Subir la app nueva**: cuando se actualiza, la recoge en segundo plano en la siguiente visita con conexión.

## Notas

- La primera vez que se abre con red, el service worker tarda un instante en guardar la app.
  Si se abre y se cierra de inmediato, puede que aún no esté completa: basta con volver a abrirla una vez.
- Al publicar una versión nueva, cambia `VERSION` en `sw.js` para forzar la actualización.
