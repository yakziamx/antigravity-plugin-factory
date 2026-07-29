# Antigravity 2.0 - Plugin Factory

> **Motor Autónomo y Fábrica de Plugins Modulares para Google Antigravity 2.0**  
> Creado y Diseñado por **Jonathan Mendoza (Yakzia)** ([github.com/yakziamx](https://github.com/yakziamx))

---

## 🚀 ¿Qué es Google Antigravity 2.0?

[Google Antigravity 2.0](https://antigravity.google) es la plataforma de desarrollo agéntico de última generación creada por el equipo de Google DeepMind. Diseñada para llevar la colaboración con Inteligencia Artificial al siguiente nivel, permite orquestar agentes capaces de razonar, planificar, ejecutar tareas, automatizar flujos y construir soluciones de extremo a extremo.

---

## 💡 ¿Por qué es importante este proyecto?

Para aprovechar al máximo el poder de Antigravity 2.0, la plataforma permite extender sus capacidades a través de **Plugins Modulares** (reglas de conducta, habilidades bajo demanda, comandos de acceso rápido, conectores de herramientas y automatizaciones).

Sin embargo, estructurar un plugin profesional manualmente requiere lidiar con una curva técnica repetitiva:
- Configuración de archivos de manifiesto y esquemas complejos.
- Redacción de código y reglas en formatos específicos.
- Creación manual de accesos rápidos (*Slash Commands*) en el sistema.
- Gestión de rutas de archivos para evitar que los plugins fallen al cambiar de equipo o sistema operativo.
- Optimización de texto para evitar costos innecesarios de procesamiento.

---

## 🌟 ¿Por qué me sirve `Antigravity 2.0 - Plugin Factory`?

**`antigravity-plugin-factory`** convierte tu entorno en una **fábrica inteligente de plugins**. No necesitas ser un programador experto ni escribir código complejo: solo le pides en español lo que necesitas y el motor construye todo el plugin por ti.

1. **Creación en Lenguaje Natural**: Describes tu idea como si hablaras con un asistente y la fábrica crea la estructura completa.
2. **Optimización Automática**: Audita y refactoriza tus plugins para reducir el consumo de recursos y corregir la ortografía.
3. **Desinstalación Limpia**: Elimina lo que ya no uses sin dejar archivos basura.
4. **Explicaciones Claras**: Te muestra un plan interactivo paso a paso antes de crear cualquier archivo.
5. **Funciona en Cualquier Equipo**: Es 100% compatible con Windows, macOS y Linux.

---

## 💡 Ejemplos Prácticos (Para todo tipo de usuario)

No necesitas conocimientos técnicos para crear tu propio plugin. Aquí tienes ejemplos reales de lo que cualquier persona puede construir simplemente escribiendo una instrucción en el chat:

### 📚 1. Estudiantes y Profesores (Asistente de Estudio y Clases)
> `/plugin-factory-create-plugin Crear un plugin para estructurar guías de estudio paso a paso, resumir apuntes en mapas conceptuales y generar cuestionarios de autoevaluación para mis exámenes.`

### 🏠 2. Hogar y Organización Personal (Planificador de Vida)
> `/plugin-factory-create-plugin Crear un plugin para organizar menús semanales de comida, generar la lista de compras del supermercado agrupada por pasillos y sugerir recetas con lo que tengo en la heladera.`

### 💼 3. Emprendedores, Profesionistas y Empleados (Asistente de Negocios)
> `/plugin-factory-create-plugin Crear un plugin que redacte respuestas profesionales a clientes por correo, elabore propuestas de ventas persuasivas y diseñe plantillas de cotizaciones rápidas.`

### 🎨 4. Creadores de Contenido y Diseñadores (Asistente Creativo)
> `/plugin-factory-create-plugin Crear un plugin que me ayude a generar ideas para videos de YouTube, cree guiones detallados y redacte copys atractivos para publicaciones en Instagram y LinkedIn.`

### 💻 5. Desarrolladores e Ingenieros (Asistente de Código)
> `/plugin-factory-create-plugin Crear un plugin que revise la seguridad y calidad de mi código en Python, genere documentación técnica automatizada y prepare archivos de configuración Docker.`

---

## 🏗️ Filosofía y Arquitectura del Ecosistema

### 1. Estructura Modular de Plugins (`.agents/plugins/`)
Cada plugin en Antigravity 2.0 se empaqueta como una cápsula autónoma e independiente:

```txt
.agents/plugins/<plugin-name>/
├── plugin.json                 # Manifiesto obligatorio
├── mcp_config.json             # Servidores MCP vinculados (opcional)
├── hooks.json                  # Eventos del ciclo de vida (opcional)
├── sidecars.json               # Procesos en segundo plano (opcional)
├── workflows/*.md              # Flujos automatizados (opcional)
├── subagents/*.json            # Subagentes especializados (opcional)
├── skills/*/SKILL.md           # Habilidades bajo demanda (opcional)
└── rules/*.md                  # Reglas de código con globs (opcional)
```

### 2. Sistema de Puentes UI (*Slash Commands*)
Antigravity 2.0 indexa los comandos Slash desde la raíz del sistema de archivos. Para mantener la modularidad sin sacrificar el autocompletado en el chat:
- El plugin guarda su flujo real dentro de `.agents/plugins/<plugin-name>/workflows/<nombre>.md`.
- Se registra un **Puente UI** ligero en `.agents/workflows/<plugin-name>-<nombre>.md` utilizando **rutas relativas al workspace** (`.agents/plugins/...`), garantizando portabilidad absoluta en Windows, macOS y Linux.

### 3. Estándar de Ejecución Directa (*Zero Subprocess Overhead*)
Los flujos son ejecutados directamente por el **Agente Principal (Modelo Pro)** en la ventana del chat principal. Esto elimina la latencia de instanciar subprocesos en cadena, logrando:
- 🚀 **Máxima velocidad y fluidez**.
- 💡 **Consumo mínimo de tokens**.
- 🛡️ **Interactividad transparente**: Las solicitudes de confirmación y diálogos de permisos del sistema de archivos se muestran directamente en pantalla.

### 4. Artefacto Único Didáctico (`implementation_plan.md`)
Toda operación genera un único Artefacto Plan de Implementación interactivo. Antes de listar los archivos de cada componente, incluye una breve definición educativa de qué es ese componente en Antigravity 2.0, seguida de lo que construirá.

---

## ⚡ Slash Commands Disponibles

El proyecto incluye por defecto el plugin **`plugin-factory`** listo para usarse desde el autocompletado del chat:

| Comando Slash | Descripción / Función |
| :--- | :--- |
| **`/plugin-factory-create-plugin <idea>`** | Diseña y construye un nuevo plugin modular completo de nivel profesional desde cero. |
| **`/plugin-factory-update-plugin <nombre-plugin>`** | Actualiza un plugin existente, audita sus archivos para ahorro de tokens y corrige ortografía. |
| **`/plugin-factory-delete-plugin <nombre-plugin>`** | Desinstala limpiamente un plugin y elimina sus puentes UI registrados. |

---

## 🚀 Guía de Instalación y Uso

### 1. Clonar el Repositorio
```bash
git clone https://github.com/yakziamx/antigravity-plugin-factory.git
cd antigravity-plugin-factory
```

### 2. Abrir en Antigravity 2.0 o Antigravity IDE
Abre el directorio raíz en tu aplicación **Antigravity 2.0** o **Antigravity IDE**. El motor detectará automáticamente los puentes en `.agents/workflows/` y habilitará los comandos Slash en el menú `/`.

### 3. Crear tu Primer Plugin
Escribe en el chat:
```text
/plugin-factory-create-plugin Crear un plugin para organizarme la semana y mis hábitos
```
El Agente Principal consultará la documentación oficial, generará el Artefacto Plan de Implementación didáctico en tu pantalla y esperará tu aprobación antes de escribir en disco.

---

## ⚙️ Configuración Opcional de Reglas Personales

Este repositorio es 100% universal e independiente por defecto. Si deseas configurar tu propia identidad, tono preferido del agente o especificaciones de tus dispositivos:

1. Ve a la carpeta `.agents/rules/`.
2. Copia o renombra el archivo de plantilla [.agents/rules/core.md.template](file:///d:/GitHub/yakziamx/antigravity-plugin-factory/.agents/rules/core.md.template) a `.agents/rules/core.md`.
3. Personaliza tu nombre, rol y preferencias. Antigravity 2.0 cargará automáticamente tu regla núcleo.

---

## 🌐 Mapa de Documentación Oficial de Antigravity 2.0

Plugin Factory prioriza la consulta en vivo de la documentación oficial de Google Antigravity:

- **Plugins**: `https://antigravity.google/docs/plugins`
- **Modelos (Models)**: `https://antigravity.google/docs/models`
- **Model Context Protocol (MCP)**: `https://antigravity.google/docs/mcp`
- **Skills (Habilidades)**: `https://antigravity.google/docs/skills`
- **Rules & Workflows**: `https://antigravity.google/docs/rules-workflows`
- **Hooks de Ciclo de Vida**: `https://antigravity.google/docs/hooks`
- **Sidecars (Segundo Plano)**: `https://antigravity.google/docs/sidecars`
- **Subagentes y Orquestación**: `https://antigravity.google/docs/subagents`
- **Permisos y Seguridad**: `https://antigravity.google/docs/permissions`

---

## 👤 Autor

Diseñado y creado por **Jonathan Mendoza (Yakzia)**:
- **GitHub**: [github.com/yakziamx](https://github.com/yakziamx)
- **Repositorio Oficial**: [github.com/yakziamx/antigravity-plugin-factory](https://github.com/yakziamx/antigravity-plugin-factory)

---

## 📄 Licencia

Este proyecto es código abierto distribuido bajo la [Licencia MIT](LICENSE). Puedes usarlo, modificarlo, compartirlo y comercializarlo libremente, con la condición de mantener el aviso de derechos de autor y reconocimiento a **Jonathan Mendoza (Yakzia)** ([github.com/yakziamx](https://github.com/yakziamx)) como autor original.

---

*Proyecto de código abierto desarrollado para la plataforma agéntica Google Antigravity 2.0.*
