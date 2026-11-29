# Integración inline de gestores en los conjuntos consumidores

## Estado

[ ] Pendiente

## Tipo

refactorización

## Objetivo

Disolver el conjunto `gestores` como paquete independiente integrando su contenido inline dentro de los conjuntos que lo consumen —piezas de mecánica de artefactos y documentos de reglas—, de modo que cada conjunto viaje autocontenido sin la arista de dependencia más transitiva de la colección.

## Dependencias

- Ninguna

## Entrada

- Las piezas de gestores en `packages/gestores/skills/` —actualizar-artefactos, consultar-artefactos, consultar-lecciones, consultar-decisiones, operar-changelog, operar-experiencias y priorizar-lineas—, sus documentos de reglas y su manifiesto.
- El grafo de dependencias declarado en el dominio 007 —qué conjuntos dependen de gestores y para qué—.
- La lección `verificacion-bidireccional` y las lecciones de contratos de skills.
- El comportamiento del instalador ante piezas con el mismo nombre en varios conjuntos —colisión o deduplicación—.

## Resultado esperado

- El conjunto `gestores` eliminado como paquete: sus piezas y documentos de reglas integrados inline en los conjuntos consumidores según el criterio decidido, con las aristas de dependencia correspondientes retiradas de los manifiestos.
- El dominio 007 actualizado con la nueva división y la decisión registrada.
- Las copias instaladas refrescadas y commiteadas según la regla de `AGENTS.md`.

## Criterios de calidad

- Ningún consumidor pierde acceso a la mecánica de artefactos que necesita: cada pieza de gestores tiene un hogar declarado tras la redistribución.
- El instalador resuelve cada conjunto sin colisiones de piezas duplicadas —o la deduplicación queda decidida y verificada—.
- Los documentos de reglas que los consumidores embeben o referencian siguen disponibles en su frontera.
- La colección completa sigue reproduciendo el mismo conjunto de piezas instalables —salvo deduplicación decidida— y los conjuntos instalan en destino limpio.
- Las copias instaladas quedan en sincronía con la fuente al terminar.

## Procedimiento sugerido

1. Inventariar qué pieza de gestores consume cada conjunto y con qué obligatoriedad —el análisis de la 153/156 es el punto de partida—.
2. Decidir el criterio de redistribución: duplicación vendored en cada consumidor, un único conjunto anfitrión por pieza, o mixto —y cómo el instalador resuelve las colisiones—.
3. Registrar la decisión y ejecutar la redistribución en la fuente: piezas, documentos de reglas, manifiestos y grafo del dominio.
4. Verificar en la frontera: instalación de cada conjunto en destino limpio, cero referencias a piezas ausentes, cero colisiones.
5. Reinstalar la colección en el propio repo y commitear las copias refrescadas.

## Notas

- Esta tarea sustituye a la revisión de gestores dentro de la épica: el conjunto se disuelve en lugar de refinarse —la revisión de su contenido queda absorbida por las tareas de los conjuntos que heredan cada pieza—.
- Conviene ejecutarla antes que las demás revisiones de la épica, porque cambia la frontera que esas tareas evalúan —aunque no hay dependencia declarada, el orden importa—.
- La duplicación vendored introduce riesgo de deriva entre copias de la misma pieza en conjuntos distintos —el criterio de redistribución debe sopesarlo contra el coste de la arista de dependencia que elimina—.

## Revisión

- Subagente: [fecha] — [Aprueba | Solicita cambios]
- Usuario (ejecución): [fecha] — [Aprueba | Solicita cambios]
- Usuario (cierre): [fecha] — [Aprueba | Solicita cambios]
