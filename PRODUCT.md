# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Dueño/a, gerente de administración, jefe/a de bodega o encargado/a de compras de una pyme chilena. No es necesariamente técnico. Hoy lleva reportes, stock, compras o correos a mano entre Excel, documentos y su ERP, y depende de una o dos personas para que los números cuadren. Busca entender qué parte de ese trabajo se puede automatizar y quién puede hacerlo sin armar un área de TI.

Secundario (inferido de la página): quien evalúa proveedores de tecnología para la pyme y necesita ver alcance y forma de trabajo antes de escribir.

## Product Purpose

Landing page de Esper Solutions, consultoría de automatización, inventarios y datos para pymes en Chile. Explica los servicios, muestra cómo trabaja el equipo y abre una conversación de 30 minutos por formulario. El éxito es una primera conversación con una pyme que tiene el problema descrito en la página.

## Positioning

Criterio de operaciones antes que herramienta: conecta Excel, Microsoft 365 y el ERP del cliente, con experiencia real en abastecimiento, inventario y logística. Es trabajo a medida para pymes, no reventa de software.

## Operating Context

- Servicio remoto en todo Chile; las visitas a terreno se coordinan y se consideran en el alcance.
- Español de Chile (es-CL).
- Herramientas que se nombran: Excel, Microsoft 365, Power BI, ERP, Power Query, Apps Script, Python, Sheets.
- 10 servicios publicados en tarjetas: automatización de reportes, control de inventario y compras, dashboards, asistentes de IA, Microsoft 365 y colaboración, seguridad y continuidad, automatización e integraciones, capacitación, documentación de procesos y manuales, diseño y renovación web.
- Etapas del trabajo: Diagnóstico, Propuesta, Implementación, Entrega y continuidad.
- Sin precios ni condiciones de pago publicados; el diagnóstico no se anuncia como gratuito.

## Capabilities and Constraints

- Un solo `index.html` estático, CSS y JS en línea, sin frameworks; publicado en GitHub Pages (`gainciarte.github.io`).
- 10 tarjetas de servicio que abren un `<dialog>` con «Qué incluye», «Qué necesitamos de ti» y «Plazo típico».
- 6 preguntas frecuentes en `<details>`.
- Formulario de contacto (Web3Forms, con FormSubmit de respaldo) que lleva a `gracias.html`.
- No hay casos de clientes ni testimonios todavía: no se fabrican.
- No se nombran herramientas internas (p. ej. Cronos).
- Sin datos personales en el pie.

## Brand Commitments

- Nombre: **Esper Solutions** (antes Esper TI y Proyecto TI).
- Paleta: `--ink #161a17`, `--paper #fcfcfa`, `--surface #f0f1ea`, `--line #d7d9cf`, `--muted #5b6157`, `--signal #f2c300`, `--petrol #0f3d34`, `--warn #a8410f`.
- Tipografía: IBM Plex Sans e IBM Plex Mono.
- Marca: tres barras horizontales (la de arriba amarilla), SVG en línea.
- Voz: primera persona del plural (nosotros), directa, específica, sin superlativo vacío; el tuteo no, tratamiento de «tú» en los llamados («tu pyme»).

## Evidence on Hand

- Contenido de servicios y alcances en las fichas de `Effort/Proyectos/Esper Solutions/Servicios/` del vault de Gustavo.
- Formulario probado de punta a punta el 26-dic-2026 (correo recibido).
- Página validada como completa el 26-dic-2026.
- Ausencias que no se deben inventar: casos, testimonios, cifras de clientes, precios, equipo con nombre y foto.

## Product Principles

- Solo se ofrecen servicios que Gustavo puede hacer; no se afirman herramientas que no usó.
- Cada tarea del cliente debe volverse un flujo de trabajo con dueño, no una dependencia de una persona.
- Los datos del cliente se trabajan en sus archivos y cuentas, con el acceso mínimo necesario, y se quedan en su empresa.
- B2B, pymes primero (decisión de Gustavo, 20-nov-2026).
- Lo que no está en la propuesta escrita no está incluido.

## Accessibility & Inclusion

- Se busca el estándar WCAG 2.1 AA; la landing se validó sin violaciones de accesibilidad el 9-dic-2026.
- HTML semántico, enlace «Saltar al contenido», foco visible (`:focus-visible`), `prefers-reduced-motion` respetado en las animaciones y los diálogos con `<dialog>` nativo.
