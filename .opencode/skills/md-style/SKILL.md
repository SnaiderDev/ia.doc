---
name: md-style
description: Define el estilo de presentación de documentación en archivos Markdown.
---

# <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Est%C3%A1ndar%20de%20estilo%20Markdown%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-111827?style=for-the-badge" alt="Estándar de estilo Markdown" width="100%">

<p align="center"><strong>" Definir las reglas de estructura, presentación y validación Markdown. "</strong></p>

![Estándar: Markdown](https://img.shields.io/badge/est%C3%A1ndar-Markdown-000000?style=flat&logo=markdown&logoColor=white) ![Skill: styleMD](https://img.shields.io/badge/skill-styleMD-blue?style=flat) ![Aplicación: archivos .md](https://img.shields.io/badge/aplicaci%C3%B3n-archivos%20.md-6f42c1?style=flat)

![Validación: obligatoria](https://img.shields.io/badge/validaci%C3%B3n-obligatoria-brightgreen?style=flat) ![Iconos: solo en H3](https://img.shields.io/badge/iconos-solo%20en%20H3-2ea44f?style=flat) ![Insignias: Shields.io](https://img.shields.io/badge/insignias-Shields.io-2575fc?style=flat)

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Aplicaci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-6a11cb?style=for-the-badge" alt="Aplicación" width="100%">

Estas reglas son obligatorias para todos los documentos con extensión `.md`, independientemente de su propósito, extensión, contenido o contexto.

- Aplicar estas reglas en documentos nuevos y en modificaciones existentes.
- Mantener una presentación uniforme en todo el documento.
- Cuando se edite un documento existente, conservar su contenido y significado, modificando únicamente lo necesario para ajustarlo a estas reglas, salvo que se soliciten cambios adicionales.
- No introducir estructuras alternativas que contradigan este estándar.
- Cuando el archivo incluya frontmatter YAML, mantenerlo al inicio como metadatos; el contenido del documento comienza con el H1 después del frontmatter.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Jerarqu%C3%ADa%20de%20encabezados%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-2575fc?style=for-the-badge" alt="Jerarquía de encabezados" width="100%">

La organización de los títulos debe seguir estrictamente esta jerarquía:

- **H1 (`#`):** se utiliza una sola vez y corresponde al título principal del documento.
- **H2 (`##`):** se utiliza para todas las secciones principales.
- **H3 (`###`):** se utiliza para subdivisiones dentro de una sección H2.
- **H4 (`####`):** se utiliza únicamente cuando una subdivisión de H3 requiere mayor detalle.

No se deben utilizar niveles de encabezado fuera de esta jerarquía; en particular, no se permite el uso de H5 ni H6.

Reglas adicionales:

- Todo documento debe comenzar con un único H1, después del frontmatter YAML si existe.
- Los encabezados deben describir el contenido que introducen.
- El H1 y los encabezados H2 se presentan como banners de Shields.io, según la sección **Títulos con banner**.
- Solo los encabezados H3 pueden incluir un emoji opcional como prefijo del texto, según la sección **Iconos**; el texto debe seguir siendo comprensible sin el icono.
- No se deben saltar niveles jerárquicos: después de H1 debe aparecer H2 antes de cualquier H3, y después de H2 debe aparecer H3 antes de cualquier H4.
- No utilizar encabezados únicamente como elementos decorativos.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Cabecera%20del%20documento%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-0f766e?style=for-the-badge" alt="Cabecera del documento" width="100%">

Inmediatamente después del H1 debe incluirse una frase de objetivo en negrita, centrada y encerrada entre comillas dobles con un espacio interior a cada lado, ubicada en una línea independiente.

La frase de objetivo debe ser corta (máximo 12 palabras) y resumir el propósito del documento, no solo enumerar su contenido. Para centrarla y entrecomillarla, usar `<p align="center"><strong>" Frase de objetivo. "</strong></p>`.

El H1 se presenta como banner según la sección **Títulos con banner** y no lleva emoji; los iconos se reservan para los encabezados H3 según lo definido en la sección **Iconos**.

La estructura inicial debe ser siempre la siguiente:

```markdown
# <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80T%C3%ADtulo%20principal%20del%20documento%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-6a11cb?style=for-the-badge" alt="Título principal del documento" width="100%">

<p align="center"><strong>" Frase breve que resume el objetivo del documento. "</strong></p>

![Insignia 1](https://img.shields.io/badge/etiqueta-mensaje-color) ![Insignia 2](https://img.shields.io/badge/etiqueta-mensaje-color) ![Insignia 3](https://img.shields.io/badge/etiqueta-mensaje-color)

![Insignia 4](https://img.shields.io/badge/etiqueta-mensaje-color) ![Insignia 5](https://img.shields.io/badge/etiqueta-mensaje-color)

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Primera%20secci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-2575fc?style=for-the-badge" alt="Primera sección" width="100%">
```

Las líneas de insignias son opcionales. Si el documento no utiliza insignias, el separador se coloca inmediatamente después de la frase de objetivo.

No se deben colocar párrafos, listas, imágenes, tablas u otros elementos entre el H1 y la frase de objetivo. Entre la frase de objetivo y el primer separador solo se permiten las líneas opcionales de insignias.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80T%C3%ADtulos%20con%20banner%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-b45309?style=for-the-badge" alt="Títulos con banner" width="100%">

El H1 y todos los encabezados H2 se presentan como un banner de [Shields.io](https://shields.io/) que ocupa el ancho disponible, con el título centrado y un color propio.

- **Sintaxis:** el encabezado Markdown contiene una única imagen HTML. El badge usa una etiqueta vacía (`/badge/-Texto-color`) para centrar el texto y el estilo `for-the-badge`.
- **Ancho y alto:** incluir `width="100%"` y no especificar `height`, para ocupar todo el ancho disponible. Para reducir la altura del banner y mejorar su lectura, rellenar el mensaje del badge con espacios Braille en blanco (`U+2800`, codificados como `%E2%A0%80`) a ambos lados del título: los H2 usan 24 repeticiones por lado y el H1 usa menos relleno para mostrarse más grande que todos los H2 (12 repeticiones por lado como máximo, o 8 en títulos largos hasta que su altura supere claramente a la del H2 más alto).
- **Codificación:** codificar espacios, tildes, eñes, espacios Braille y otros caracteres especiales en la URL del badge; por ejemplo, `á` como `%C3%A1`, `ñ` como `%C3%B1`, el espacio como `%20` y el espacio Braille en blanco como `%E2%A0%80`.
- **Color:** usar colores variados; dos H2 consecutivos no deben repetir color y el H1 puede usar un color base oscuro. Elegir fondos con contraste suficiente para texto blanco; por ejemplo `6a11cb`, `2575fc`, `0f766e`, `b45309`, `be123c` o `4338ca`.
- **Texto y accesibilidad:** el texto alternativo (`alt`) debe coincidir exactamente con el título visible, sin emojis ni texto adicional, y el título debe entenderse sin la imagen.
- **Logos opcionales:** se puede añadir `logo` y `logoColor` al badge cuando exista un icono representativo y legible, con las mismas reglas de la sección **Insignias**.
- **HTML permitido:** este `<img>` dentro del encabezado y el `<p align="center"><strong>...</strong></p>` de la frase de objetivo son las únicas excepciones a la regla de evitar HTML; no añadir otras etiquetas de bloque, estilos en línea ni atributos distintos de los indicados.
- **Relación con las insignias:** los banners de título no cuentan como insignias informativas de la cabecera ni hacia su máximo de seis.
- **Emojis:** los títulos con banner no llevan emojis.

Ejemplo:

```markdown
# <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80T%C3%ADtulo%20principal%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-6a11cb?style=for-the-badge" alt="Título principal" width="100%">

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Primera%20secci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-2575fc?style=for-the-badge" alt="Primera sección" width="100%">

Contenido de la primera sección.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Segunda%20secci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-0f766e?style=for-the-badge" alt="Segunda sección" width="100%">

Contenido de la segunda sección.
```

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Insignias%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-be123c?style=for-the-badge" alt="Insignias" width="100%">

Las insignias son elementos gráficos opcionales que resumen metadatos del documento. Se construyen con [Shields.io](https://shields.io/) y la sintaxis de imagen de Markdown.

- **Ubicación:** se colocan en una o dos líneas inmediatamente después de la frase de objetivo y antes del primer separador `---`. Si se usan dos líneas, se separan con una línea en blanco y se agrupan por tema, con máximo tres insignias por línea. No se permiten insignias entre el H1 y la frase de objetivo ni dentro del cuerpo del documento.
- **Carácter informativo:** deben aportar información verificable sobre el documento, como el estándar, la skill, el ámbito, la versión, el estado, la licencia o la validación. No se utilizan como elementos decorativos ni repetitivos.
- **Sintaxis:** utilizar `![Texto alternativo](https://img.shields.io/badge/etiqueta-mensaje-color)`. No usar HTML para las insignias informativas; el único HTML permitido en el documento es el de los banners de título y la frase de objetivo centrada.
- **Texto alternativo:** debe ser descriptivo y estar en español; por ejemplo, `Estándar: Markdown`.
- **Estilo:** el estilo predeterminado recomendado para las insignias informativas es `flat`; los banners de título usan `for-the-badge` según la sección **Títulos con banner**. Dentro de cada tipo, mantener un estilo uniforme, una paleta coherente con buen contraste y añadir `logo` o `logoColor` solo cuando exista un icono representativo y legible. No mezclar estilos dentro de un mismo tipo.
- **Cantidad:** máximo seis insignias informativas por documento, en una o dos líneas; si son más de tres, distribuirlas en dos líneas de hasta tres insignias cada una.
- **Codificación:** codificar tildes, espacios y otros caracteres especiales en la URL; por ejemplo, `á` como `%C3%A1` y el espacio como `%20` o `_`. Los guiones literales dentro de etiquetas o mensajes se escriben como `--`.
- **Insignias dinámicas:** se permiten solo cuando existe una fuente de datos pública y estable; para documentos locales o skills se prefieren insignias estáticas.

Ejemplo:

```markdown
![Estándar: Markdown](https://img.shields.io/badge/est%C3%A1ndar-Markdown-000000?style=flat&logo=markdown&logoColor=white) ![Skill: styleMD](https://img.shields.io/badge/skill-styleMD-blue?style=flat) ![Aplicación: archivos .md](https://img.shields.io/badge/aplicaci%C3%B3n-archivos%20.md-6f42c1?style=flat)

![Validación: obligatoria](https://img.shields.io/badge/validaci%C3%B3n-obligatoria-brightgreen?style=flat) ![Iconos: solo en H3](https://img.shields.io/badge/iconos-solo%20en%20H3-2ea44f?style=flat) ![Insignias: Shields.io](https://img.shields.io/badge/insignias-Shields.io-2575fc?style=flat)
```

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Iconos%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-4338ca?style=for-the-badge" alt="Iconos" width="100%">

Los iconos son emojis Unicode opcionales que aportan un apoyo visual y semántico al contenido. Su uso es selectivo y excepcional: no sustituyen el texto ni los elementos estructurales del documento.

- **Ubicación:** se permiten únicamente como prefijo único al inicio del texto de un encabezado H3. No se usan en H1, H2, H4, listas, párrafos, tablas, citas ni bloques de código.
- **Carácter semántico:** deben guardar relación con el contenido de la subsección y aportar significado. No se utilizan como decoración, para repetir la misma idea ni para compensar títulos poco descriptivos.
- **Cantidad:** máximo un emoji por encabezado H3. No es obligatorio que todas las subsecciones lleven icono; debe reservarse para aquellas donde aporte valor real.
- **Sintaxis:** escribir el emoji directamente en el texto, separado por un espacio del contenido, por ejemplo `### 🧠 Subsección`. No usar imágenes ni HTML.
- **Compatibilidad:** preferir emojis estándar Unicode, simples y ampliamente soportados; evitar secuencias complejas y modificadores que puedan mostrarse de forma inconsistente.
- **Consistencia:** usar el mismo icono para el mismo concepto en todo el documento y no mezclar criterios entre secciones.

Ejemplo:

```markdown
## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Primera%20secci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-2575fc?style=for-the-badge" alt="Primera sección" width="100%">

### 🧠 Subsección

- Primera acción.
- Uso de herramientas.
```

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Separadores%20entre%20secciones%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-0e7490?style=for-the-badge" alt="Separadores entre secciones" width="100%">

El separador horizontal `---` debe utilizarse obligatoriamente para delimitar las secciones principales.

Su aplicación sigue estas reglas:

- Colocar un separador después de la cabecera del documento (frase de objetivo e insignias opcionales) y antes de la primera sección H2.
- Colocar un separador entre cada par de secciones principales H2 consecutivas.
- Rodear cada separador con una línea en blanco antes y después.
- No colocar separadores entre encabezados H3 o H4 y su contenido.
- No utilizar separadores para dividir párrafos, listas o elementos que pertenecen a una misma sección.
- No duplicar separadores consecutivos.
- No interpretar los delimitadores `---` del frontmatter YAML como separadores de secciones.

Ejemplo:

```markdown
# <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80T%C3%ADtulo%20del%20documento%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-111827?style=for-the-badge" alt="Título del documento" width="100%">

**Descripción breve del contenido.**

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Primera%20secci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-6a11cb?style=for-the-badge" alt="Primera sección" width="100%">

Contenido de la primera sección.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Segunda%20secci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-2575fc?style=for-the-badge" alt="Segunda sección" width="100%">

Contenido de la segunda sección.

### Subsección

Contenido de la subsección.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Tercera%20secci%C3%B3n%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-0f766e?style=for-the-badge" alt="Tercera sección" width="100%">

Contenido de la tercera sección.
```

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Organizaci%C3%B3n%20del%20contenido%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-15803d?style=for-the-badge" alt="Organización del contenido" width="100%">

El contenido debe distribuirse de forma lógica dentro de las secciones correspondientes.

- Cada sección H2 debe desarrollar un tema principal identificable.
- Las subsecciones H3 y H4 deben depender temáticamente de su encabezado superior.
- Evitar secciones sin contenido o encabezados innecesarios.
- No agrupar temas independientes dentro de una misma sección cuando requieran apartados separados.
- Utilizar párrafos para desarrollar explicaciones y listas cuando sea necesario presentar elementos diferenciados.
- Evitar párrafos excesivamente extensos o fragmentados sin justificación.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Formato%20de%20elementos%20Markdown%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-7c3aed?style=for-the-badge" alt="Formato de elementos Markdown" width="100%">

Se debe utilizar la sintaxis Markdown estándar para los elementos de presentación.

| Elemento | Sintaxis | Uso recomendado |
| --- | --- | --- |
| Negrita | `**texto**` | Destacar conceptos, términos o información relevante. |
| Cursiva | `*texto*` | Aplicar énfasis contextual o presentar términos y expresiones. |
| Código en línea | `` `código` `` | Identificar comandos, rutas, variables, funciones y elementos técnicos. |
| Bloque de código | Cercas de tres comillas invertidas con lenguaje opcional | Presentar fragmentos de código, configuraciones y ejemplos técnicos. |
| Lista ordenada | `1.`, `2.`, `3.` | Presentar procedimientos, secuencias o pasos. |
| Lista desordenada | `-`, `*` o `+` | Presentar conjuntos de elementos sin orden específico. |
| Tabla | Filas y columnas con encabezado | Organizar información comparativa o estructurada cuando facilite su comprensión. |
| Enlace | `[texto descriptivo](https://ejemplo.com)` | Referenciar recursos con direcciones válidas y descriptivas. |
| Emoji / icono | `😀` | Prefijo opcional exclusivo de encabezados H3, según la sección **Iconos**. |
| Banner de título | `<img src="https://img.shields.io/badge/-Texto-color?style=for-the-badge" alt="Texto" width="100%">` | Presentar H1 y H2 a ancho completo y altura reducida, según la sección **Títulos con banner**. |

El formato debe facilitar la lectura y no utilizarse de manera excesiva o decorativa.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Consistencia%20visual%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-c2410c?style=for-the-badge" alt="Consistencia visual" width="100%">

Todos los documentos deben mantener los mismos criterios de presentación.

- Utilizar títulos breves y descriptivos.
- Mantener una jerarquía de encabezados coherente.
- Evitar encabezados escritos completamente en mayúsculas, salvo que el contexto lo requiera expresamente.
- Utilizar emojis solo como prefijos opcionales de encabezados H3, según la sección **Iconos**; nunca en H1, H2, H4, listas, párrafos, tablas, citas ni código.
- Priorizar los banners de Shields.io en H1 y H2, y las insignias informativas de la cabecera, como recursos visuales principales frente a los iconos.
- Evitar elementos HTML cuando exista una alternativa Markdown equivalente, salvo el `<img>` con `width="100%"` de los banners de título y el `<p align="center"><strong>...</strong></p>` de la frase de objetivo.
- Mantener una separación visual clara entre encabezados y contenido.
- Dejar una línea en blanco entre cada encabezado y el contenido que lo sigue.
- No introducir elementos decorativos que dificulten la lectura.
- Reservar las insignias informativas para la cabecera del documento y limitarlas a información útil, según lo definido en la sección **Insignias**.

---

## <img src="https://img.shields.io/badge/-%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80Validaci%C3%B3n%20obligatoria%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80%E2%A0%80-1d4ed8?style=for-the-badge" alt="Validación obligatoria" width="100%">

Antes de finalizar la creación o modificación de cualquier archivo Markdown, verificar los siguientes requisitos:

- [ ] Existe exactamente un encabezado H1.
- [ ] El documento comienza con el H1 después del frontmatter YAML, si existe.
- [ ] El H1 y todos los H2 se presentan como banners de Shields.io con el título centrado, `width="100%"`, `alt` igual al título y sin emojis.
- [ ] Los banners usan `style=for-the-badge`, colores variados y legibles, y dos H2 consecutivos no repiten color.
- [ ] Los banners rellenan el mensaje con espacios Braille en blanco (`%E2%A0%80`) a ambos lados del título para reducir su altura al escalarse a ancho completo.
- [ ] El banner del H1 es visualmente más grande y alto que todos los banners H2, porque usa menos relleno Braille que ellos.
- [ ] El único HTML del documento se limita al `<img>` de los banners de título dentro de H1 y H2 y al `<p align="center"><strong>...</strong></p>` de la frase de objetivo; no se usan otras etiquetas ni atributos.
- [ ] La frase de objetivo en negrita, breve (máximo 12 palabras), centrada en el propósito del documento, encerrada entre comillas dobles con un espacio interior a cada lado y alineada al centro mediante `<p align="center"><strong>" ... "</strong></p>` aparece inmediatamente después del H1.
- [ ] La frase de objetivo ocupa una línea independiente.
- [ ] Existe una línea en blanco entre el H1 y la frase de objetivo.
- [ ] Las insignias informativas, si existen, están en una o dos líneas después de la frase de objetivo y antes del primer separador, agrupadas por tema, con texto alternativo descriptivo, máximo tres por línea y seis en total.
- [ ] Existe un separador `---` entre la cabecera y la primera sección H2.
- [ ] Todas las secciones principales utilizan encabezados H2 con banner.
- [ ] Las subsecciones respetan la jerarquía H3 y H4.
- [ ] Existe un separador `---` entre cada dos secciones principales consecutivas.
- [ ] Cada separador `---` está rodeado por líneas en blanco.
- [ ] No existen separadores innecesarios dentro de las subsecciones.
- [ ] Los bloques de código utilizan cercas válidas e indican el lenguaje cuando corresponda.
- [ ] Los iconos, si existen, aparecen solo como prefijo único de encabezados H3, separados del texto por un espacio, y no se usan en H1, H2, H4, listas, párrafos, tablas, citas ni código.
- [ ] Los iconos son semánticos, selectivos, coherentes y no sustituyen texto ni estructura.
- [ ] Los elementos Markdown mantienen una presentación consistente.
- [ ] No se ha alterado el significado del contenido original durante una modificación de formato.

**Cumplimiento:** un documento Markdown solo se considera finalizado cuando cumple todas las reglas aplicables de esta skill. La validación debe realizarse antes de entregar el archivo.
