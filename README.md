# Portfolio de Camilo

Sitio estático (HTML + CSS + JS en un solo archivo, sin dependencias). Se abre con doble clic en `index.html`.

## Cambiar datos de contacto
En `index.html`, buscá el bloque `const CONTACT` (al final). Los campos vacíos no se muestran.

## Agregar un trabajo nuevo
1. Preparar dos versiones de la imagen en `assets/` (WebP):
   - `nombre.webp`: tamaño original, calidad ~92 (se usa al ampliar).
   - `nombre-640.webp`: 640 px de ancho, calidad ~90 (se usa en la galería).
2. En `index.html`, dentro de `<div class="grid" id="grid">`, copiar un bloque `<button class="card ...">` y cambiar:
   `data-title`, `data-full`, `src`, `srcset`, `alt`, `width` y `height` (las medidas reales de la imagen).
3. El orden de los bloques es el orden de lectura: los primeros quedan arriba de cada columna.
   La galería reparte el resto sola para que las columnas queden parejas.

## Publicar
Funciona en cualquier hosting estático (GitHub Pages, Vercel, Netlify). En GitHub Pages:
Settings → Pages → Deploy from a branch → `main` / `(root)`.
