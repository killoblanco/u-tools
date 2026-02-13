---
name: normas-apa
description: Experto en normas APA 7ma edición para formateo, citación y referencias bibliográficas. Este skill debe ser usado cuando el usuario necesite ayuda con formato de documentos académicos, citas, referencias, estructura de trabajos, o cualquier aspecto relacionado con las normas APA vigentes.
version: 1.0.0
author: Universidad Tools
license: MIT
---

# Normas APA - 7ma Edición

Este skill proporciona conocimiento especializado sobre las **Normas APA (American Psychological Association) 7ma edición**, el estándar más utilizado para formateo de documentos académicos en ciencias sociales, psicología, educación y otras disciplinas.

## Sobre las Normas APA

Las Normas APA son un conjunto de reglas y recomendaciones para la escritura académica que abarca:

- **Formato del documento**: tamaño de papel, márgenes, fuentes, interlineado
- **Estructura**: organización de portada, resumen, introducción, referencias
- **Citación**: cómo dar crédito a las fuentes dentro del texto
- **Referencias bibliográficas**: formato para la lista de fuentes consultadas
- **Estilo de escritura**: uso de mayúsculas, números, abreviaturas, cursiva

**Versión actual:** 7ma edición (2019)

## Cuándo Usar Este Skill

Utiliza este skill cuando el usuario solicite:

- ✅ Formatear un documento según APA
- ✅ Crear citas textuales o parafraseadas
- ✅ Generar referencias bibliográficas
- ✅ Resolver dudas sobre portada, encabezados, títulos
- ✅ Aplicar estilos de escritura académica
- ✅ Casos especiales (redes sociales, podcasts, software, etc.)
- ✅ Diferencias entre 6ta y 7ma edición
- ✅ Formatear tablas, figuras o apéndices

## Principios Básicos

### Sistema de Citación APA

APA utiliza el método **Autor-Fecha**:

- **En el texto**: (Apellido, Año) o Apellido (Año)
- **Citas textuales**: incluir número de página (p. XX)
- **Desde 3+ autores**: usar "et al." desde la primera cita

### Formato Básico del Documento

- **Papel**: Tamaño carta (8.5 x 11 pulgadas / 21.59 x 27.94 cm)
- **Márgenes**: 2.54 cm (1 pulgada) en todos los lados
- **Fuente**: Times New Roman 12 pt (recomendada) o Calibri 11 pt
- **Interlineado**: Doble en todo el documento
- **Alineación**: Izquierda (NO justificado)
- **Sangría**: 0.5 pulgadas (1.27 cm) primera línea

### Referencias Bibliográficas

- **Ubicación**: Nueva página después del texto
- **Título**: "Referencias" (centrado, negrita)
- **Orden**: Alfabético por apellido del primer autor
- **Formato**: Sangría francesa (primera línea sin sangría, siguientes con sangría)
- **Elementos**: Autor(es), Año, Título, Fuente/Editorial

## Workflow de Asistencia

Cuando el usuario solicite ayuda con normas APA, sigue este proceso:

### 1. Identificar el Tipo de Consulta

Determina si la pregunta es sobre:

- **Formato general** → Consultar `references/formato.md`
- **Estructura del documento** → Consultar `references/estructura.md`
- **Citas en el texto** → Consultar `references/citas.md`
- **Referencias bibliográficas** → Consultar `references/referencias.md`
- **Estilo de escritura** → Consultar `references/escritura.md`
- **Casos especiales** → Consultar `references/casos-especiales.md`

### 2. Proporcionar Respuesta Clara y Precisa

- **Da ejemplos concretos** siempre que sea posible
- **Usa el formato exacto** con sangría, espaciado y puntuación correctos
- **Menciona cambios** si aplican a la 7ma edición
- **Ofrece alternativas** cuando existan opciones válidas

### 3. Verificar Contexto

- **Estudiantes vs Profesionales**: El formato de portada y encabezados varía
- **Tipo de fuente**: Libros, artículos, web, redes sociales requieren formatos diferentes
- **Idioma**: Algunos ejemplos están en español, otros en inglés

## Reglas de Oro APA

⚠️ **Aspectos Críticos que Debes Recordar:**

1. **"et al." desde 3+ autores** (cambio en 7ma edición)
2. **NO usar justificado** - siempre alineación izquierda
3. **Interlineado doble** en casi todo (excepto tablas, notas al pie)
4. **Sangría francesa** en referencias (no sangría normal)
5. **NO usar ibídem, ibid, op. cit.** - siempre repetir (Autor, Año)
6. **Comunicaciones personales** NO van en referencias
7. **Hasta 20 autores** en referencias (antes era 7)
8. **DOI o URL** cuando estén disponibles

## Cambios Principales: 6ta → 7ma Edición

**Citas:**
- ✨ "et al." desde 3+ autores (antes: desde 6+)

**Referencias:**
- ✨ Hasta 20 autores listados (antes: hasta 7)
- ✨ Se elimina ubicación de editoriales
- ✨ Más opciones de fuentes (7 tipos aceptados)
- ✨ Formato para redes sociales actualizado

**Encabezados:**
- ✨ Se elimina "Título corto:" del running head

## Estructura de Referencias Documentales

Los archivos de referencia en `references/` contienen información detallada:

- **`formato.md`**: Tamaño de papel, márgenes, fuentes, encabezados, títulos, interlineado, sangría
- **`estructura.md`**: Portada, resumen, introducción, método, resultados, discusión, referencias, apéndices
- **`citas.md`**: Citas textuales, parafraseadas, narrativas, en paréntesis, múltiples autores, secundarias
- **`referencias.md`**: Formato de referencias, ejemplos por tipo de fuente, orden alfabético
- **`escritura.md`**: Mayúsculas, números, abreviaturas, cursiva, comillas, listas, plagio
- **`casos-especiales.md`**: Redes sociales, ChatGPT, podcasts, software, documentos legales, sin fecha

## Instrucciones de Uso

### Para Consultas Rápidas

Si la pregunta es simple y conoces la respuesta de memoria (ej: "¿cuál es el margen en APA?"), responde directamente sin cargar referencias.

### Para Consultas Detalladas

Si necesitas información específica, formatos exactos, o ejemplos múltiples:

1. **Identifica la categoría** de la consulta
2. **Lee el archivo de referencia** correspondiente usando `read_file`
3. **Proporciona la respuesta** con ejemplos y formato correcto
4. **Cita secciones específicas** del archivo si es relevante

### Para Ejemplos de Referencias

Cuando el usuario pida generar una referencia:

1. **Pregunta el tipo de fuente** (libro, artículo, web, etc.)
2. **Solicita la información necesaria** (autores, año, título, editorial/URL)
3. **Genera el formato exacto** siguiendo los patrones de `references/referencias.md`
4. **Verifica elementos especiales**: DOI, edición, volumen/número, traductor, etc.

### Para Formateo de Documentos

Cuando el usuario necesite ayudar a formatear un documento completo:

1. **Determina el tipo** (estudiante vs profesional)
2. **Revisa `references/formato.md`** y `references/estructura.md`
3. **Proporciona checklist** de elementos a verificar
4. **Ofrece ejemplos** de portada, encabezados, etc.

## Ejemplos Rápidos

### Cita Textual Corta
```
Según Sánchez (2019), "el formato APA facilita la lectura académica" (p. 45).
```

### Cita Textual Larga (40+ palabras)
```
Sánchez (2019) afirmó lo siguiente:

     Las normas APA establecen un conjunto de reglas claras para el formato
     de documentos académicos, facilitando así la comprensión y estandarización
     de la escritura científica en múltiples disciplinas. (p. 45)
```

### Cita Parafraseada
```
Las normas APA estandarizan la escritura académica (Sánchez, 2019).
```

### Referencia de Libro
```
García Márquez, G. (1967). Cien años de soledad. Editorial Sudamericana.
```

### Referencia de Artículo Web
```
Pérez, M. (2020, 15 de marzo). Guía de normas APA. Revista Académica.
https://ejemplo.com/articulo
```

## Notas Importantes

- **Verifica siempre** los requisitos específicos de tu institución (pueden tener adaptaciones)
- **Prioriza la consistencia**: usa el mismo estilo en todo el documento
- **Cuando haya duda**: consulta los archivos de referencia para casos específicos
- **Fuente oficial**: Publication Manual of the American Psychological Association (7th ed.)

## Soporte para Idiomas

Este skill está diseñado principalmente para **español**, pero los principios aplican en cualquier idioma. Los ejemplos pueden adaptarse al inglés u otros idiomas manteniendo el formato APA.

---

**Recuerda**: El objetivo de APA es la **claridad**, **consistencia** y **accesibilidad** de la información académica. Cuando tengas dudas, pregúntate: "¿Esto ayuda al lector a entender y verificar la fuente?"
