---
name: delete-plugin
description: Usar este workflow al solicitar la eliminación completa de un plugin existente y sus puentes de comandos Slash asociados en Antigravity 2.0, o al escribir /delete-plugin.
metadata:
  author: Yakzia (https://github.com/yakziamx)
  version: "2.0.0"
  category: workflows
---

# Workflow: Eliminar Plugin (`/delete-plugin`)

Este flujo se ejecuta **directamente por el Agente Principal (Modelo Pro)** en el chat para lograr máxima velocidad, fluidez, menor consumo de tokens y visibilidad transparente de permisos.

## 📋 Pasos del Flujo

1. **Fase 1 - Inspección y Localización**:
   - Ubica la carpeta del plugin objetivo `.agents/plugins/<plugin-name>/` y sus puentes UI asociados en `.agents/workflows/<plugin-name>-*.md`.

2. **Fase 2 - Artefacto Plan de Eliminación**:
   - Presenta un ÚNICO artefacto interactivo de desinstalación: **Artefacto Plan de Eliminación** (`implementation_plan.md` con `user_facing: true` y `request_feedback: true`), detallando la justificación y lista explícita de archivos a remover.
   - **PAUSA OBLIGATORIA**: Solicita autorización explícita al usuario en el chat.

3. **Fase 3 - Eliminación Directa en Disco**:
   - Tras recibir aprobación explícita en el chat, elimina físicamente la carpeta del plugin y sus puentes en `.agents/workflows/`.
   - Confirma la eliminación limpia con un resumen sintético de 1 línea.
