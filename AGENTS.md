# Guía del proyecto

## Objetivo

Este proyecto prepara documentación sobre temas y herramientas de inteligencia artificial.

## Alcance

- El contenido se redacta en documentos Markdown (`.md`), en UTF-8.
- Se permiten fragmentos ilustrativos dentro de los documentos, como ejemplos de código o de configuración.
- Quedan fuera de alcance las aplicaciones, los scripts, las demos y los prototipos ejecutables.

## Flujo obligatorio

Toda solicitud que modifique archivos se inicia en modo plan, sin excepciones. Esto incluye cambios triviales como corregir un error tipográfico, ajustar el formato o renombrar un archivo.

1. El `coordinator` recibe la solicitud y convoca al `planner`.
2. El `planner` elabora la especificación.
3. El `coordinator` presenta la especificación al usuario y pide aprobación explícita.
4. Solo tras la aprobación explícita, el `coordinator` delega en el `coder`.
5. El `coder` implementa únicamente lo aprobado.

La aprobación explícita es una respuesta afirmativa del usuario a la especificación presentada. El silencio, la cancelación o el rechazo no la constituyen: en esos casos no se modifica ningún archivo.

Las consultas de solo lectura no requieren especificación ni aprobación, y no modifican archivos.

Los pasos operativos y los permisos de `coordinator`, `planner` y `coder` se definen en `.opencode/agents/coordinator.md`, `.opencode/agents/planner.md` y `.opencode/agents/coder.md`. Este documento no los repite ni los reemplaza.

## Convenciones

- Redacción en español.
- Formato Markdown válido en UTF-8.

## Límites

- No implementar cambios sin aprobación explícita del usuario.
- No ampliar el alcance por iniciativa propia.
- No modificar archivos fuera de lo aprobado.
