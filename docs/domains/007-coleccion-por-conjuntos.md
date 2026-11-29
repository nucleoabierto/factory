# Colección por conjuntos

## Propósito

La colección de skills se ofrece hoy como una única unidad de 45 piezas: quien quiere solo una parte se lleva la colección entera y elige a mano sin conocer las dependencias internas. Este dominio declara la división de la colección en conjuntos coherentes —cada uno consumible por separado con sus dependencias declaradas— para que la adopción sea proporcional a la necesidad.

## Referencia del modelo

- **Lenguaje ubicuo:**
  - **Pieza:** un skill de la colección —un directorio autocontenido con `SKILL.md` y sus recursos propios (`references/`, `assets/`)—.
    - Ancla: `packages/<conjunto>/skills/` en la fuente; `.agents/skills/` en el destino instalado
  - **Conjunto:** un paquete de la colección que agrupa piezas de un dominio de capacidad, instalable por separado y versionado; declara las piezas de otros conjuntos que necesita para completarse.
    - Ancla: este documento; los manifiestos en `packages/<conjunto>/teleprompter.json`
  - **Frontera:** el límite de un conjunto; una pieza solo cabe donde sus necesidades obligatorias quedan satisfechas —en la misma frontera o como dependencia declarada—.
    - Ancla: este documento
  - **Necesidad obligatoria / deseable / ortogonal:** toda referencia de una pieza a otra se clasifica así —obligatoria si la pieza no funciona sin ella, deseable si mejora pero degrada con gracia, ortogonal si queda fuera del conjunto—.
    - Ancla: este documento
  - **Degradación elegante:** el comportamiento documentado de una pieza cuando una necesidad deseable no está instalada —instrucción reducida o paso omitido, nunca referencia rota—.
    - Ancla: este documento
  - **Composición pura:** un conjunto sin piezas propias cuyas dependencias reúnen la colección entera; preserva la adopción completa en un solo gesto.
    - Ancla: este documento
  - **Copia independiente:** una pieza gestora transportada por varios conjuntos —cada conjunto posee su copia y la divergencia entre copias es legítima; el conflicto de instalación es el mecanismo que la hace visible en destino—.
    - Ancla: este documento
  - **Versión de conjunto:** la versión semver propia que el manifiesto de cada conjunto declara —autoridad sobre el VCS, como en todo paquete—.
    - Ancla: este documento; los manifiestos en `packages/<conjunto>/teleprompter.json`
  - **Tren de liberación:** el evento de liberación único del repositorio —un tag, el CHANGELOG y la puerta humana de siempre— que mueve las versiones de los conjuntos que cambiaron; las cadencias por conjunto quedan descartadas.
    - Ancla: este documento
- **Entidades / estado — la división declarada:**
  - La mecánica de artefactos no tiene conjunto propio: sus siete piezas —`actualizar-artefactos`, `consultar-artefactos`, `consultar-lecciones`, `consultar-decisiones`, `operar-changelog`, `operar-experiencias`, `priorizar-lineas`— viajan como copias independientes dentro de los conjuntos que las consumen, y `actualizar-artefactos` y `consultar-artefactos` viajan siempre juntas porque la lectura de reglas de la segunda vive en `references/` de la primera. La distribución por consumo real: el par de artefactos en `ciclo-revision`, `ciclo-tareas`, `direccion`, `documentacion` y `flujo-ideas`; `consultar-lecciones` en `ciclo-revision`, `ciclo-tareas` y `documentacion`; `priorizar-lineas` en `direccion`, `ciclo-tareas` y `flujo-ideas`; `consultar-decisiones` solo en `ciclo-tareas`; `operar-changelog` solo en `versionado`; `operar-experiencias` solo en `documentacion`.
  - `commit` — contiene solo la pieza `commit`.
  - `evidencia` — `investigar`, `prueba-concepto`: obtener evidencia externa o validar hipótesis sin cambiar el sistema.
  - `redaccion` — `revisar-redaccion`, `pulir-escritura`: el corte limpio del ejemplo original; cero dependencias salientes.
  - `direccion` — `planificar`, `planificar-roadmap`, `mantener-roadmap`, `mantener-prd`, `revisar-arquitectura`, más el par de artefactos y `priorizar-lineas`: épicas, roadmap, PRD y dirección arquitectónica.
  - `documentacion` — `documentar-dominio`, `documentar-producto`, `documentar-guia-estilo`, `aplicar-guia-estilo`, `decisiones-diseno`, `destilar-lecciones`, más el par de artefactos, `consultar-lecciones` y `operar-experiencias`: la documentación viva, las decisiones, el aprendizaje y la guía de estilo.
  - `versionado` — `liberar-version`, `mantener-changelog`, más `operar-changelog`: el ciclo de liberaciones.
  - `flujo-ideas` — `idea-a-tarea`, `lluvia-de-ideas`, `descubrir-problema`, `proponer-forma-solucion`, `refinar-propuesta`, `crear-tareas`, más el par de artefactos y `priorizar-lineas`: de la idea suelta a las tareas definitivas.
  - `ciclo-revision` — `gestionar-pr`, `revisar-pr`, `comentar-pr`, `clasificar-comentarios`, `mejorar-pr`, más el par de artefactos y `consultar-lecciones`: el ciclo de vida del pull request y su revisión.
  - `ciclo-tareas` — `ejecutar-tareas`, `planear-tarea`, `recopilar-contexto`, `evaluar-conectividad`, `planear-implementacion`, `desarrollar-tarea`, `ejecutar-implementacion`, `cerrar-conjunto`, `revisar-implementacion`, más el par de artefactos, `consultar-lecciones`, `consultar-decisiones` y `priorizar-lineas`: el ciclo de desarrollo de una tarea con sus sensores de cierre.
  - `completo` — conjunto de composición pura que depende de todos los demás conjuntos; preserva la adopción completa.
  - Origen: `docs/proposals/006-subpaquetes-por-dominio/propuesta.md`, `docs/epics/007-subpaquetes-por-dominio.md`, `docs/tasks/153-modelo-fronteras-conjuntos.md`
- **Dependencias declaradas entre conjuntos.** El grafo se extrajo de las invocaciones por nombre y las referencias de archivo en `SKILL.md` y `references/` de las piezas; las menciones en prosa —«cuándo no usar», citas de contexto— no son dependencias. La mecánica de artefactos no genera aristas: viaja como copias independientes dentro de cada consumidor:
  - `flujo-ideas` → `direccion` — `idea-a-tarea` invoca `planificar` en modo promoción tras promocionar borradores.
  - `flujo-ideas` → `evidencia` — `refinar-propuesta` resuelve la evidencia externa con `investigar` y `prueba-concepto` como principio rector: la propuesta no va a revisión con su enfoque pendiente de evidencia.
  - `ciclo-revision` → `commit` — `mejorar-pr` commitea correcciones y `gestionar-pr` redacta mensajes con las reglas de `commit`.
  - `ciclo-tareas` → `direccion` — `ejecutar-tareas` invoca los sensores `mantener-prd` y `mantener-roadmap` al cerrar cada tarea.
  - `ciclo-tareas` → `documentacion` — `ejecutar-tareas` invoca los sensores `documentar-dominio`, `documentar-producto`, `destilar-lecciones` y `decisiones-diseno`.
  - `ciclo-tareas` → `versionado` — `ejecutar-tareas` invoca el sensor `mantener-changelog`.
  - `ciclo-tareas` → `ciclo-revision` — `ejecutar-tareas` abre la puerta de ejecución con `gestionar-pr`.
  - `ciclo-tareas` → `flujo-ideas` — `evaluar-conectividad/references/vuelta-demanda.md` lee `lluvia-de-ideas/references/formato-idea.md` para escribir la demanda derivada.
  - `ciclo-tareas` → `evidencia` — `planear-implementacion` resuelve la incertidumbre activa con `prueba-concepto` como principio rector del plan.
  - `ciclo-tareas` → `commit` — `ejecutar-tareas` commitea las escrituras del cierre con `commit`.
  - `commit`, `evidencia`, `redaccion`, `direccion`, `documentacion`, `versionado` → ninguna
  - El grafo no tiene ciclos: `ciclo-tareas` es el sumidero que declara casi toda la colección porque sus sensores de cierre son parte de su contrato; el resto de conjuntos de piezas son fuentes —solo `flujo-ideas` y `ciclo-revision` declaran aristas además del sumidero—.
- **Copias independientes de la mecánica de artefactos:**
  - Cada conjunto posee su copia de las piezas gestoras que transporta: las copias nacen idénticas pero la divergencia es legítima —cada conjunto puede adaptar la suya a su contexto— y el `PERSONALIZE` de cada conjunto documenta los literales ajustables de las piezas que transporta. No hay hogar canónico ni verificación de identidad.
  - El conflicto de instalación es el mecanismo de visibilidad: el instalador clasifica por contenido —idéntico es no-op aunque lo escribiera otro conjunto; divergente sin propiedad probada es conflicto que el usuario resuelve—, así que una divergencia deliberada emerge como conflicto al instalar varios copropietarios y fuerza la elección. Las copias nacen idénticas: la fricción solo aparece tras una divergencia deliberada.
  - Limitación conocida: la desinstalación retira los archivos registrados del conjunto sin verificar copropiedad —desinstalar un copropietario puede retirar una pieza gestora que otro conjunto aún instalado necesita—. Caso límite aceptado; candidato de mejora para el producto de empaquetado.
- **Política de versionado** (D038 — versión propia por conjunto, liberación única):
  - Los diez conjuntos nacen con la versión del tren que los publica primero —`0.8.0`, la próxima liberación—, la misma para `commit`, `evidencia`, `redaccion`, `direccion`, `documentacion`, `versionado`, `flujo-ideas`, `ciclo-revision`, `ciclo-tareas` y `completo`: la línea del paquete único continúa —`factory@0.7.0` → la colección `0.8.0`— y el número lee la era del corte, no una historia que el artefacto no tuvo.
  - La liberación es una sola —el tren—: un tag, el CHANGELOG del repositorio y una puerta humana por evento; los conjuntos que cambiaron avanzan su versión y los que no la conservan. Las cadencias y changelogs independientes por conjunto quedan descartadas —la propuesta los declara fuera de alcance y esta política lo confirma—. El CHANGELOG sigue versionando el tren; los manifiestos versionan cada conjunto.
  - La versión de un conjunto avanza por la señal más fuerte de los cambios que tocan sus piezas o su manifiesto: en la era `0.x` la ruptura sube minor marcada `**Breaking:**` —la convención vigente del CHANGELOG—, la funcionalidad sube minor y la corrección sube patch; `1.0.0` es la promoción de era, decidida por el tren. Un dependiente no avanza por la versión de su dependencia: la restricción absorbe los bumps dentro de la era.
  - Toda dependencia declarada lleva la restricción `>=0.8.0 <1.0.0` —el rango de la era: admite toda la evolución `0.x` y solo dispara cuando una dependencia gradúa a `1.0.0`—. Las aristas se clasifican por naturaleza —invocación de pieza (`flujo-ideas`→`direccion`, `→evidencia`, `ciclo-revision`→`commit`, `ciclo-tareas`→`ciclo-revision`/`evidencia`/`commit`), sensores de cierre (`ciclo-tareas`→`direccion`/`documentacion`/`versionado`), contrato de archivo (`ciclo-tareas`→`flujo-ideas`) y agregación (`completo`→los nueve)— y la forma es uniforme: todos los contratos son del mismo tren y se liberan atómicamente.
  - En cada liberación se verifican las restricciones declaradas contra las nuevas versiones de las dependencias —la que quede insatisfecha se actualiza en el manifiesto del dependiente en el mismo tren, y el dependiente avanza también con la señal de sus propios cambios: una actualización de restricción sin cambios de piezas es corrección, patch—; y un bump de dependencia marcado `**Breaking:**` exige revisar la compatibilidad del dependiente en la misma liberación —en la era `0.x` la trampa ante rupturas es esta regla, no el rango—. `completo` declara `>=0.8.0 <1.0.0` sobre los nueve conjuntos como cualquier otro —su composición pura no lo exime—.
  - Un conjunto nuevo entra a la colección con la versión del tren vigente y sus dependencias declaradas llevan el rango `>=` la versión vigente de cada dependencia y `<` la siguiente frontera de era —`>=0.8.0 <1.0.0` hoy—; una dependencia nueva sobre un conjunto existente se ancla igual.
  - Las restricciones nombran solo piezas del mismo árbol —los orígenes externos están fuera de alcance—; si esa frontera se amplía, esta política se revisa.
- **Invariantes:**
  - Toda pieza tiene conjunto declarado y la pertenencia es verificable contra la regla de este documento —una pieza nueva declara su conjunto y sus dependencias al entrar a la colección—.
    - Ancla: este documento
  - Toda necesidad obligatoria que cruza frontera queda resuelta como dependencia declarada o co-ubicación —la mecánica de artefactos se co-ubica como copia independiente—; el grafo entre conjuntos no tiene ciclos —el formato de empaquetado los aborta—.
    - Ancla: este documento
  - Toda necesidad deseable no resuelta tiene degradación elegante documentada en la propia pieza —la pieza funciona con solo sus dependencias instaladas—.
    - Ancla: este documento
  - Las listas de conjuntos, dominios y necesidades son abiertas y extensibles: un caso real que no encaje se cubre igual, declarando su pertenencia.
    - Origen: lección `flexibilidad-en-procesos`
- **Degradaciones declaradas** (necesidades deseables sin dependencia):
  - El pulido de redacción preventivo de una docena de piezas invoca `revisar-redaccion` y `pulir-escritura` si están instaladas y el arnés lo permite, con el equivalente manual declarado —sin la dependencia, la pieza conserva su procedimiento.
  - Las derivaciones de registro —`revisar-arquitectura` hacia `crear-tareas`/`decisiones-diseno`, la rama fuera-de-alcance de `gestionar-pr` y `mejorar-pr` hacia `crear-tareas`— son condicionales: sin la pieza destino el trabajo pendiente se entrega como lista de registro manual o se declara en la respuesta. `direccion` no puede depender de `flujo-ideas` —sería circular— y las ramas son condicionales por naturaleza.
  - Las derivaciones «eso corresponde a X» —enrutado entre skills— son señales, no dependencias: sin la pieza destino el procedimiento termina donde termina.
- **Operaciones:**
  - Componer una pieza nueva: consultar este documento —¿a qué conjunto pertenece? ¿qué declara como dependencia?— antes de escribirla.
  - Instalar un conjunto: el empaquetado resuelve sus dependencias transitivamente; instalar `ciclo-tareas` trae casi toda la colección porque es el sumidero del grafo.
  - Adoptar la colección completa: instalar `completo`, que reproduce la unidad actual en un solo gesto.
  - Liberar el tren: `liberar-version` cura el CHANGELOG y propone el bump del tren; los bumps por conjunto se derivan de las piezas tocadas y las restricciones insatisfechas se actualizan en la misma liberación.

## Explicación del dominio

- **Fronteras:**
  - Dentro: la división de las 45 piezas en conjuntos, sus dependencias declaradas, la política de versionado, las degradaciones y el criterio de composición.
  - Fuera: la mecánica del formato de empaquetado —colecciones, manifiestos, resolución transitiva—, que pertenece al producto de empaquetado; los orígenes externos a la colección; el ciclo de vida de liberaciones independientes por conjunto —descartado por la propuesta y confirmado por la política de versionado—; la reescritura de piezas más allá de su frontera.
  - Relaciones: `ciclo-tareas` es el consumidor mayor —declara casi todos los conjuntos—; la mecánica de artefactos no es un conjunto sino copias independientes dentro de cada consumidor; `redaccion` es consumida opcionalmente por una docena de piezas sin dependencia declarada; `evidencia` es dependencia obligatoria de `flujo-ideas` y `ciclo-tareas` —la resolución de evidencia es principio rector de `refinar-propuesta` y `planear-implementacion`, no un accesorio—.
- **Decisiones relevantes:**
  - `docs/proposals/006-subpaquetes-por-dominio/propuesta.md` — la propuesta aprobada que origina el dominio.
  - `docs/epics/007-subpaquetes-por-dominio.md` y `docs/prd/007-subpaquetes-por-dominio.md` — la épica y el PRD del conjunto.
  - `docs/decisions/D003-skills-como-unidades-autocontenidas.md`, `D004-estandar-agent-skills.md`, `D005-division-progresiva-con-references.md` — las decisiones que definen la pieza que este dominio agrupa.
  - `docs/decisions/D038-versiones-por-conjunto-tren-comun.md` — la política de versionado de los conjuntos que este documento declara.

## Estado de salud

- Última revisión: 2026-11-28
- Divergencias conocidas: el modelo está materializado —los diez conjuntos existen como paquetes en `packages/` con sus manifiestos y la raíz es índice de colección—; la mecánica de artefactos viaja como copias independientes desde la disolución del conjunto gestores —la verificación de instalación pasó para cada conjunto y `completo` reproduce byte a byte el árbol anterior a la disolución—; el contenido de las piezas está adaptado a su frontera —sin citas colgadas, con las dependencias obligatorias declaradas y las degradaciones documentadas—.
