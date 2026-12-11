# Revisión y refinamiento de los conjuntos

## Estado

[x] Planificada | [ ] Completada

## Objetivo

Cada conjunto de la colección revisado como dominio —fronteras, lenguaje ubicuo, invariantes— y refinado en el contenido de sus piezas, de modo que la calidad de las instrucciones esté a la altura de la corrección estructural que la épica 007 garantizó.

## Alcance

- **Dentro:** la fusión de las piezas de artefactos en `references/` de sus consumidores, que la tarea 157 ejecuta; la evaluación arquitectónica de cada conjunto con su informe persistido; el refinamiento de claridad, coherencia interna, casos límite y formato de las piezas; la resolución de las necesidades de frontera que el refinamiento revele, por la vía de la 156.
- **Fuera:** rediseño de piezas más allá del refinamiento; piezas nuevas; cambios de la división en conjuntos distintos de la fusión de las piezas de artefactos; el conjunto `completo`, que no tiene piezas propias; la liberación de la versión 0.8.0.

## Piezas

- [ ] docs/tasks/157-gestores-inline-conjuntos.md — Fusión de las piezas de artefactos en `references/` de sus consumidores
- [ ] docs/tasks/158-revision-refinamiento-commit.md — Revisión y refinamiento del conjunto commit
- [ ] docs/tasks/159-revision-refinamiento-evidencia.md — Revisión y refinamiento del conjunto evidencia
- [ ] docs/tasks/160-revision-refinamiento-redaccion.md — Revisión y refinamiento del conjunto redaccion
- [ ] docs/tasks/161-revision-refinamiento-direccion.md — Revisión y refinamiento del conjunto direccion
- [ ] docs/tasks/162-revision-refinamiento-documentacion.md — Revisión y refinamiento del conjunto documentacion
- [ ] docs/tasks/163-revision-refinamiento-versionado.md — Revisión y refinamiento del conjunto versionado
- [ ] docs/tasks/164-revision-refinamiento-flujo-ideas.md — Revisión y refinamiento del conjunto flujo-ideas
- [ ] docs/tasks/165-revision-refinamiento-ciclo-revision.md — Revisión y refinamiento del conjunto ciclo-revision
- [ ] docs/tasks/166-revision-refinamiento-ciclo-tareas.md — Revisión y refinamiento del conjunto ciclo-tareas

## Plan técnico

La tarea 157 fusiona las piezas de artefactos en `references/` de sus consumidores (D041). Las tareas 158–166 recorren los nueve conjuntos de piezas restantes con el mismo procedimiento: evaluación arquitectónica del conjunto como dominio —con la rúbrica de `revisar-arquitectura` adaptada a piezas—, informe persistido, revisión de contenido pieza a pieza contra las lecciones de contratos de skills y refinamiento en la fuente con las copias refrescadas.

- **Orden:** la 157 primero —disuelve gestores fusionando sus piezas de artefactos en `references/` de los consumidores y cambia la frontera que las demás tareas evalúan—; después commit, evidencia y redaccion —los conjuntos pequeños, que calibran el procedimiento—; y al final los grandes. El orden es orientativo: las revisiones son independientes y paralelizables entre sí una vez cerrada la 157.
- **Dependencias:** las tareas 158–166 necesitan la 157 fusionada, porque las reglas fusionadas en cada consumidor son la base de su revisión. Entre ellas no hay dependencias: cada conjunto se revisa en su propia frontera.
- **Decisiones transversales:** las reglas fusionadas son propiedad de cada pieza consumidora: puede adaptarlo, y un refinamiento de esas reglas no se propaga solo, sino que se aplica en cada consumidor que lo necesite. El refinamiento respeta la frontera —ninguna adaptación rompe las dependencias declaradas ni las degradaciones documentadas—; las copias instaladas se refrescan y commitean en cada tarea según la regla de `AGENTS.md`; los informes de arquitectura se persisten en el directorio de la convención y sus hallazgos no resueltos se derivan como tareas.

## Criterio de cierre

Las piezas de artefactos están fusionadas en `references/` de sus consumidores y cada conjunto de piezas tiene su informe de revisión arquitectónica persistido y sus piezas refinadas —instrucciones claras y coherentes, casos límite declarados, formato vigente—, con las copias instaladas en sincronía y la frontera intacta.

## Revisión

- Usuario: 2026-11-28 — Aprueba
- Usuario: 2026-12-09 — Solicita incluir la integración inline de gestores en el alcance
