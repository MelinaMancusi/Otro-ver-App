# otrover — landing del proyecto

Landing de **Otro Ver**, Lab VIII / Diseño UTDT 2026.
Melina Mancusi y Marco Antonio Scavuzzo.

Es un sitio estático: HTML, CSS y JS en un solo `index.html`, con las imágenes y la fuente del logo en `assets/`. No hace falta instalar nada.

## Publicar en GitHub Pages

1. Creá un repositorio nuevo y público en GitHub, por ejemplo `otrover-landing`.
2. Subí el contenido de esta carpeta tal cual: `index.html`, `README.md`, `.nojekyll` y la carpeta `assets/`. El `index.html` tiene que quedar en la raíz del repo, no adentro de otra carpeta.
3. En el repo andá a **Settings → Pages → Build and deployment → Source: Deploy from a branch**. Elegí `main` y `/ (root)`, y guardá.
4. En uno o dos minutos el sitio queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Qué editar

Al principio del `<script>`, al final de `index.html`:

- `VIDEO_URL`: el link del video de YouTube.
- `RECURSOS`: las tarjetas de "Otras piezas del proyecto" (la app, la bitácora y el panel).
- `FICHAS`: los textos, fotos y materiales de cada pieza.

Para cambiar una imagen, reemplazala en `assets/img/` por otra con el mismo nombre de archivo.
