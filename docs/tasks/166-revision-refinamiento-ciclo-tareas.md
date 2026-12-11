# Revisión y refinamiento del conjunto ciclo-tareas

## Estado

[ ] Pendiente

## Tipo

mantenimiento

## Objetivo

Revisar el conjunto `ciclo-tareas` como dominio —fronteras, lenguaje ubicuo, invariantes— y refinar el contenido de sus piezas donde flojee: claridad de las instrucciones, coherencia interna, casos límite cubiertos y formato vigente. La épica 007 garantizó la corrección de frontera; esta tarea eleva la calidad del contenido que la frontera contiene.

## Dependencias

- docs/tasks/157-gestores-inline-conjuntos.md — Integración inline de gestores: debe estar fusionada

## Entrada

- Las piezas del conjunto en `packages/ciclo-tareas/skills/` —ejecutar-tareas, planear-tarea, recopilar-contexto, evaluar-conectividad, planear-implementacion, desarrollar-tarea, ejecutar-implementacion, cerrar-conjunto y revisar-implementacion— y su manifiesto.
- El documento del dominio 007 (`docs/domains/007-coleccion-por-conjuntos.md`) con la división declarada y las degradaciones vigentes.
- La rúbrica de `revisar-arquitectura` como guía de la evaluación, aplicada al conjunto como dominio —no al código—.
- Las lecciones del proyecto sobre contratos de skills, redacción y formatos (`docs/lessons/`).

## Resultado esperado

- El informe de la revisión arquitectónica del conjunto, persistido en el directorio de revisiones de arquitectura de la convención.
- Las piezas del conjunto refinadas donde el informe y la revisión de contenido lo justifiquen, con las copias instaladas refrescadas y commiteadas según la regla de `AGENTS.md`.

## Criterios de calidad

- El informe evalúa el conjunto con veredicto por criterio, evidencia y confianza, y sus hallazgos derivados quedan resueltos o registrados.
- Las instrucciones de cada pieza son claras y coherentes: sin contradicciones internas, sin pasos ambiguos, con sus casos límite declarados.
- El formato vigente se respeta: frontmatter del estándar, cuerpo bajo 500 líneas con material detallado en `references/`, plantillas en `assets/`.
- Ninguna adaptación rompe la frontera: las dependencias declaradas siguen cubriendo las necesidades obligatorias y las degradaciones documentadas se conservan.
- Las copias instaladas quedan en sincronía con la fuente al terminar.

## Procedimiento sugerido

1. Evaluar el conjunto como dominio con la rúbrica de `revisar-arquitectura` adaptada a piezas: lenguaje ubicuo compartido, frontera respecto a sus dependencias, invariantes defendidos, acoplamiento entre sus piezas.
2. Persistir el informe en el directorio de revisiones de arquitectura y presentar el resumen al usuario.
3. Revisar el contenido de cada pieza: claridad de instrucciones, coherencia interna, casos límite, formato —con las lecciones de contratos de skills como checklist—.
4. Refinar lo que flojee en la fuente —`packages/ciclo-tareas/`—, reinstalar y commitear las copias refrescadas.
5. Si el refinamiento revela necesidades de frontera no cubiertas, resolverlas como la 156: dependencia declarada o degradación documentada.

## Notas

- El sumidero del grafo: sus sensores de cierre invocan piezas de casi toda la colección. El refinamiento se ejecuta con las propias piezas refinadas —los cambios aplican a la sesión siguiente, no retroactivamente—.

## Revisión

- Subagente: [fecha] — [Aprueba | Solicita cambios]
- Usuario (ejecución): [fecha] — [Aprueba | Solicita cambios]
- Usuario (cierre): [fecha] — [Aprueba | Solicita cambios]
