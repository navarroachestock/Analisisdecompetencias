# Precios vs competencia · Navarro Ache

Página para comparar los precios de lista de Navarro Ache con los que publican Creta Disegno, Sodimac y Reino Homecenter en sus webs oficiales.

## Archivos

- `index.html`: la página completa. Funciona sola, sin servidor ni base de datos. Los datos van adentro, en `<script id="data">`.
- `datos.json`: los mismos datos en un archivo aparte, para consultarlos o usarlos en otra herramienta. La página no lo necesita.

## Cómo publicarla en GitHub Pages

1. Entrá a github.com, tocá **New repository** y ponele un nombre (por ejemplo `precios-navarro`). Si querés que el link sea público, elegí **Public**.
2. En el repositorio, entrá a **Add file → Upload files**, arrastrá `index.html` (y si querés `datos.json` y `README.md`) y tocá **Commit changes**.
3. Andá a **Settings → Pages**. En **Source** elegí **Deploy from a branch**, en **Branch** elegí `main` y carpeta `/ (root)`, y tocá **Save**.
4. En uno o dos minutos la página queda en `https://TU-USUARIO.github.io/precios-navarro/`.

## Para actualizarla

Volvé a subir el `index.html` nuevo con **Add file → Upload files**: reemplaza al anterior y GitHub Pages se actualiza solo en uno o dos minutos.

## Datos (formato)

- `nav`: productos de Navarro: `[nombre, código, marca, m² por caja, precio de lista, [precio oferta, %, fecha fin] o null]`
- `comp`: precios de la competencia: `[código Navarro, competidor, nombre en su web, precio, unidad (caja/m2/u), precio tachado, url, hay stock, m² por caja según su web, fecha de lectura]`

En la versión de GitHub no se pueden cargar precios a mano desde la página, porque no tiene una base de datos donde guardarlos.
