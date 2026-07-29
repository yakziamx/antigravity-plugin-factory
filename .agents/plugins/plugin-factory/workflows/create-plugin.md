---
name: create-plugin
description: Usar este workflow al solicitar la creación de un nuevo plugin para Antigravity 2.0, o al escribir /create-plugin.
metadata:
  author: Yakzia (https://github.com/yakziamx)
  version: "2.0.0"
  category: workflows
---

# Workflow: Crear Nuevo Plugin (`/create-plugin`)

Este flujo se ejecuta **directamente por el Agente Principal (Modelo Pro)** en el chat para lograr máxima velocidad, fluidez, menor consumo de tokens y visibilidad transparente de confirmaciones.

## 🌐 Consulta Primaria de Documentación Oficial

Toda especificación debe priorizar la lectura en vivo de las URLs oficiales de Antigravity 2.0:

| Componente / Tema | URL Oficial de Antigravity 2.0 |
| :--- | :--- |
| **Plugins** | `https://antigravity.google/docs/plugins` |
| **Modelos (Models)** | `https://antigravity.google/docs/models` |
| **MCP** | `https://antigravity.google/docs/mcp` |
| **Skills (Habilidades)** | `https://antigravity.google/docs/skills` |
| **Rules & Workflows** | `https://antigravity.google/docs/rules-workflows` |
| **Hooks** | `https://antigravity.google/docs/hooks` |
| **Sidecars** | `https://antigravity.google/docs/sidecars` |
| **Subagentes** | `https://antigravity.google/docs/subagents` |
| **Permisos & Seguridad** | `https://antigravity.google/docs/permissions` |

*Nota: La carpeta `.agents/plugins/plugin-factory/skills/plugin-architect/resources/` se usa exclusivamente como respaldo (fallback).*

---

## 🛡️ Principios de Aislamiento y Excelencia

1. **Aislamiento Estricto**: Se prohíbe escanear otros plugins en `.agents/plugins/`. Si falta información, se consulta directamente al usuario.
2. **Contexto Dinámico**: Si existe una regla personal local (`.agents/rules/*.md`), tomar de allí las preferencias; de lo contrario, usar términos neutros universales.
3. **Manejo Dinámico de Autor**: Si el autor no fue proporcionado ni se deriva del contexto local, **omitir** el campo `author` o `metadata.author`.
4. **Solidez Profesional**: Erradicar el sesgo de "plugins mínimos". Todo plugin debe ser robusto, completo y profesional, adaptado al 100% de la solicitud del usuario.

---

## 📋 Pasos del Flujo

1. **Fase 1 - Análisis y Estructuración Directa**:
   - El Agente Principal analiza la solicitud consultando la documentación oficial arriba listada.
   - Proyecta los componentes requeridos y sus puentes UI en `.agents/workflows/<plugin-name>-<nombre>.md` con rutas relativas al workspace.

2. **Fase 2 - Artefacto Plan de Implementación Didáctico**:
   - Genera un ÚNICO artefacto interactivo: **Artefacto Plan de Implementación** (`implementation_plan.md` con `user_facing: true` y `request_feedback: true`).
   - **Estructura Didáctica**: Antes de listar los archivos de cada tipo de componente (Skills, Rules, Workflows, Subagentes, MCPs, Sidecars, Hooks), debe incluirse una breve definición didáctica del componente en Antigravity 2.0.
   - **PAUSA OBLIGATORIA**: El Agente Principal se detiene en el chat y solicita autorización o retroalimentación explícita al usuario.

3. **Fase 3 - Escritura Directa en Disco**:
   - Tras recibir aprobación explícita en el chat, crea físicamente la carpeta `.agents/plugins/<plugin-name>/` y sus puentes UI en `.agents/workflows/`.
   - Confirma la creación con un resumen sintético de 1 línea.
