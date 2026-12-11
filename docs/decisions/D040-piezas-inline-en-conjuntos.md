# D040: Piezas inline en los conjuntos consumidores

## Estado

Superada por D041

## Contexto

La mecánica de artefactos —`consultar-artefactos`, `actualizar-artefactos`, `consultar-lecciones`, `priorizar-lineas`, `consultar-decisiones`, `operar-changelog` y `operar-experiencias`— vivía en el conjunto `gestores`. Como conjunto, creaba una arista transitiva en el grafo de la colección: `direccion`, `documentacion` y `versionado` dependían de él solo para acceder a esas piezas. La división en conjuntos del dominio 007 y la tarea 157 buscaban que cada conjunto viajara autocontenido.

## Decisión

El conjunto `gestores` deja de ser un paquete instalable. Cada pieza gestora se integra inline en cada conjunto que la consume: cada conjunto transporta su propia copia, y esa copia es suya —puede adaptarla a su contexto—. No hay copia canónica ni verificación de identidad entre copias. Cuando una pieza que una copia no instala se menciona en el texto de otra, la pieza documenta su degradación en su propio texto, sin depender de que esa otra pieza esté instalada.

## Justificación

- **Sin arista transitiva:** `direccion`, `documentacion` y `versionado` quedan sin dependencias declaradas, y cada conjunto puede instalarse solo con sus piezas.
- **La divergencia es visible:** el instalador clasifica por contenido. Una copia que diverge a propósito produce un conflicto al instalar varios copropietarios, y obliga a elegir. Las copias nacen idénticas, así que la fricción aparece solo tras una divergencia deliberada.
- **Las degradaciones son texto:** una referencia a una pieza no instalada se resuelve con una frase en la propia pieza, sin añadir dependencias ni duplicar skills.

Alternativas descartadas:
- **Un conjunto anfitrión por pieza:** obliga a dependencias cruzadas entre conjuntos, que es justo lo que se quiere eliminar.
- **Mantener `gestores` como conjunto:** conserva la arista transitiva que motivó el cambio.
- **Copia canónica en `gestores` con dependencias declaradas:** el instalador de teleprompter no verifica identidad entre copias, así que la canónica no aporta garantías y añade la arista de vuelta.

## Consecuencias

- La misma pieza existe en varias copias. Un cambio en una pieza compartida debe aplicarse idéntico a todas sus copias, o el instalador marca conflicto. La sincronía es manual hasta que exista un script de comprobación.
- Desinstalar un conjunto copropietario puede retirar piezas que otro conjunto instalado sigue necesitando. Es una limitación aceptada, registrada en el dominio 007 como candidato de mejora para teleprompter.
- Las referencias de enrutado a piezas de otros conjuntos que ya existían antes de esta decisión siguen sin degradación documentada. Quedan fuera de esta decisión y se tratarán por separado.

## Referencias

- `docs/tasks/157-gestores-inline-conjuntos.md` — la tarea que ejecuta la integración.
- `docs/epics/008-revision-refinamiento-conjuntos.md` — la épica que la enmarca.
- `docs/domains/007-coleccion-por-conjuntos.md` — el modelo de conjuntos y la limitación de desinstalación.
- `docs/decisions/D039-copias-instaladas-versionadas-con-refresco.md` — por qué las copias instaladas están versionadas.
