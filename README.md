README — Home multi‑unidades (Unas tapitas de español)
===============================================================

Qué es
------
Este paquete contiene un `index.html` de portada con tarjetas para varias unidades:
- Mi colegio / instituto  → /pages/mi-colegio.html
- La casa                 → /pages/la-casa.html
- La familia              → /pages/la-familia.html
- Materiales              → /pages/materiales.html
- Otras unidades          → /pages/

Cómo usar
---------
1) Copia **index.html** a la **raíz** de tu sitio (al lado de /pages y /assets).
2) Publica de nuevo (Netlify / tu hosting).
3) Prueba los botones de cada tarjeta.

Notas de rutas
--------------
- Si tus páginas se llaman sin `.html` (p.ej. `/pages/la-casa`), cambia el vínculo en `index.html`.
- Mantén los recursos de cada tema (PDF/DOCX/PPT) en `/assets/` y enlaza siempre con rutas absolutas: `/assets/archivo.pdf`.

Sugerencia
----------
Para cada unidad, dentro de `/pages/tu-unidad.html`, añade un bloque de “Recursos” con:
- Mindmap (si existe) → `/pages/tu-unidad/mindmap.html`
- Handout → `/assets/handout_tu_unidad_EDITABLE.pdf`
- Soluciones → `/assets/handout_tu_unidad_SOLUCIONES.pdf`
- Presentación → `/assets/presentacion_tu_unidad.pptx`
- Wordwall → enlaces externos
