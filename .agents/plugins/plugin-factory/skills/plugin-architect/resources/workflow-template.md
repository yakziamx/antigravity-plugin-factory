---
name: nombre-del-workflow
description: Usar este workflow al [describir disparador o tarea específica], o al escribir /[comando].
metadata:
  version: "1.0.0"
  category: automatización
---

# Workflow: [Nombre del Workflow] (`/[slash-command]`)

## 🎯 Propósito
Explicación clara de la tarea o automatización multi-paso que ejecuta este flujo.

## ⚡ Estándar de Ejecución Directa
- **Agente Principal**: Este flujo se ejecuta directamente por el Agente Principal en el chat para lograr máxima velocidad, fluidez, menor consumo de tokens y visibilidad transparente de confirmaciones y permisos.
- **Notificación de Subagentes Ocultos/Secundarios**: Si este workflow requiere subagentes de fondo para tareas pesadas o aisladas, notificará previamente al usuario en el chat: *"Nota: Se ejecutarán subagentes de fondo para procesamiento aislado. El control interactivo y la aprobación permanecen en este chat principal."*

## 📋 Pasos del Flujo
1. **Fase 1 - Análisis y Estructuración Directa**: Procesar la solicitud del usuario utilizando las habilidades y reglas del plugin.
2. **Fase 2 - Presentación del Artefacto Plan**: Generar el Artefacto Plan de Implementación (`implementation_plan.md` con `user_facing: true` y `request_feedback: true`), incluyendo la definición didáctica de componentes y solicitando autorización explícita al usuario.
3. **Fase 3 - Escritura Directa**: Aplicar los cambios en disco tras recibir la aprobación del usuario.
