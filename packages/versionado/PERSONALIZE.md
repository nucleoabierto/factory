# Personalización del paquete versionado

Versionado instala en `.agents/skills/` las piezas del ciclo de liberaciones —mantenimiento del changelog y liberación de versiones—. Este archivo describe dónde vive cada literal personalizable cuando el proyecto destino usa convenciones distintas de las del paquete.

## Dónde vive cada literal personalizable

Las piezas de artefactos (`consultar-artefactos`, `actualizar-artefactos`, `consultar-lecciones`, `consultar-decisiones`, `priorizar-lineas`, `operar-changelog` y `operar-experiencias`) no son piezas independientes: su documentación vive en `references/` de cada pieza que las usa, y el instalador edita el literal en todas esas copias.

Cuando el proyecto destino usa una convención distinta del valor por defecto, el instalador edita el literal en cada archivo que lo contiene. Los literales ajenos a un artefacto viven embebidos en el `SKILL.md` —o `references/`— de cada pieza que los usa; los literales de un artefacto viven en su documento de reglas, que viaja dentro de la pieza gestora que lo opera —este conjunto transporta las piezas gestoras que sus piezas consumen—. Los literales de este conjunto:

- La política de versionado del changelog (categorías, cuándo liberar): `mantener-changelog` y `liberar-version`.

## Artefactos que operan las piezas gestoras de este conjunto

Las piezas no llevan consigo los artefactos de estado: los crean y los mantienen en el repositorio destino. La estructura mínima que asumen, para que el agente instalador la prepare o verifique:

- `CHANGELOG.md` — changelog del proyecto en formato Keep a Changelog, con la sección `## [Unreleased]` para los cambios no liberados; lo opera `operar-changelog`, integrada en las piezas que la usan.

## Los documentos de reglas de los artefactos

Cada tipo de artefacto tiene un único documento de reglas que declara su ubicación y todos sus literales —formato, marcas, etiquetas, secciones y operaciones—. El que opera la pieza gestora de este conjunto:

- El changelog —`CHANGELOG.md`, `## [Unreleased]`, las categorías y la promoción—: `references/operar-changelog/changelog.md`.

## Personalización al instalar

Al instalar, el agente instalador recorre la guía anterior: para cada convención que difiere del valor por defecto, edita el literal en cada archivo que lo contiene —el documento de reglas del artefacto y cada consumidor que lo embebe—. Un literal compartido puede vivir en varios archivos y en piezas de varios conjuntos; la forma segura de no dejar ocurrencias es buscar el valor por defecto —y el nombre de la convención— en todas las piezas instaladas y editar cada resultado. Las plantillas de `assets/` de los consumidores reproducen literales de la convención por defecto y se reescriben igualmente.

Cada conjunto instala su propia guía —el instalador la encuentra en `.teleprompter/<conjunto>/PERSONALIZE.md`— y cada guía asume solamente la presencia de su propio conjunto y de sus dependencias. Cuando el proyecto instala varios conjuntos de la colección, la personalización se aplica una sola vez sobre la unión instalada: se recorren las guías de todos los conjuntos presentes, cada literal compartido se edita en todas sus ocurrencias de la unión y los artefactos compartidos se preparan una sola vez.
