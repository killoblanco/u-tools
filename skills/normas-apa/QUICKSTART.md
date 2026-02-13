# 🚀 Guía de Inicio Rápido - Normas APA Skill

## Instalación para GitHub Copilot

### Opción 1: Copiar a directorio de skills

```bash
# Copiar el skill a tu carpeta de Copilot
mkdir -p ~/.copilot/skills
cp -r normas-apa ~/.copilot/skills/
```

### Opción 2: Symlink (recomendado para desarrollo)

```bash
# Crear enlace simbólico (permite ediciones en lugar original)
mkdir -p ~/.copilot/skills
ln -s $(pwd)/normas-apa ~/.copilot/skills/normas-apa
```

### Opción 3: Usar directamente en el workspace

Si estás trabajando en el proyecto u-tools, el skill ya está disponible en:

```
/Users/killoblanco/Documents/Universidad/u-tools/skills/normas-apa/
```

## Verificar Instalación

1. Abre VS Code con GitHub Copilot
2. Abre un archivo de texto o markdown
3. Escribe un prompt como: "¿Cómo cito un libro con 3 autores en APA?"
4. Copilot debería usar el skill automáticamente

## Primeros Pasos

### Preguntas de Ejemplo

Prueba estos prompts para asegurarte de que el skill funciona:

```
1. "¿Cuál es el formato de portada para estudiantes en APA?"
2. "Genera una referencia APA para un artículo web"
3. "¿Cómo se cita una fuente con 3 autores?"
4. "¿Cuál es el tamaño de margen en APA?"
5. "¿Cómo cito ChatGPT en APA?"
```

### Consultar Documentación Específica

Si necesitas información detallada de un tema:

**Formato del documento:**
```
Lee el archivo references/formato.md
```

**Citas en el texto:**
```
Lee el archivo references/citas.md
```

**Referencias bibliográficas:**
```
Lee el archivo references/referencias.md
```

**Estructura del documento:**
```
Lee el archivo references/estructura.md
```

**Estilo de escritura:**
```
Lee el archivo references/escritura.md
```

**Casos especiales:**
```
Lee el archivo references/casos-especiales.md
```

## Casos de Uso Comunes

### 1. Formatear un Documento

**Prompt:**
```
"Necesito formatear un trabajo de estudiante según normas APA. 
Dame los pasos de configuración en Word."
```

### 2. Generar Referencias

**Prompt:**
```
"Genera una referencia APA para:
- Título: Psicología del Aprendizaje
- Autor: María García López
- Año: 2020
- Editorial: Pearson
```

### 3. Citas Textuales

**Prompt:**
```
"Formatea esta cita textual en APA:
Texto: 'El aprendizaje es un proceso continuo'
Autor: García
Año: 2020
Página: 45"
```

### 4. Casos Especiales

**Prompt:**
```
"¿Cómo cito un podcast en APA?"
"¿Cómo cito un tweet?"
"¿Cómo cito una aplicación móvil?"
```

## Estructura de Archivos

```
normas-apa/
├── SKILL.md                 # ⭐ Archivo principal del skill
├── README.md                # 📖 Documentación completa
├── LICENSE.txt              # ⚖️  Licencia MIT
├── package.json             # 📦 Metadatos del paquete
├── CHANGELOG.md             # 📝 Historial de versiones
├── .gitignore              # 🚫 Archivos ignorados por git
└── references/              # 📚 Documentación de referencia
    ├── formato.md           # Formato del documento
    ├── estructura.md        # Estructura y secciones
    ├── citas.md            # Citas en el texto
    ├── referencias.md       # Referencias bibliográficas
    ├── escritura.md        # Estilo y escritura
    └── casos-especiales.md  # Casos especiales y FAQ
```

## Actualizar el Skill

Si hay actualizaciones del skill:

```bash
cd /path/to/normas-apa
git pull  # Si está en git
```

O simplemente reemplaza los archivos con la nueva versión.

## Publicar el Skill

### En npm (opcional)

```bash
# Desde el directorio del skill
npm publish --access public
```

### En GitHub

```bash
# Inicializar repositorio
git init
git add .
git commit -m "Initial commit: Normas APA Skill v1.0.0"

# Crear repositorio en GitHub y conectar
git remote add origin https://github.com/tu-usuario/normas-apa-skill.git
git branch -M main
git push -u origin main

# Crear release
git tag -a v1.0.0 -m "Version 1.0.0"
git push origin v1.0.0
```

## Troubleshooting

### El skill no se activa

1. Verifica que el archivo SKILL.md existe
2. Confirma que está en el directorio correcto (~/.copilot/skills/)
3. Reinicia VS Code
4. Verifica que Copilot está habilitado

### Las referencias no cargan

1. Verifica que la carpeta references/ existe
2. Confirma que los archivos .md están presentes
3. Intenta leer archivos específicos manualmente

### Copilot no reconoce el skill

1. Verifica el formato YAML del frontmatter en SKILL.md
2. Asegúrate de que name y description estén presentes
3. Revisa que no haya errores de sintaxis en SKILL.md

## Soporte

- **Issues**: [GitHub Issues](https://github.com/universidad-tools/normas-apa-skill/issues)
- **Documentación**: Ver README.md completo
- **APA Oficial**: https://apastyle.apa.org/

---

**¡Listo para usar! 🎉**

Si tienes dudas, abre un issue o consulta el README.md completo.
