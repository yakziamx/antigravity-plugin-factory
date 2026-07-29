---
name: update-plugin
description: Usar este workflow al solicitar la actualización o modificación de un plugin existente, o al escribir /update-plugin.
metadata:
  author: Yakzia (https://github.com/yakziamx)
  version: "2.0.0"
  category: workflows
---

# Workflow: Actualizar Plugin (`/update-plugin`)

Este flujo se ejecuta **directamente por el Agente Principal (Modelo Pro)** en el chat para lograr máxima velocidad, fluidez, menor consumo de tokens y visibilidad transparente de confirmaciones.

---

## 🌐 Consulta Primaria de Documentación Oficial

Toda modificación debe priorizar la lectura en vivo de las URLs oficiales de Antigravity 2.0:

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

---

## 📋 Pasos del Flujo

1. **Fase 1 - Análisis de Modificaciones y Auditoría de Refactorización**:
   - Evalúa la estructura del plugin objetivo en `.agents/plugins/<plugin-name>/`.
   - **Auditoría de Archivos Existentes**: Revisa los archivos conservados (`plugin.json`, rules, skills, workflows) para identificar oportunidades de **refactorización y ahorro extremo de tokens** (eliminar rodeos y texto inflado).
   - **Garantía Ortográfica en Español**: Asegura la revisión impecable de acentos (`á`, `é`, `í`, `ó`, `ú`), eñes (`ñ`) y puntuación normativa en español en todo el contenido procesado.
   - Sincroniza los puentes UI en `.agents/workflows/<plugin-name>-<nombre>.md` con rutas relativas al workspace (`.agents/plugins/<plugin-name>/workflows/<nombre>.md`).

2. **Fase 2 - Artefacto Plan de Implementación Didáctico y Refactorización**:
   - Genera un ÚNICO artefacto interactivo: **Artefacto Plan de Implementación** (`implementation_plan.md` con `user_facing: true` y `request_feedback: true`).
   - **Contenido del Plan**:
     - Explicación didáctica de cada componente modificado/agregado.
     - Detalle de refactorizaciones aplicadas a archivos existentes para eficiencia de tokens y precisión ortográfica.
     - Lista de archivos a modificar, crear o eliminar.
   - **PAUSA OBLIGATORIA**: Solicita aprobación o retroalimentación explícita al usuario en el chat.

3. **Fase 3 - Escritura y Refactorización Directa en Disco**:
   - Tras recibir aprobación explícita en el chat, actualiza físicamente los archivos del plugin (refactorizando texto redundante y corrigiendo ortografía), remueve los archivos obsoletos y actualiza sus puentes UI en disco.
   - Confirma la actualización con un resumen sintético de 1 línea.
