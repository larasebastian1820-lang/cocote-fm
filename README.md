# Cocote FM: cómo publicarla y probarla

## Opción A: Netlify Drop (la más rápida, sin cuenta obligatoria)
1. Descomprime `cocote-fm.zip`. Debe quedar una carpeta con `index.html`, `manifest.webmanifest`, `sw.js` y la carpeta `icons`.
2. Abre https://app.netlify.com/drop en la laptop.
3. Arrastra la CARPETA completa (no el zip) a la página.
4. En segundos te da un enlace tipo `https://algo-raro.netlify.app`. Crea una cuenta gratis si quieres que no caduque y para cambiarle el nombre (Site settings → Change site name).

## Opción B: GitHub Pages
1. Crea un repositorio público, por ejemplo `cocote-fm`.
2. Sube los archivos (Add file → Upload files) con `index.html` en la raíz.
3. Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)` → Save.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/cocote-fm/`.

## Probar en el celular
1. Abre el enlace en Chrome (Android) o Safari (iPhone).
2. Inicia sesión en Spotify en ese mismo navegador (open.spotify.com) para escuchar canciones completas.
3. Toca ▶. Si el primer tema no arranca solo, toca ▶ dentro del reproductor de Spotify una vez.
4. Instalar: Android → menú ⋮ → *Instalar app* (o el botón 📲 en Ajustes). iPhone → Compartir → *Agregar a pantalla de inicio*.
5. En Ajustes de locutores prueba las voces y elige las que más te gusten.

## Añadir canciones
En Spotify: Compartir → Copiar enlace de la canción → pégalo en «Añadir canción». Para dejarlas fijas para todos, agrégalas a `BASE_SONGS` en `index.html`.

## Para publicar una actualización
Sube la carpeta otra vez. Si el celular muestra la versión vieja, cambia `cocote-fm-v1` por `v2` en `sw.js` antes de subir.
