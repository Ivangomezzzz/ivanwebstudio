# Auditoría — Iván Web Studio (borrador, sin publicar)

**Fecha:** 10 de diciembre de 2026
**Sitio:** https://ivangomezzzz.github.io/ivanwebstudio/
**Repo:** `Ivangomezzzz/ivanwebstudio`, rama `main`
**Archivos revisados en vivo (GitHub CLI, solo lectura):** `index.html` (SHA `802406ff…`, coincide con `original-index.html`), `restaurantes.html`, `barberias.html`, `gimnasios.html`, `robots.txt`, `sitemap.xml`, `style.css`, `favicon.svg`, `logo bueno.png`, `og-image.png`. Además se comprobó en vivo que `restaurantes.html` se sirve y que `robots.txt` contiene el error descrito abajo. `clinicas.html` no existe en el repo (error 404 de la API de GitHub).
**Entregables de esta tarea:** `primera-conversacion/index.html` (parte de `improved-index.html`, con un solo cambio) y `primera-conversacion/robots.txt` (corrección del error de `robots.txt`, lista para subir junto al `index.html` cuando Iván lo apruebe). **No se ha publicado nada, no se ha creado ninguna rama ni se ha tocado el repo.**

## Resumen

La web está en buen estado: no hay enlaces internos rotos, los títulos y descripciones son únicos, el viewport móvil está en las 4 páginas, no hay imágenes sin `alt` (no hay ninguna etiqueta `<img>`), no hay fuentes ni scripts externos, y el botón fijo de WhatsApp existe en la portada. Se encontró **1 error grave** (la URL del sitemap en `robots.txt` tiene una errata y apunta a un dominio que no existe), **1 fricción de contacto real** (el número de WhatsApp en la sección de contacto era texto plano, sin enlace) y varias **cosas pendientes que no son errores del `index.html`** y que se dejan para otras tareas.

## 1. Errores encontrados (con evidencia)

### 1.1. GRAVE — `robots.txt`: la URL del sitemap tiene una errata y no existe
- **Evidencia:** `robots.txt`, línea 3 (en vivo, comprobado también en https://ivangomezzzz.github.io/ivanwebstudio/robots.txt): `Sitemap: https://ivangomezz.github.io/ivanwebstudio/sitemap.xml` — falta una `z` (`ivangomezz` en lugar de `ivangomezzzz`). Ese subdominio no es el del sitio, así que Google no encuentra el sitemap por esta vía.
- **Efecto:** el sitemap no se descubre desde `robots.txt`. El sitemap en sí está bien (ver 2.3).
- **Arreglo:** se entrega `primera-conversacion/robots.txt` corregido (una sola línea: `Sitemap: https://ivangomezzzz.github.io/ivanwebstudio/sitemap.xml`). Es un archivo aparte del `index.html`; hay que subirlo al repo junto con el nuevo `index.html` cuando se publique. No se ha tocado el repo.

### 1.2. Contacto — el número de WhatsApp en la sección de contacto era texto plano
- **Evidencia:** `improved-index.html`, línea 252: `<p>WhatsApp: +34 622 18 53 19<br>Email: …` — el número no era un enlace. En el resto de la página WhatsApp sí es enlace `wa.me` (hero, test de ficha, botón de contacto y botón fijo), así que un visitante que copiaba el número desde esa línea tenía que hacerlo a mano. En el móvil no se podía pulsar para abrir el chat.
- **Arreglo aplicado en `primera-conversacion/index.html`, línea 252:** el número ahora es `<a href="https://wa.me/34622185319">+34 622 18 53 19</a>`.
- **Decisión:** enlace `wa.me` simple, sin `data-wa` y sin texto prellenado. Los botones `data-wa` reescriben el enlace con el texto de la propuesta; en esta línea el número es solo una vía de contacto, no el envío de la propuesta, así que se deja como enlace limpio al chat. No se añadió además un enlace `tel:`: el canal de contacto del sitio es WhatsApp y duplicar el mismo número con dos destinos distintos confunde. Si Iván prefiere que también se pueda llamar, se puede añadir después.

## 2. Comprobado y sin errores (con evidencia)

### 2.1. Enlaces internos: ninguno roto
- Los 3 enlaces del pie de `index.html` (`restaurantes.html`, `barberias.html`, `gimnasios.html`) existen en el repo (SHA verificados) y `restaurantes.html` se sirve en vivo.
- Todos los anclajes internos del `index.html` (`#inicio`, `#tu-web`, `#calculadora`, `#ficha`, `#planes`, `#faq`, `#contacto`, `#legal`) tienen su `id` correspondiente; no hay anclajes huérfanos ni `id` duplicados (comprobado por listado: cada `id` aparece una sola vez).
- Las páginas de sector enlazan a `index.html`, `index.html#planes` e `index.html#legal`, que existen.
- No hay ningún enlace `http://` (todo es `https://`).

### 2.2. Títulos y descripciones: únicos, sin duplicados
- `index.html`: «Diseño web para negocios en Murcia | Iván Web Studio».
- `restaurantes.html`: «Diseño web para restaurantes y bares en Murcia | Iván Web Studio».
- `barberias.html`: «Diseño web para barberías y peluquerías en Murcia | Iván Web Studio».
- `gimnasios.html`: «Diseño web para gimnasios y centros deportivos en Murcia | Iván Web Studio».
- Las 4 descripciones `meta` son distintas y propias de cada página. Las 4 `canonical` apuntan a su URL correcta.

### 2.3. Sitemap: correcto y completo
- `sitemap.xml` lista las 4 páginas (`/`, `restaurantes.html`, `barberias.html`, `gimnasios.html`) con `lastmod` 2026-12-07. No falta ninguna página existente ni sobra ninguna inexistente. Su único problema era la errata de `robots.txt` (1.1), no el sitemap en sí.

### 2.4. Meta y viewport móvil
- Las 4 páginas tienen `<html lang="es">`, `<meta charset="utf-8">` y `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- `index.html` tiene `og:title`, `og:description`, `og:url`, `og:image` con `width`/`height`/`alt`, `twitter:card`, `theme-color`, `favicon.svg` (existe en el repo, 8 KB) y JSON-LD (`ProfessionalService` + `FAQPage`). Las páginas de sector tienen `og:title`, `og:description`, `og:url` y `og:image`, pero no `og:image:width/height`, ni `twitter:card`, ni JSON-LD (ver 3.3).
- Un solo `<h1>` por página.

### 2.5. Imágenes y `alt`
- No hay ninguna etiqueta `<img>` en ninguna de las 4 páginas, así que no hay ninguna imagen sin `alt`. La web no carga imágenes de contenido: el logotipo es texto y el avatar es una inicial.
- `og-image.png` (50 KB según el dato facilitado) solo se usa como `og:image` en las 4 páginas; es un tamaño aceptable para compartir en redes. Sus dimensiones reales (se declaran 1200×630) no se pudieron verificar: ver 4.1.

### 2.6. Velocidad
- `index.html` mejorado: 35.136 bytes, CSS y JS en línea, sin fuentes externas, sin scripts de terceros, sin imágenes en la página y sin peticiones a otros dominios (salvo `wa.me` al pulsar y `schema.org` solo como texto del JSON-LD). No hay nada que optimizar aquí: el CSS en línea es deliberado y el tamaño es pequeño.
- Las páginas de sector pesan ~5 KB cada una, también con CSS en línea.

### 2.7. IVA
- No aparece «IVA incluido» ni «+IVA» como hecho en ningún sitio. En `primera-conversacion/index.html` se mantiene el marcador **[PENDIENTE: IVA]** bajo los planes (línea 213) y la FAQ «¿Los precios incluyen IVA? ¿Emitís factura?» sigue marcada como pendiente (línea 243). Los precios siguen siendo 49 €, 89 € y 149 € al mes. Falta la decisión de Iván; no se ha asumido nada.

### 2.8. Botón de contacto fijo
- En `index.html` existe el botón fijo de WhatsApp (`<a class="btn wa" data-wa href="https://wa.me/34622185319">WhatsApp</a>`, al final del `body`). En las páginas de sector no existe (ver 3.3).

## 3. Cosas que NO se han cambiado (y por qué)

### 3.1. `style.css` huérfano (17,5 KB) y `logo bueno.png` sin usar (173 KB)
- **Hecho verificado:** ninguna de las 4 páginas referencia `style.css` (ningún `<link>`). Es un diseño antiguo y distinto (fondo oscuro, fuente `Inter`, colores azul claro `#7ddfff`) que no corresponde con la web actual. Tampoco referencia ninguna imagen: solo menciona `Inter` como nombre de fuente, sin cargarla desde fuera (no hay `@import` ni `fonts.googleapis.com`).
- **Hecho verificado:** `logo bueno.png` no lo referencia ningún HTML ni CSS; es un archivo muerto en el repo.
- **No se ha cambiado nada:** borrar archivos del repo o rediseñar con el logo son decisiones de Iván, no correcciones de errores de la página. Recomendación: borrar `style.css` y `logo bueno.png` del repo, o usar el logo en la cabecera si se quiere imagen de marca. Queda como tarea pendiente, no como error de la auditoría.

### 3.2. No hay página de clínicas, aunque el título y el SEO hablan de clínicas
- **Hecho verificado:** `clinicas.html` no existe en el repo (la API de GitHub devuelve que la ruta no existe). El título de la portada y el JSON-LD mencionan «clínicas», y el constructor ofrece «Clínica» como sector, pero el pie solo enlaza restaurantes, barberías y gimnasios.
- **No se ha cambiado nada:** añadir un enlace a una página que no existe crearía un enlace roto, y quitar «clínicas» del título perdería posicionamiento. La solución es crear `clinicas.html` (tarea aparte, mismo formato que las otras tres páginas de sector) o quitar la mención. Queda pendiente.

### 3.3. Páginas de sector: sin botón fijo de WhatsApp, sin `twitter:card` ni JSON-LD
- **Hecho verificado:** las 3 páginas de sector tienen 2 enlaces `wa.me` cada una (hero y cierre), pero ningún botón fijo, y su `<head>` no incluye `twitter:card`, `og:image:width/height` ni datos estructurados.
- **No se ha cambiado nada:** esta tarea solo entregaba correcciones del `index.html`. Son mejoras menores y coherentes para una tarea aparte que toque las 3 páginas de sector a la vez.

### 3.4. JavaScript y CSS existentes
- No se ha tocado ningún comportamiento: calculadora, test de ficha, generador de texto, constructor de la web de ejemplo, comparador antes/después, modo claro/oscuro y botón de copiar siguen exactamente como en `improved-index.html`. El `diff` entre `improved-index.html` y `primera-conversacion/index.html` muestra una única línea distinta (la 252).

### 3.5. Contenido comercial pendiente (de la tarea anterior, sin cambios)
- Siguen pendientes de Iván, marcados en el propio HTML: IVA (ver 2.7), apellidos/NIF/dirección del aviso legal, y la propuesta de dominio y entrega de archivos al cancelar. No se ha inventado ningún dato, cliente, testimonio ni cifra.

## 4. Comprobaciones que NO se pudieron hacer sin navegador en vivo

- **4.1. Dimensiones reales de `og-image.png`:** la herramienta de lectura de GitHub descarga binarios sin devolver sus dimensiones. Se declara 1200×630 en el `og:image:width/height`; si la imagen real fuera de otro tamaño, la vista previa al compartir podría recortarse. Conviene abrir la imagen y comprobarlo, o regenerarla a 1200×630.
- **4.2. Renderizado visual y móvil real:** no se pudo abrir la web en un navegador para verla en un móvil de verdad (desbordamientos, tamaño del botón fijo, contraste en modo oscuro, funcionamiento del constructor y del comparador al arrastrar). El código no muestra problemas (viewport presente, anchos con `clamp()` y `max-width`, diseño adaptable), pero no está verificado visualmente.
- **4.3. Enlaces `wa.me` pulsados de verdad:** se verificó que existen y apuntan a `https://wa.me/34622185319`, pero no se abrió WhatsApp para confirmar que el chat se abre ni que el texto prellenado (que genera el JavaScript) llega bien.
- **4.4. Rendimiento medido:** no hay medición real de tiempo de carga (Lighthouse/PageSpeed). Por el tamaño y la ausencia de recursos externos, no se espera ningún problema, pero no hay una cifra medida.

## 5. Qué falta para publicar (resumen)

1. Decisión de Iván sobre el IVA (y si emite factura).
2. Apellidos, NIF y dirección para el aviso legal.
3. Confirmar la propuesta de dominio y entrega de archivos al cancelar.
4. Subir `primera-conversacion/index.html` como `index.html` y `primera-conversacion/robots.txt` como `robots.txt` (con aprobación de Iván; esta tarea no publica nada).
5. Pendiente para otras tareas: crear `clinicas.html` o quitar la mención a clínicas; decidir qué hacer con `style.css` y `logo bueno.png`; añadir botón fijo de WhatsApp y metadatos a las páginas de sector; comprobar las dimensiones de `og-image.png` y hacer una revisión visual en móvil.
