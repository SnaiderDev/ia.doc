---
name: style
description: Define el estilo de presentación de ia.doc y se usa siempre que se redacte o modifique documentación de contenido en Markdown.
---

# 🎨 Estilo de presentación

**Reglas de jerarquía visual y badges para la documentación de ia.doc**

## 📌 Aplicación

Estas reglas son obligatorias y sin excepciones para todo documento de contenido nuevo o modificado. Se consideran documentos de contenido los archivos Markdown que presentan información del proyecto, como el `README` o las páginas de documentación.

`AGENTS.md`, los archivos de `.opencode/agents/` y los de `.opencode/skills/` son archivos de configuración o instrucciones: no son documentos de contenido y no se reformatean con esta skill.

Esta skill regula únicamente la jerarquía, las secciones, los separadores, los badges y la tabla comparativa. No impone énfasis, blockquotes, tono explicativo, ejemplos ni listas de verificación.

## 🏗️ Jerarquía y secciones

- El documento comienza con un único H1 (`#`) y su título incluye un emoji.
- Inmediatamente después del H1 va un subtítulo en negrita, en una línea independiente, que resume el contenido.
- Cada sección principal usa un H2 (`##`) y su título incluye un emoji.
- Se escribe un separador `---` entre la cabecera y la primera sección, y entre cada dos secciones consecutivas.
- El documento cierra con la tabla comparativa; después de ella no se escribe ningún separador ni contenido adicional.

## 🖼️ Badges e imágenes

- Los badges de shields.io se colocan en la cabecera, inmediatamente después del subtítulo y antes del primer separador.
- Cada badge es una imagen Markdown que apunta a `img.shields.io` y usa el parámetro `style=for-the-badge`.
- Cada imagen lleva un texto alternativo descriptivo en español que identifica el badge.
- Los badges resumen los temas o tecnologías del documento; su cantidad, sus textos y sus colores dependen del contenido.

## 📊 Tabla comparativa final

- La última sección se titula con un H2 con emoji y contiene una tabla comparativa en sintaxis GFM.
- La tabla incluye una fila de encabezados, una fila de separación y al menos una fila de datos por concepto comparado.
- La tabla es el último bloque del documento y compara los conceptos centrales tratados.
- Las columnas y su contenido se definen según el documento; no hay columnas fijas.
