# Esper Solutions — sitio público

Landing de Esper Solutions (automatización, inventarios y datos para pymes). Un solo `index.html` con CSS y JS en línea, sin frameworks ni build: se publica tal cual en GitHub Pages.

- **Publicado en:** https://gainciarte.github.io/ (repo `Gainciarte/Gainciarte.github.io`, rama `main`, raíz del repo).
- **Dominio previsto:** `espersolutions.cl` (aún no comprado).

## Archivos

- `index.html` — la página completa: portada, situación, diez tarjetas de servicio con sus diálogos (`d-svc-1` a `d-svc-10`), «Cómo trabajamos», preguntas, formulario de contacto y política de privacidad (`privacidad`).
- `og.png` — imagen para compartir en redes (1200×630).
- `gracias.html` — página de confirmación del formulario.
- `404.html` — página de error.
- `robots.txt`, `sitemap.xml` — indexación.
- `README.md` — este archivo.

## Publicar en GitHub Pages

1. El repo es `Gainciarte/Gainciarte.github.io`; se sube a `main` y Pages sirve la raíz.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
3. Dominio propio (`espersolutions.cl`):
   - En Cloudflare, cuatro registros `A` a 185.199.108.153, 185.199.109.153, 185.199.110.153 y 185.199.111.153, y `CNAME www` a `gainciarte.github.io`.
   - Agregar el archivo `CNAME` con `espersolutions.cl` (sin salto de línea extra) y ponerlo como *Custom domain* en Pages.
   - Marcar *Enforce HTTPS*.
   - **Al pasar al dominio, cambiar de `gainciarte.github.io` a `https://espersolutions.cl/`:** el `canonical`, `og:url`, `og:image`, la URL del `sitemap.xml`, la línea `Sitemap:` de `robots.txt` y el campo oculto `redirect` del formulario (hoy `https://gainciarte.github.io/gracias.html`).
   - Después: Search Console con el sitemap enviado.
4. **Subpáginas y subdominios:** GitHub Pages sirve cualquier archivo o carpeta del repo, así que una página por servicio sería, por ejemplo, `/servicios/inventario.html`. Los subdominios (`inventario.espersolutions.cl`) requieren un `CNAME` propio y otro dominio en Pages; para este sitio no se recomiendan.

## Formulario

- **Vía principal: Web3Forms.** `fetch` a `https://api.web3forms.com/submit` con la clave pública del input oculto `access_key`; al responder bien, muestra el mensaje en la misma página y limpia el formulario.
- **Respaldo: FormSubmit.** `action="https://formsubmit.co/gustavoainciarte@gmail.com"`, con `_subject`, `_captcha=false`, `_template=table` y `redirect` a `gracias.html`. Si Web3Forms falla o no responde en 15 segundos, se hace `form.submit()` y se llega a `gracias.html`.
- **FormSubmit exige activación:** el primer envío desde el sitio real manda un correo de activación a `gustavoainciarte@gmail.com`; hay que abrirlo y confirmar. Sin eso, el respaldo no entrega. (La vía Web3Forms no lo necesita: probada de punta a punta el 26-dic-2026, con correo recibido.)
- Si en algún momento se cambia el destino o el proveedor, se editan el `action` y/o la URL del `fetch` y la clave en el mismo archivo.
- El formulario pide consentimiento (checkbox obligatorio) y enlaza la política de privacidad.

## Cómo editar textos

Todo el texto está en `index.html`: las diez tarjetas de servicio y sus diálogos, las preguntas, el proceso, la política de privacidad y el formulario. No hace falta tocar CSS para cambiar contenido.

## Criterios de contenido

- Se habla en primera persona del plural: es una empresa, no una persona.
- No se publican precios, montos ni condiciones de pago: el detalle se ve en la conversación.
- **No se anuncia el diagnóstico como gratuito:** es gratuito por lanzamiento y se acuerda con el cliente por llamada.
- No se muestran casos de clientes todavía.
- No se nombran las herramientas internas de la casa; se habla de lo que se entrega.
- **Quedan fuera a propósito:** instalación de Hermes y Cronos (uso interno, no se publicita), extracción de datos y web scraping, migración de correo y archivos, y soporte y optimización de equipos (este último queda cubierto dentro de la tarjeta de seguridad). Son cosas que se pueden hacer y se concretan directamente con el cliente.

## Pendientes conocidos

- Dominio `espersolutions.cl` y los cambios de metadatos y del formulario que dependen de él (lista arriba).
- Search Console con el sitemap, cuando exista el dominio.
- Página por servicio: no decidido; hoy la página está completa para el alcance de consultoría.
