# Normas APA Skill - 7ma Edición

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/usuario/normas-apa-skill)

> Skill especializado en Normas APA 7ma edición para GitHub Copilot y agentes de IA

## 📋 Descripción

**Normas APA Skill** es un paquete de conocimiento especializado que proporciona asistencia experta en el formato y estilo de la **American Psychological Association (APA) 7ma edición**. Diseñado para funcionar con GitHub Copilot y otros agentes de IA, este skill permite obtener ayuda precisa sobre:

- ✅ Formato de documentos académicos
- ✅ Citación en el texto (Autor-Fecha)
- ✅ Referencias bibliográficas
- ✅ Estructura de trabajos académicos
- ✅ Estilo de escritura académica
- ✅ Casos especiales (redes sociales, IA, podcasts, etc.)

## 🎯 Características

- **Completo**: Cubre todos los aspectos de las normas APA 7ma edición
- **Organizado**: Contenido estructurado en archivos temáticos de referencia
- **Actualizado**: Incluye cambios de la 7ma edición (2019)
- **Práctico**: Ejemplos concretos y checklist de verificación
- **Bilingüe**: Ejemplos en español e inglés
- **Casos especiales**: ChatGPT, redes sociales, podcasts, software, y más

## 📦 Instalación

### Para uso en GitHub Copilot

1. Clonar o descargar este repositorio
2. Copiar la carpeta `normas-apa` a tu directorio de skills:
   ```bash
   cp -r normas-apa ~/.copilot/skills/
   ```

### Para uso con agentes personalizados

1. Integrar el archivo `SKILL.md` en tu sistema de prompts
2. Referencias en `references/` disponibles para carga dinámica

## 🗂️ Estructura del Paquete

```
normas-apa/
├── SKILL.md                    # Archivo principal del skill
├── README.md                   # Esta documentación
├── LICENSE.txt                 # Licencia MIT
├── package.json                # Metadatos del paquete
└── references/                 # Documentación de referencia detallada
    ├── formato.md              # Formato del documento
    ├── estructura.md           # Estructura y secciones
    ├── citas.md                # Citas en el texto
    ├── referencias.md          # Referencias bibliográficas
    ├── escritura.md            # Estilo y escritura
    └── casos-especiales.md     # Casos especiales y FAQ
```

## 🚀 Uso

### Con GitHub Copilot

El skill se activa automáticamente cuando:

- Trabajas en documentos académicos
- Preguntas sobre formato APA
- Necesitas generar citas o referencias
- Solicitas ayuda con estructura de documentos

**Ejemplos de prompts:**

```
"Cómo cito un libro con 3 autores en APA?"
"Genera una referencia APA para un artículo web"
"¿Cuál es el formato de portada para estudiantes?"
"¿Cómo cito ChatGPT en APA?"
"Formatea esta cita textual de 50 palabras en APA"
```

### Consulta Directa

Puedes consultar directamente los archivos de referencia:

- **`formato.md`**: Tamaño papel, márgenes, fuentes, títulos
- **`estructura.md`**: Portada, resumen, secciones del documento
- **`citas.md`**: Tipos de citas, formatos, ejemplos
- **`referencias.md`**: Generar referencias por tipo de fuente
- **`escritura.md`**: Mayúsculas, números, cursiva, listas
- **`casos-especiales.md`**: IA, redes sociales, podcasts, etc.

## 📚 Contenido Incluido

### Formato del Documento

- Tamaño de papel y márgenes
- Fuentes aceptadas (7 opciones)
- Encabezados (estudiantes vs profesionales)
- 5 niveles de títulos y subtítulos
- Interlineado y espaciado
- Sangría (primera línea y francesa)

### Citas en el Texto

- Citas textuales cortas y largas
- Citas parafraseadas
- Narrativas vs en paréntesis
- 1, 2, 3+ autores (actualizado para 7ma ed.)
- Citas de organizaciones
- Citas secundarias
- Comunicaciones personales

### Referencias Bibliográficas

- Libros y capítulos
- Artículos de revista
- Páginas web
- Tesis y disertaciones
- Informes gubernamentales
- Conferencias
- Redes sociales
- Multimedia (podcasts, videos, etc.)
- Software y aplicaciones

### Casos Especiales

- ✨ **ChatGPT y otros modelos de IA**
- ✨ **Redes sociales** (Twitter, Instagram, TikTok, etc.)
- ✨ **Podcasts y webinars**
- ✨ **Software y videojuegos**
- ✨ **Documentos legales**
- ✨ **Wikipedia**
- ✨ **Material sin fecha, autor o página**

## 🆕 Cambios Principales en 7ma Edición

El skill está actualizado con todos los cambios de la 7ma edición:

1. ✅ **"et al." desde 3+ autores** (antes: desde 6+)
2. ✅ **Hasta 20 autores en referencias** (antes: hasta 7)
3. ✅ **Más opciones de fuentes** (7 tipos aceptados)
4. ✅ **Sin ubicación de editoriales** (eliminado ciudad/estado)
5. ✅ **Sin "Recuperado de"** antes de URLs
6. ✅ **Formato actualizado para redes sociales**
7. ✅ **Encabezado simplificado** (sin "Título corto:")

## 💡 Ejemplos Rápidos

### Cita Textual

```
Según García (2020), "el formato APA facilita la lectura académica" (p. 45).
```

### Referencia de Libro

```
García Márquez, G. (1967). Cien años de soledad. Editorial Sudamericana.
```

### Referencia de Artículo Web

```
Pérez, M. (2021, 15 de marzo). Guía de normas APA. Revista Académica.
https://ejemplo.com/articulo
```

### Citar ChatGPT

```
OpenAI. (2024). ChatGPT (versión del 12 de febrero) [Modelo de lenguaje grande].
https://chat.openai.com/chat
```

## 🛠️ Desarrollo

### Contribuir

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### Reportar Issues

Si encuentras errores o tienes sugerencias:

1. Revisa si ya existe un issue similar
2. Crea un nuevo issue con descripción detallada
3. Incluye ejemplos si es posible

## 📖 Recursos Adicionales

### Fuentes Oficiales

- **Manual Oficial**: Publication Manual of the American Psychological Association (7th ed.)
- **Sitio Web APA**: https://apastyle.apa.org/
- **Blog APA Style**: https://apastyle.apa.org/blog

### Fuente de Datos

Este skill está basado en el contenido completo de:

- **Normas APA (español)**: https://normas-apa.org
- Extracción completa: 52 páginas
- Última actualización: Febrero 2026

## 📄 Licencia

Este proyecto está licenciado bajo la Licencia MIT - ver el archivo [LICENSE.txt](LICENSE.txt) para detalles.

## 👥 Autor

**Universidad Tools**

- Diseñado para estudiantes, investigadores y académicos
- Compatible con GitHub Copilot y agentes de IA

## 🙏 Agradecimientos

- American Psychological Association por las normas APA
- Sitio normas-apa.org por la documentación en español
- Comunidad académica por feedback y sugerencias

## 📞 Soporte

Para preguntas o soporte:

- Abrir un issue en el repositorio
- Consultar documentación oficial de APA
- Verificar con tu institución requisitos específicos

---

**Nota**: Este skill es una herramienta de asistencia. Siempre verifica los requisitos específicos de tu institución, ya que algunas universidades usan "Normas APA adaptadas" con variaciones locales.

---

**⭐ Si este skill te resultó útil, considera dar una estrella al repositorio!**
