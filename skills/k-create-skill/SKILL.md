---
name: k-create-skill
description: Crea o actualiza skills OpenCode breves para este proyecto. Usar al definir instrucciones reutilizables para `back`, `front`, `deploy` o compartidas.
---

# Crear skills

- Crea skills para instrucciones reutilizables y específicas del proyecto, no para conocimiento general ni tareas puntuales.
- Toda skill debe empezar con el frontmatter YAML de OpenCode: `name` obligatorio e igual al nombre de su carpeta, y `description` obligatoria. La descripción debe decir qué cubre y cuándo cargarla. No añadas un campo `mode` a las skills.
- Después del frontmatter, usa un título (`# ...`) y el cuerpo en Markdown con las instrucciones reutilizables.
- Determina a qué proyecto pertenece el skill. Para `back`, `front` o `deploy`, guárdalo en `<proyecto>/.opencode/skills/k-<nombre>/SKILL.md`.
- Usa `daw1-project/.opencode/skills/k-<nombre>/SKILL.md` solo si el skill es compartido por los proyectos o el usuario pide explícitamente que sea compartido.
- Si no está claro el proyecto propietario ni el alcance compartido, pregunta antes de crearlo.
- Mantén cada skill centrada en una responsabilidad coherente. Si abarca capas, flujos o tareas que se usan y mantienen de forma independiente, sepárala en skills pequeñas y específicas; no dividas reglas que siempre deban aplicarse juntas.
- Mantén el contenido breve y accionable; evita duplicar instrucciones existentes. Enlaza o referencia otras skills cuando haga falta combinar responsabilidades, en vez de copiar su contenido.
- Revisa el proyecto antes de escribir y no modifiques archivos ajenos al encargo.
- Antes de terminar, comprueba que el frontmatter YAML, el nombre, la descripción, la ruta y el alcance de cada skill son coherentes.
