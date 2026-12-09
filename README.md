# Esper Solutions — sitio público

Landing de Esper Solutions (automatización, inventarios y datos para pymes). Un solo `index.html`, sin frameworks ni build: se publica tal cual en GitHub Pages.

## Archivos

- `index.html` — la página completa (CSS y JS en línea; solo carga las tipografías desde Google Fonts).
- `og.png` — imagen para compartir en redes (1200×630).
- `404.html` — página de error.
- `robots.txt`, `sitemap.xml` — indexación.

## Publicar en GitHub Pages

1. Crear el repositorio (por ejemplo `Gainciarte/esperti-site`) y subir estos archivos a `main`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
3. Dominio propio: agregar `espersolutions.cl` en *Custom domain* (el DNS va en Cloudflare: `A` a 185.199.108.153, .109, .110, .111 y `CNAME www` a `gainciarte.github.io`), marcar *Enforce HTTPS*.
4. Cuando el dominio esté activo, agregar el archivo `CNAME` con `espersolutions.cl` dentro.

## Formulario

Usa FormSubmit (`https://formsubmit.co/…`) con respaldo nativo. **El primer envío** desde el sitio real manda un correo de activación a la casilla configurada: hay que abrirlo y confirmar. Mientras eso no pase, el formulario no entrega.

Para cambiar el destino o pasar a un servicio propio, se edita el `action` del formulario y la URL del `fetch` en el mismo archivo.

## Cómo editar textos

Todo el texto está en `index.html`: las seis fichas de servicio y sus diálogos (`<dialog id="d-svc-…">`), las preguntas y el formulario. No hay que tocar CSS para cambiar contenido.

## Criterios de contenido

- Se habla en primera persona del plural: es una empresa, no una persona.
- No se publican precios, montos ni condiciones de pago: el detalle se ve en la conversación.
- No se muestran casos de clientes todavía.
- No se nombran las herramientas internas de la casa; se habla de lo que se entrega.

## Pendientes conocidos

- Dominio definitivo (`espersolutions.cl` a verificar).
- Reemplazar el enlace de WhatsApp si cambia el número de atención comercial.
