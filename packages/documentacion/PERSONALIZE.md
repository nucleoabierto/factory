# Personalización del paquete documentacion

Documentación instala en `.agents/skills/` las piezas de la documentación viva —dominios, producto, guía de estilo, decisiones y lecciones—. Este archivo describe dónde vive cada literal personalizable cuando el proyecto destino usa convenciones distintas de las del paquete.

## Dónde vive cada literal personalizable

Las piezas de artefactos (`consultar-artefactos`, `actualizar-artefactos`, `consultar-lecciones`, `consultar-decisiones`, `priorizar-lineas`, `operar-changelog` y `operar-experiencias`) no son piezas independientes: su documentación vive en `references/` de cada pieza que las usa, y el instalador edita el literal en todas esas copias.

Cuando el proyecto destino usa una convención distinta del valor por defecto, el instalador edita el literal en cada archivo que lo contiene. Los literales ajenos a un artefacto viven embebidos en el `SKILL.md` —o `references/`— de cada pieza que los usa; los literales de un artefacto viven en su documento de reglas, que viaja dentro de la pieza gestora que lo opera —este conjunto transporta las piezas gestoras que sus piezas consumen—. Los literales de este conjunto:

- `dir_dominios` (`docs/domains`): `documentar-dominio`.
- `dir_docs_producto` (`product-docs`): `documentar-producto`.
- `archivo_design` (`DESIGN.md`): `documentar-guia-estilo` y `aplicar-guia-estilo`.
- `dir_decisiones` (`docs/decisions`): `decisiones-diseno`; el prefijo `D` de su serie vive en `decisiones-diseno`; el índice por disparadores lo opera `consultar-artefactos` desde `references/indice-disparadores.md`.
- `dir_lecciones` (`docs/lessons`): `consultar-lecciones` y `destilar-lecciones`; el índice por disparadores lo opera `consultar-artefactos` desde `references/indice-disparadores.md`.
- `dir_priorizaciones` (`docs/priorizaciones`): la mención operativa en `consultar-artefactos`.

## Artefactos que operan las piezas gestoras de este conjunto

Las piezas no llevan consigo los artefactos de estado: los crean y los mantienen en el repositorio destino. La estructura mínima que asumen, para que el agente instalador la prepare o verifique:

- `TODO.md` — índice de tareas del proyecto. Una línea por tarea con el formato `- [estado] docs/tasks/NNN-slug.md — título breve`, donde el estado es `[ ]` pendiente, `[~]` en progreso, `[r]` en revisión, `[x]` completada o `[!]` bloqueada. Las tareas sueltas viven bajo la sección `## General`; los conjuntos planificados, bajo encabezados `## Hito N: título`; al final, la sección `## Propuestas en revisión` lista las propuestas del flujo de idea a tarea con el marcador `[p]`. Lo operan `actualizar-artefactos` y `consultar-artefactos`, piezas de este conjunto.
- `EXPERIENCIAS.md` — registro append-only de las correcciones que el usuario hace al agente; lo opera `operar-experiencias`, integrada en las piezas que la usan, y las piezas propias consolidan las entradas en lecciones.
- `docs/lessons/` — notas de lecciones aprendidas con un `README.md` como índice por disparadores; las opera `consultar-lecciones`, integrada en las piezas que la usan.

## Los documentos de reglas de los artefactos

Cada tipo de artefacto tiene un único documento de reglas que declara su ubicación y todos sus literales —formato, marcas, etiquetas, secciones y operaciones—. Está en la pieza gestora dueña de la escritura canónica, que este conjunto transporta, y lo referencian las demás piezas que lo operan:

- El índice de tareas —`TODO.md`, las marcas `[ ] [~] [r] [x] [!] [p]`, las secciones `General`, `Hito N:` y `Propuestas en revisión`, los formatos de línea y de bloqueantes, el comentario `<!-- épica: -->`—: `references/actualizar-artefactos/indice-tareas.md`.
- El archivo de tarea, compartido por tareas, propuestas y épicas —`docs/tasks`, los estados y sus etiquetas, `## Estado` de línea única, `## Revisión` con su formato de veredicto y sus actores, las secciones del sub-flujo de desarrollo—: `references/actualizar-artefactos/tarea.md`.
- La propuesta —`docs/proposals`, `propuesta.md`, el ciclo de borradores `MM`, la sección `Borradores`, la promoción—: `references/actualizar-artefactos/propuesta.md`.
- La épica —`docs/epics`, el estado acumulativo `Planificada`/`Completada`, la sección `Piezas`—: `references/actualizar-artefactos/epica.md`.
- La idea persistida —`docs/ideas`, las cabeceras `> **Procesada en:**` y `> **Requiere:**`—: `references/actualizar-artefactos/idea.md`.
- Los índices por disparadores —los `README.md` de `docs/decisions` y `docs/lessons` con sus campos `Disparadores`, `Resumen` y `Estado`—: `references/consultar-artefactos/indice-disparadores.md`.
- El registro de experiencias —`EXPERIENCIAS.md`, los campos `Id Tarea Esperado Obtenido Corrección` y `Estado` con `pendiente`/`consolidada`—: `references/operar-experiencias/experiencias.md`.

La serie numerada de un directorio —prefijo, ancho, cálculo del siguiente— la declara el documento del artefacto que la usa o el consumidor que conoce su convención; la regla general vive en línea en `references/consultar-artefactos.md`, junto a la operación `siguiente`.

## Frontera entre dominio y convención

Los skills consumidores expresan acciones de dominio —«la próxima pendiente», «marcar bloqueada», «registrar el veredicto», «crear la tarea»— y las piezas gestoras resuelven ubicación, formato y aplicación leyendo el documento de reglas del artefacto. La frontera que separa lo que un consumidor puede escribir en su `SKILL.md`:

- **Dominio — puede nombrarse:** los artefactos como objetos del trabajo del usuario: la tarea por su referencia, la propuesta, la épica, la idea, la decisión, la lección. Su referencia es vocabulario del dominio, no configuración.
- **Convención — vive embebida, no delegada:** ubicaciones de almacenamiento —nombres de archivos y directorios—, formatos internos —forma de líneas, comentarios de enlace, plantillas—, marcas y etiquetas de estado, nombres de sección, nomenclaturas de series y prefijos. Los literales del artefacto viven en su documento de reglas; los ajenos a un artefacto, en el consumidor que los usa.
- **Formato externo — tampoco es convención configurable:** la sintaxis de Markdown —encabezados `##`, casillas `- [ ]`, negritas, comentarios— y el formato Keep a Changelog —`## [Unreleased]`, `### Added`, `[YANKED]`— son contrato fijo del artefacto, no decisión del proyecto.

Ejemplos del inventario de fugas: «marcar `[x]` la línea del índice» es fuga doble —marca y ubicación—; la acción es «marcar la tarea completada». «`docs/tasks/132-x.md`» como referencia de la tarea concreta es dominio; «`docs/tasks/`» como lugar donde viven las tareas es convención. «`## Revisión`» es convención —un nombre de sección—; «el veredicto del subagente» es dominio.

## Personalización al instalar

Al instalar, el agente instalador recorre la guía anterior: para cada convención que difiere del valor por defecto, edita el literal en cada archivo que lo contiene —el documento de reglas del artefacto y cada consumidor que lo embebe—. Un literal compartido puede vivir en varios archivos y en piezas de varios conjuntos; la forma segura de no dejar ocurrencias es buscar el valor por defecto —y el nombre de la convención— en todas las piezas instaladas y editar cada resultado. Las plantillas de `assets/` de los consumidores reproducen literales de la convención por defecto y se reescriben igualmente.

Cada conjunto instala su propia guía —el instalador la encuentra en `.teleprompter/<conjunto>/PERSONALIZE.md`— y cada guía asume solamente la presencia de su propio conjunto y de sus dependencias. Cuando el proyecto instala varios conjuntos de la colección, la personalización se aplica una sola vez sobre la unión instalada: se recorren las guías de todos los conjuntos presentes, cada literal compartido se edita en todas sus ocurrencias de la unión y los artefactos compartidos se preparan una sola vez.
