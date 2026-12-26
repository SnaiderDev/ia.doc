---
name: md-style
description: Define el estilo de presentación de documentación en archivos Markdown.
---

# <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Est%C3%A1ndar%20de%20estilo%20Markdown%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-111827?style=for-the-badge" alt="Estándar de estilo Markdown" width="100%">

<p align="center"><img src="https://img.shields.io/badge/-%22%20Definir%20las%20reglas%20de%20estructura%2C%20presentaci%C3%B3n%20y%20validaci%C3%B3n%20Markdown.%20%22-334155?style=for-the-badge" alt="&quot; Definir las reglas de estructura, presentación y validación Markdown. &quot;"></p>

---

<p align="center"><strong>📒 Palabras clave</strong></p>

<p align="center"><img src="https://img.shields.io/badge/-Markdown-000000?style=flat&logo=markdown&logoColor=white" alt="Markdown"> <img src="https://img.shields.io/badge/-Banners-2575fc?style=flat" alt="Banners"> <img src="https://img.shields.io/badge/-Insignias-6a11cb?style=flat" alt="Insignias"> <img src="https://img.shields.io/badge/-Iconos-0f766e?style=flat" alt="Iconos"> <img src="https://img.shields.io/badge/-Separadores-b45309?style=flat" alt="Separadores"> <img src="https://img.shields.io/badge/-Validaci%C3%B3n-be123c?style=flat" alt="Validación"></p>

---


## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Estructura%20y%20cabecera%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-2575fc?style=for-the-badge" alt="Estructura y cabecera" width="100%">

### Reglas generales y jerarquía

Estas reglas son obligatorias para todo documento `.md`, nuevo o existente. Al editar, conservar el contenido y el significado; si existe frontmatter YAML, mantenerlo al inicio y comenzar el contenido con el H1.

- **Jerarquía:** un único H1; H2 para secciones principales; H3 para subdivisiones; H4 solo cuando una H3 requiera más detalle. No usar H5 ni H6 ni saltar niveles.
- Los encabezados deben describir su contenido y no usarse como decoración.

### Cabecera, frase y separadores

- **Orden de cabecera:** H1, insignia de frase de objetivo, subtítulo centrado `Palabras clave`, diez insignias de palabras clave juntas en un grupo centrado, `---`, contenido del documento, `---`. No colocar otros elementos en la cabecera. Las palabras clave se extraen del contenido final del documento.
- **Frase de objetivo:** máximo 12 palabras, resume el propósito del documento y va entre comillas dobles con un espacio interior a cada lado. Usar `<p align="center"><img src="https://img.shields.io/badge/-%22%20Frase%20de%20objetivo.%20%22-color?style=for-the-badge" alt="&quot; Frase de objetivo. &quot;"></p>` con etiqueta vacía, `for-the-badge`, una tonalidad menos llamativa de la familia del H1 con contraste para texto blanco y sin `width="100%"`. Ejemplos: H1 `6a11cb` → frase `5b4b8a`; H1 `111827` → frase `334155`.
- **Separadores:** usar `---` entre la frase y el subtítulo, después de las palabras clave antes del primer H2 y entre cada par de H2 consecutivos, siempre rodeado de líneas en blanco. No usar separadores dentro de H3/H4, dentro de una misma sección ni consecutivos; los `---` del frontmatter YAML no son separadores.

### Plantilla mínima

Los colores y el relleno Braille se definen en **Banners y palabras clave**:

```markdown
# <img src="https://img.shields.io/badge/-Título-color?style=for-the-badge" alt="Título" width="100%">

<p align="center"><img src="https://img.shields.io/badge/-%22%20Frase%20de%20objetivo.%20%22-color?style=for-the-badge" alt="&quot; Frase de objetivo. &quot;"></p>

<p align="center"><strong>📒 Palabras clave</strong></p>

<p align="center"><img src="https://img.shields.io/badge/-Clave%201-color?style=flat" alt="Clave 1"> <img src="https://img.shields.io/badge/-Clave%202-color?style=flat" alt="Clave 2"> <img src="https://img.shields.io/badge/-Clave%203-color?style=flat" alt="Clave 3"> <img src="https://img.shields.io/badge/-Clave%204-color?style=flat" alt="Clave 4"> <img src="https://img.shields.io/badge/-Clave%205-color?style=flat" alt="Clave 5"> <img src="https://img.shields.io/badge/-Clave%206-color?style=flat" alt="Clave 6"> <img src="https://img.shields.io/badge/-Clave%207-color?style=flat" alt="Clave 7"> <img src="https://img.shields.io/badge/-Clave%208-color?style=flat" alt="Clave 8"> <img src="https://img.shields.io/badge/-Clave%209-color?style=flat" alt="Clave 9"> <img src="https://img.shields.io/badge/-Clave%2010-color?style=flat" alt="Clave 10"></p>

---

[contenido del documento]

---

## <img src="https://img.shields.io/badge/-Sección-color?style=for-the-badge" alt="Sección" width="100%">
```

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Banners%20y%20palabras%20clave%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-b45309?style=for-the-badge" alt="Banners y palabras clave" width="100%">

### Banners H1/H2

- **Sintaxis:** dentro del encabezado usar `<img src="https://img.shields.io/badge/-Texto-color?style=for-the-badge" alt="Texto" width="100%">`, con etiqueta vacía (`/badge/-Texto-color`), `width="100%"`, sin `height`, `alt` idéntico al título y sin emojis.
- **Altura y codificación:** rellenar el mensaje con espacios Braille en blanco (`U+2800`, codificados como `%E2%A0%80`) a ambos lados del título. Los H2 usan 24 repeticiones por lado; el H1 usa menos (12 como máximo u 8 en títulos largos) para que su altura sea claramente mayor que la de todos los H2. Codificar espacios (`%20`), comillas (`%22`), tildes (`á` → `%C3%A1`), eñes (`ñ` → `%C3%B1`) y demás caracteres especiales.
- **Color y logos:** usar colores variados con contraste suficiente para texto blanco; dos H2 consecutivos no repiten color. Añadir `logo` y `logoColor` solo si el icono es representativo y legible.

### Palabras clave

Tras el subtítulo centrado `Palabras clave` mostrar exactamente diez insignias juntas en un único grupo centrado.

- El grupo usa `<p align="center">` con diez `<img src="https://img.shields.io/badge/-Palabra-color?style=flat" alt="Palabra">` separados por un espacio, etiqueta vacía y estilo `flat`.
- Cada insignia contiene una palabra o expresión breve (idealmente de una a tres palabras) relevante para comprender el documento; el `alt` coincide con el término, la paleta es coherente y `logo`/`logoColor` es opcional.
- Agrupar las palabras clave por tema o afinidad. No usar decoración, repetición, metadatos sin valor de comprensión ni otras insignias en la cabecera o el cuerpo.

### HTML permitido

Solo se permite el `<img>` de banners H1/H2, el `<p align="center"><img ...></p>` de la frase, el `<p align="center"><strong>...</strong></p>` del subtítulo y el `<p align="center">...</p>` con las diez `<img>` de palabras clave. No usar estilos en línea ni otras etiquetas o atributos. Los banners y la insignia de frase no cuentan como las diez insignias de palabras clave.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Estilo%20y%20validaci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-4338ca?style=for-the-badge" alt="Estilo y validación" width="100%">

### Iconos

Los iconos son emojis Unicode permitidos solo como prefijo único en H3, en el subtítulo `Palabras clave` y al inicio de las alertas con icono descritas más abajo; no se usan en H1, H2, H4, listas, párrafos, tablas, citas normales, código ni resto del contenido.

- El subtítulo lleva un icono de cuaderno; en H3 son opcionales, máximo uno por encabezado.
- Deben ser semánticos, selectivos, coherentes con el mismo concepto en todo el documento y comprensibles sin el icono. Escribir el emoji directamente separado por un espacio; preferir emojis estándar y no usar imágenes.

### Formato y recursos visuales

- **Formato:** usar Markdown estándar: listas para pasos o elementos, tablas solo para información comparativa, enlaces con texto descriptivo y bloques de código con cercas y lenguaje cuando corresponda. En definiciones o aclaraciones, destacar en **negrita** las palabras o temas clave sin abusar del énfasis.
- **Consistencia:** organizar cada H2 alrededor de un tema identificable y subordinar H3/H4 a su encabezado; evitar secciones vacías, encabezados innecesarios o párrafos excesivamente largos. Mantener títulos breves y descriptivos, sin mayúsculas completas salvo que se requieran, una línea en blanco tras cada encabezado y una presentación uniforme sin decoración innecesaria.
- **Alertas con icono:** usar citas (`>`) con moderación y sin la sintaxis `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]` ni `[!WARNING]`; el tipo se indica con un icono al inicio: `> 📒 **Frase breve:** ...` para notas o aclaraciones, `> 💡 **Frase breve:** ...` para consejos o ideas, `> ❗ **Frase breve:** ...` para ideas clave o importantes y `> ⚠️ **Frase breve:** ...` para riesgos o advertencias. Incluir una frase breve en **negrita** al inicio cuando aporte claridad; no usar alertas como decoración ni repetir contenido.
- **Listas:** usar listas para pasos o elementos y listas de tareas (`- [ ]`) para pasos verificables.

### Validación

Antes de finalizar, comprobar que se cumplen todas las reglas anteriores, que los recursos visuales aportan claridad y que se conservó el significado original.
