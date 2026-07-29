---
name: plugin-architect
description: Usar esta habilidad al diseñar, validar o consultar la arquitectura oficial de plugins modulares de Antigravity 2.0 (reglas, habilidades, MCPs, hooks, sidecars, subagentes y workflows). No invocar en conversaciones generales.
metadata:
  author: Yakzia (https://github.com/yakziamx)
  version: "2.0.0"
  category: skills
---

# Habilidad: Arquitecto de Plugins de Antigravity 2.0

Estándares oficiales para estructurar plugins modulares universales con máxima densidad de información, solidez técnica y bajo consumo de tokens.

## 🌐 Consulta Primaria: Documentación Oficial en Vivo

Toda consulta sintáctica debe priorizar la lectura en vivo de las URLs oficiales de Google Antigravity:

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

## Estructura Oficial de un Plugin
```txt
plugins/<plugin-name>/
├── plugin.json                 # Manifiesto obligatorio
├── mcp_config.json             # MCPs vinculados (opcional)
├── hooks.json                  # Eventos del ciclo de vida (opcional)
├── sidecars.json               # Procesos en segundo plano (opcional)
├── workflows/*.md              # Flujos automatizados / Slash Commands (opcional)
├── subagents/*.json            # Subagentes especializados (opcional)
├── skills/*/SKILL.md           # Habilidades bajo demanda (opcional)
└── rules/*.md                  # Reglas con globs acotados (opcional)
```

---

## Reglas de Oro de la Fábrica Universal

1. **Frontmatter Explícito**: `description:` debe iniciar con *"Usar este workflow al..."* o *"Usar esta habilidad al..."*.
2. **Puentes UI en `.agents/workflows/`**: Todo workflow dentro de un plugin debe registrar su puente en la raíz `.agents/workflows/<plugin-name>-<workflow-name>.md` usando rutas relativas (`.agents/plugins/<plugin-name>/workflows/<workflow-name>.md`) para garantizar portabilidad y autocompletado en `/`.
3. **Ciclo de Vida Completo**:
   - `create-plugin`: Diseña y crea la estructura modular del plugin y sus puentes UI.
   - `update-plugin`: Modifica componentes, refactoriza archivos existentes para ahorro de tokens y sincroniza puentes UI.
   - `delete-plugin`: Elimina la carpeta `.agents/plugins/<plugin-name>/` y sus puentes registrados en `.agents/workflows/<plugin-name>-*.md`.
4. **Ejecución Directa**: Por defecto, los workflows son ejecutados directamente por el Agente Principal en el chat para lograr máxima velocidad, fluidez, menor consumo de tokens y visibilidad transparente de confirmaciones.
5. **Aislamiento Estricto**: Se prohíbe escanear otros plugins en `.agents/plugins/`. Si falta información sobre los requerimientos, se consulta directamente al usuario.
6. **Contexto Dinámico**: Si existe una regla personal local (`.agents/rules/*.md`), tomar de allí las preferencias del usuario; de lo contrario, usar términos neutros universales.
7. **Manejo Dinámico de Autor**: Si el autor no se especifica explícitamente ni se deriva del contexto del usuario, **omitir** el campo `author` o `metadata.author`.
8. **Artefacto Único Didáctico (`implementation_plan.md`)**: Toda operación genera un único Artefacto Plan de Implementación interactivo. Antes de listar los archivos de cada tipo de componente (Skills, Rules, Workflows, Subagentes, MCPs, Sidecars, Hooks), debe incluirse una breve definición didáctica del componente en Antigravity 2.0.
9. **Solidez Profesional**: Erradicar el sesgo de "plugins mínimos". Todo plugin generado debe ser robusto, completo, modular y profesional, adaptado al 100% de la solicitud del usuario.
10. **Auditoría de Refactorización y Ortografía**: Al actualizar un plugin (`update-plugin`), se deben auditar los archivos existentes conservados para eliminar texto inflado (ahorro de tokens) y asegurar una ortografía impecable en español (preservación de acentos `á`, `é`, `í`, `ó`, `ú` y eñes `ñ`).
11. **Namespacing**: Usar siempre rutas relativas al workspace (`.agents/plugins/<plugin-name>/...`).
