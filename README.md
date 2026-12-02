# OpenCode para DAW1

Este repositorio contiene la configuración de OpenCode compartida por `back`, `front` y `deploy`. Clónalo como `daw1-project/.opencode`.

## Skills y agentes

- `k-*` son skills: instrucciones reutilizables que se cargan en el contexto del agente actual, por ejemplo `@k-create-skill`.
- `do-*` son agentes nativos de OpenCode: se delegan como subagentes y trabajan en un contexto separado. Pueden usar skills.

Los skills van en `skills/k-<nombre>/SKILL.md`; los agentes, en `agents/do-<nombre>.md`.

## Incluidos

- `k-create-skill`: convenciones para crear skills del proyecto.
- `do-create-skill`: agente que crea o actualiza skills siguiendo esas convenciones.
