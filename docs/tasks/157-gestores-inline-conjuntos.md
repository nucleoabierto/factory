# Fusión de las piezas de artefactos en los consumidores

## Estado

[r] En revisión

## Tipo

mantenimiento (refactoring)

## Objetivo

Disolver el conjunto `gestores` como paquete independiente fusionando su contenido en `references/` de cada pieza consumidora (D041) —piezas de mecánica de artefactos y documentos de reglas—, de modo que cada conjunto viaje autocontenido sin la arista de dependencia más transitiva de la colección.

## Dependencias

- Ninguna

## Entrada

- Las piezas de gestores en `packages/gestores/skills/` —actualizar-artefactos, consultar-artefactos, consultar-lecciones, consultar-decisiones, operar-changelog, operar-experiencias y priorizar-lineas—, sus documentos de reglas y su manifiesto.
- El grafo de dependencias declarado en el dominio 007 —qué conjuntos dependen de gestores y para qué—.
- La lección `verificacion-bidireccional` y las lecciones de contratos de skills.
- El comportamiento del instalador ante piezas con el mismo nombre en varios conjuntos —colisión o deduplicación—.

## Resultado esperado

- El conjunto `gestores` eliminado como paquete: sus piezas y documentos de reglas fusionados en `references/` de los consumidores según el criterio decidido, con las aristas de dependencia correspondientes retiradas de los manifiestos.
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

## Recopilación de contexto

- Inventario de consumo real: `consultar-artefactos` lo invocan cinco conjuntos (ciclo-revision, ciclo-tareas, direccion, documentacion, flujo-ideas); `actualizar-artefactos` tres (ciclo-tareas, direccion, flujo-ideas); `consultar-lecciones` tres (ciclo-revision, ciclo-tareas, documentacion); `priorizar-lineas` tres con invocaciones incondicionales reales (direccion, ciclo-tareas vía cerrar-conjunto, flujo-ideas vía crear-tareas); `consultar-decisiones` solo ciclo-tareas; `operar-changelog` solo versionado; `operar-experiencias` solo documentacion. commit, evidencia y redaccion no consumen nada de gestores.
- Los documentos de reglas viven en `references/` dentro de cada pieza gestora: viajan automáticamente con la pieza al ser vendored —no son un artefacto aparte—. Las referencias cruzadas usan rutas de instalación (`.agents/skills/<pieza>/references/…`) que no cambian mientras algún conjunto instalado la provea —y el consumidor la provee él mismo al llevarla vendored—.
- Semántica del instalador verificada en la fuente de teleprompter: contenido idéntico en destino clasifica `identical` —no-op sin conflicto aunque lo escribiera otro paquete— y queda registrado en el lock del paquete instalador; contenido divergente sin propiedad probada clasifica `conflict` —la deriva entre copias vendored emerge como conflicto visible al instalar—.
- Limitación descubierta: la desinstalación retira los archivos registrados del paquete sin verificar copropiedad —desinstalar un conjunto copropietario puede retirar una pieza que otro conjunto aún instalado necesita—. Caso límite aceptado, candidato de mejora para el propio teleprompter.
- La guía `gestores/PERSONALIZE.md` declara la estructura de artefactos de la raíz y de `docs/`, los documentos de reglas con sus rutas y los literales personalizables: su contenido debe rebanarse entre las guías de los conjuntos consumidores —cada guía cubre lo que sus piezas necesitan—.

## Evaluación de conectividad

Conectada. Todo lo que la redistribución necesita existe: las piezas con su contenido autocontenido, el instalador con semántica de contenido idéntico compatible con la copropiedad, y los manifiestos declarativos. La única pieza de infraestructura ausente es el mecanismo de sincronía de copias vendored en la fuente —un script de sincronización con modo verificación—, detalle de implementación absorbible en el carril ligero de la propia tarea.

## Plan técnico

Aprobado por el usuario. Distribución por consumo real, fusionada en `references/` de cada pieza consumidora (D041): cada conjunto transporta vendored las piezas gestoras que sus piezas invocan —`consultar-artefactos` ×5, `actualizar-artefactos` ×3, `consultar-lecciones` ×3, `priorizar-lineas` ×3, `consultar-decisiones`/`operar-changelog`/`operar-experiencias` ×1—; las copias nacen idénticas pero cada conjunto posee la suya y la divergencia es legítima —el conflicto de instalación es el mecanismo de visibilidad—; las guías de personalización se rebanan por consumo; sin bump de versión —el tren 0.8.0 no se ha liberado—; la limitación de desinstalación parcial se registra en el dominio 007.

## Suite de pruebas esperada

- Ningún manifiesto declara `gestores` y `packages/gestores/` no existe; el grafo resuelve sin ciclos (Z)
- Cada conjunto consumidor contiene exactamente las piezas gestoras de su distribución (O)
- Instalado cada conjunto solo en destino limpio, el árbol contiene todas las piezas gestoras que sus skills invocan (O)
- Instalado `completo` en destino limpio, el árbol tiene 38 piezas —las siete de artefactos ya no son piezas— y cada consumidor lleva en `references/` las reglas fusionadas que usa (I)
- La unión de las guías cubre los artefactos, directorios y literales de la guía de gestores, y cada guía declara los literales de las piezas que transporta (E)
- El árbol `.agents/skills/` del propio repo no cambia tras la reinstalación (regresión)
- Las referencias cruzadas a `references/` de piezas gestoras resuelven en cada instalación (regresión)

## Desviaciones del plan

- Las siete piezas de artefactos no se transportan como carpetas de skill dentro de cada conjunto, como aprobó el plan. Se fusionan en `references/` de cada pieza consumidora (D041), que supera la distribución por copias de carpeta.
- La distribución por consumo se corrigió con el cierre transitivo a nivel de pieza: `consultar-artefactos` lee los documentos de reglas de `actualizar-artefactos` por ruta relativa —D035: el hogar del documento es la pieza dueña de la escritura—, así que ambas viajan juntas siempre; `ciclo-revision` y `documentacion` reciben `actualizar-artefactos` además de lo distribuido. `consultar-lecciones` y `consultar-decisiones` invocan a `consultar-artefactos` —cierre ya cubierto—. El resto de menciones cruzadas entre piezas gestoras son informativas.

## Revisión

- Subagente: 2026-11-28 — Solicita cambios, aplicados y verificados en la misma ronda; aprueba sin reservas tras la última corrección
- Usuario (ejecución): [fecha] — [Aprueba | Solicita cambios]
- Usuario (cierre): [fecha] — [Aprueba | Solicita cambios]
