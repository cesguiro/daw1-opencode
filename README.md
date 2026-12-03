# OpenCode para DAW1

Este repositorio contiene la configuración de OpenCode compartida por `back`, `front` y `deploy`. Clónalo como `daw1-project/.opencode`. Los skills específicos de un proyecto deben vivir en la raíz de ese proyecto, no aquí.

## Skills y agentes

- `k-*` son skills: instrucciones reutilizables que se cargan en el contexto del agente actual, por ejemplo `@k-create-skill`.
- `do-*` son agentes nativos de OpenCode: se delegan como subagentes y trabajan en un contexto separado. Pueden usar skills.

Los agentes y skills comunes van aquí: `agents/do-<nombre>.md` y `skills/k-<nombre>/SKILL.md`. Los skills específicos van en `<proyecto>/.opencode/skills/k-<nombre>/SKILL.md`, por ejemplo `back/.opencode/skills/k-presentation/SKILL.md`.

Cada skill debe empezar con frontmatter YAML que incluya `name` (igual al nombre de su carpeta) y `description` (qué cubre y cuándo usarla), seguido de su cuerpo Markdown. Cada agente debe tener frontmatter YAML con `description` (qué hace y cuándo delegarlo) y `mode: subagent`; añade `permission` cuando sea necesario restringir herramientas. Los agentes deben estructurar el cuerpo con `## Entradas`, `## Proceso` y `## Salida`, ya que trabajan en un contexto separado. Mantén cada skill centrada en una responsabilidad coherente.

## Incluidos

- `k-create-skill`: convenciones para crear skills del proyecto.
- `do-create-skill`: agente que crea o actualiza skills siguiendo esas convenciones.
- `back/.opencode/agents/do-code`: agente para cambios de backend, guiados por pruebas y por skills específicas de capa.
