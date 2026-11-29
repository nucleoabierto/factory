# Factory

Conjunto de skills que cubren el ciclo de vida completo del desarrollo de producto, desde el refinamiento de una idea hasta la integración del código en el repositorio.

> **Estado del proyecto:** en desarrollo. El motor interno (idea → tarea → pull request, con revisión técnica independiente, dos puertas humanas y aprendizaje) está completo; el producto entregable está en construcción. Ver [Estado actual](#estado-actual) y [Hacia dónde va](#hacia-dónde-va).

---

## Estado actual

Factory está en desarrollo. El motor interno está completo: cubre el ciclo desde una idea suelta hasta el pull request fusionado, con revisión técnica independiente, dos puertas humanas y aprendizaje. Lo que falta es el producto entregable: gestión a nivel de código y de producto.

### Skills disponibles

**Flujo de idea a tarea**

| Skill | Qué hace |
|-------|----------|
| `lluvia-de-ideas` | Acompaña una conversación de lluvia de ideas y la convierte en un archivo por idea en `docs/ideas/`. |
| `idea-a-tarea` | Orquesta el flujo completo: retoma propuestas pendientes e ideas persistidas, o coordina las capacidades en orden. |
| `descubrir-problema` | Transforma una idea suelta en un problema formulado con su oportunidad, sin proponer solución. |
| `proponer-forma-solucion` | Determina la forma de la solución a alto nivel: categoría, alternativas y fuera de alcance. |
| `refinar-propuesta` | Descompone la solución validada en borradores de tarea y los envía a revisión asíncrona. |
| `crear-tareas` | Crea tareas desde una solicitud articulada o promociona los borradores de una propuesta aprobada. |
| `planificar` | Produce la épica de un conjunto de trabajo y refleja su agrupación en `TODO.md`; cierra la planeación del flujo. |
| `planificar-roadmap` | Organiza las líneas de trabajo del producto —épicas, hitos y tareas sueltas— en `ROADMAP.md` por horizontes Now/Next/Later y refleja los comprometidos en `TODO.md`. |
| `priorizar-lineas` | Compara las líneas de trabajo abiertas y produce escenarios de priorización —atributos relativos, alternativas con implicaciones y doble puerta humana— persistidos en `docs/priorizaciones/`; invocable bajo demanda y por los disparadores de revisita. |

**Ejecución y cierre**

| Skill | Qué hace |
|-------|----------|
| `ejecutar-tareas` | Ejecuta el ciclo de tareas: lee `TODO.md`, toma la siguiente pendiente, la ejecuta en su rama, la revisa y la entrega en un pull request. |
| `planear-tarea` | Ejecuta la mitad de planeación del flujo de desarrollo: contexto, conectividad y plan con suite, y se detiene. |
| `desarrollar-tarea` | Ejecuta la mitad de ejecución: toma una tarea con plan aprobado y completa la implementación con desviaciones. |
| `recopilar-contexto` | Reúne el contexto que una tarea de desarrollo necesita —archivos similares, patrones, documentación de dominio y producto, lecciones y decisiones— y lo registra en la tarea. |
| `evaluar-conectividad` | Evalúa si lo que la tarea asume está conectado con el codebase y produce un veredicto antes de la planeación. |
| `planear-implementacion` | Produce el plan de una tarea de desarrollo antes de escribir código, con su suite de pruebas esperada. |
| `prueba-concepto` | Valida una hipótesis técnica con código desechable —test, script temporal, prototipo— y alimenta con la conclusión al plan o la propuesta. |
| `ejecutar-implementacion` | Ejecuta el desarrollo siguiendo el plan técnico y registra las desviaciones. |
| `revisar-implementacion` | Revisión técnica adversarial del diff contra las convenciones del proyecto. |
| `gestionar-pr` | Gestiona el pull request de una tarea: lo abre con descripción orientada al revisor, conduce el bucle de comentarios hasta la aprobación y lo fusiona tras el cierre. |
| `cerrar-conjunto` | Cierra un conjunto de trabajo agotado: verifica el criterio de cierre de la épica, la marca `Completada` y elimina la agrupación de `TODO.md`. |
| `mantener-roadmap` | Mantiene `ROADMAP.md` fiel a la ejecución: refleja el estado de las líneas de Now, retira las completadas e invoca `planificar-roadmap` ante divergencia de dirección. |
| `commit` | Crea commits siguiendo Conventional Commits en español. |

**Memoria del proyecto**

| Skill | Qué hace |
|-------|----------|
| `investigar` | Investiga un tema y produce un documento con conclusiones y referencias verificables. |
| `decisiones-diseno` | Registra decisiones de diseño con formato híbrido bajo `docs/decisions/`. |
| `destilar-lecciones` | Anota en `EXPERIENCIAS.md` las correcciones transferibles del usuario y las destila en notas por tema bajo `docs/lessons/`, en el mismo acto. |
| `consultar-lecciones` | Recupera las lecciones aprendidas que aplican al trabajo a realizar. |
| `consultar-decisiones` | Recupera las decisiones de diseño vigentes que rigen el trabajo a realizar. |
| `consultar-artefactos` | Responde consultas mecánicas sobre los artefactos del sistema —índice, tareas, índices de decisiones y lecciones, ideas y series— que los demás skills le delegan. |
| `actualizar-artefactos` | Ejecuta las escrituras mecánicas sobre los artefactos del sistema —marcas del índice, `## Estado` y secciones de las tareas, ideas procesadas y promoción de borradores— que los demás skills le delegan. |
| `operar-changelog` | Ejecuta las operaciones mecánicas del changelog —localización, volcado de no liberados, anotación por categoría, estado, bump semver, promoción a versión y marcado de retiradas— que los demás skills le delegan. |
| `operar-experiencias` | Ejecuta las operaciones mecánicas del registro de experiencias —`Id` únicos, listados por estado o tarea, anexado y marcado de consolidadas— que los demás skills le delegan. |

**Salud del dominio y del producto**

| Skill | Qué hace |
|-------|----------|
| `documentar-dominio` | Mantiene la documentación viva de los dominios bajo `docs/domains/` tras cada tarea de desarrollo. |
| `documentar-producto` | Mantiene la documentación de producto del proyecto evaluado tras cada tarea de desarrollo, con escenarios anclados a su suite de pruebas. |
| `mantener-prd` | Crea y mantiene el PRD del conjunto: casos de uso con ID y comportamiento esperado, declarados antes de planear y sincronizados con las desviaciones. |
| `mantener-changelog` | Mantiene el changelog del proyecto evaluado: registra en los no liberados los cambios con impacto observable, agregados por épica o propuesta. |
| `liberar-version` | Libera una versión del proyecto evaluado: cura los no liberados, propone el bump semver justificado y promueve la sección con la confirmación del usuario. |
| `revisar-arquitectura` | Evalúa la arquitectura de un dominio con criterios DDD y persiste el informe en `docs/architecture-reviews/`. |
| `revisar-pr` | Revisión independiente de un *pull request* arbitrario del proyecto evaluado; produce un informe local con hallazgos por severidad y veredicto. |
| `comentar-pr` | Publica los hallazgos del informe de `revisar-pr` como comentarios *conventional* autocontenidos —anclados a línea con propuesta o generales en la review—, solo tras confirmación del usuario. |
| `clasificar-comentarios` | Triage de la revisión recibida en un PR propio: clasifica cada hilo abierto en corregir/responder/aplazar con propuesta y produce el documento de triage local, acumulable por rondas. |
| `mejorar-pr` | Aplica el triage sobre un PR propio: corrige el cambio, publica las respuestas en sus hilos y los resuelve —todo tras confirmación del usuario. |

**Diseño**

| Skill | Qué hace |
|-------|----------|
| `documentar-guia-estilo` | Genera y mantiene la guía de estilo del proyecto evaluado (`DESIGN.md` como contrato + tokens CSS), en diálogo con el usuario o como sensor al cerrar tareas de frontend. |
| `aplicar-guia-estilo` | Aplica la guía al escribir frontend —tokens antes que literales— y valida el cumplimiento con evidencia estática y renderizada. |

**Calidad de escritura**

| Skill | Qué hace |
|-------|----------|
| `revisar-redaccion` | Revisa el estilo de un texto en español: claridad, coherencia, tono, precisión léxica. |
| `pulir-escritura` | Corrige ortografía, gramática, puntuación, tipografía y formato Markdown. |

Cada skill se invoca por su nombre. El procedimiento completo está en `.agents/skills/<nombre>/SKILL.md`.

### Instalación

La colección se instala en cualquier repositorio con [teleprompter](https://github.com/nucleoabierto/teleprompter), seleccionando conjuntos con `--package`:

```sh
teleprompter install nucleoabierto/factory --package completo      # la colección entera (45 piezas)
teleprompter install nucleoabierto/factory --package ciclo-tareas  # un conjunto y sus dependencias
```

| Conjunto | Piezas | Dependencias |
|----------|--------|--------------|
| `commit` | `commit` | — |
| `evidencia` | `investigar`, `prueba-concepto` | — |
| `redaccion` | `revisar-redaccion`, `pulir-escritura` | — |
| `direccion` | `planificar`, `planificar-roadmap`, `mantener-roadmap`, `mantener-prd`, `revisar-arquitectura` + mecánica de artefactos¹ | — |
| `documentacion` | `documentar-dominio`, `documentar-producto`, `documentar-guia-estilo`, `aplicar-guia-estilo`, `decisiones-diseno`, `destilar-lecciones` + mecánica de artefactos¹ | — |
| `versionado` | `liberar-version`, `mantener-changelog` + `operar-changelog` | — |
| `flujo-ideas` | `idea-a-tarea`, `lluvia-de-ideas`, `descubrir-problema`, `proponer-forma-solucion`, `refinar-propuesta`, `crear-tareas` + mecánica de artefactos¹ | `direccion`, `evidencia` |
| `ciclo-revision` | `gestionar-pr`, `revisar-pr`, `comentar-pr`, `clasificar-comentarios`, `mejorar-pr` + mecánica de artefactos¹ | `commit` |
| `ciclo-tareas` | `ejecutar-tareas`, `planear-tarea`, `recopilar-contexto`, `evaluar-conectividad`, `planear-implementacion`, `desarrollar-tarea`, `ejecutar-implementacion`, `cerrar-conjunto`, `revisar-implementacion` + mecánica de artefactos¹ | `direccion`, `documentacion`, `versionado`, `ciclo-revision`, `flujo-ideas`, `evidencia`, `commit` |
| `completo` | — (composición pura) | los nueve conjuntos |

¹ La mecánica de artefactos no es un conjunto propio: sus piezas —`actualizar-artefactos`, `consultar-artefactos` y las que cada consumidor necesita (`consultar-lecciones`, `consultar-decisiones`, `priorizar-lineas`…)— viajan como copias independientes dentro de los conjuntos que las consumen.

Las dependencias se resuelven solas: instalar `ciclo-tareas` trae también sus dependencias transitivas. Cada conjunto se instala en `.agents/skills/` del repositorio destino y trae su propia guía de personalización (`teleprompter guide`).

### Cómo funciona el ciclo de trabajo

Dos orquestadores cubren el ciclo completo: `idea-a-tarea` convierte una idea en tareas planificadas y `ejecutar-tareas` ejecuta las tareas de `TODO.md` hasta el pull request fusionado. El estado entre pasos y entre sesiones viaja en artefactos —`TODO.md`, el archivo de cada tarea, la propuesta, la épica—, no en la conversación, de modo que cualquier flujo se puede retomar donde quedó. El mapa exhaustivo de conexiones —quién invoca a quién, qué sensores corren al cierre, qué skills se activan por convención— vive en [docs/mapa-de-flujos.md](docs/mapa-de-flujos.md).

De la idea a la tarea:

1. El skill `idea-a-tarea` coordina el flujo: `descubrir-problema` formula el problema, `proponer-forma-solucion` decide la forma de la solución y `refinar-propuesta` produce la propuesta con sus borradores.
2. La propuesta queda pendiente `[p]` en la sección «Propuestas en revisión» de **`TODO.md`**, a la espera de la decisión del usuario.
3. Si el usuario la aprueba, `crear-tareas` promociona los borradores a tareas definitivas y `planificar` cierra la planeación agrupando el conjunto en su épica —o bajo un encabezado ligero si no amerita épica—; si la rechaza, la propuesta queda descartada pero conservada.

De la tarea al pull request:

1. **`TODO.md`** es el índice de trabajo activo: tareas agrupadas por hito o sueltas en la sección «General», más las propuestas en revisión. Los hitos completados se eliminan del índice.
2. El skill `ejecutar-tareas` toma la siguiente tarea pendiente `[ ]`, la marca en progreso `[~]` y la ejecuta en su propia rama siguiendo su archivo; si la tarea declara un tipo con especialista (hoy `desarrollo` y `mantenimiento (refactoring)`), el ejecutor elige el punto de entrada según su estado de planeación: sin plan aprobado la enruta a `planear-tarea` —contexto, conectividad y plan con aprobación del usuario— y con plan aprobado a `desarrollar-tarea`, que la implementa.
3. Al terminar, la marca en revisión `[r]` y lanza un **subagente independiente** que revisa el diff sin ver el razonamiento del ejecutor, cotejándolo además contra las lecciones aprendidas.
4. Si el subagente aprueba, `gestionar-pr` abre el **pull request** de la tarea con una descripción orientada al revisor y conduce el bucle de comentarios: la aprobación del usuario sobre el PR es la **puerta de ejecución**.
5. Aprobado el PR, la tarea se marca completada `[x]` y corren los sensores de cierre sobre la rama: `mantener-changelog` para toda tarea; `documentar-dominio`, `documentar-producto` y `mantener-prd` para las del sub-flujo de desarrollo; `destilar-lecciones` si el usuario corrigió algo —en sesión o en el PR—. El usuario aprueba el paquete de cierre —la **puerta de cierre**— y el PR se fusiona dejando un commit por tarea en la rama principal.

### Estructura del repositorio

```
teleprompter.json   Índice de la colección: los once conjuntos instalables
packages/           Los conjuntos de la colección —cada uno con su manifiesto,
                    su PERSONALIZE.md y sus piezas bajo skills/ (SKILL.md + references/)
docs/architecture-reviews/  Informes de revisión de arquitectura
docs/decisions/     Decisiones de diseño (DNNN-slug.md)
docs/domains/       Documentación viva de los dominios
docs/epics/         Épicas: planeación de conjuntos de tareas
docs/lessons/       Lecciones aprendidas consolidadas por tema
docs/proposals/     Propuestas del flujo de idea a tarea y sus borradores
docs/research/      Investigaciones
docs/reviews/       Informes de revisión de escritura
docs/tasks/         Archivos de tarea individuales
product-docs/       Documentación de producto de Factory (sitio MkDocs)
todo-app/           Prueba del flujo externo: todo app en vanilla JS (D018)
EXPERIENCIAS.md     Registro append-only de correcciones del usuario
TODO.md             Índice de trabajo activo: tareas y propuestas
```

### Cómo empezar

Clona el repositorio y abre `TODO.md`. Las skills vienen instaladas y versionadas en `.agents/skills/` — el repo se autoinstala la colección completa con `teleprompter install --path . . --package completo` y las copias se commitean—. La fuente de las piezas vive en `packages/`: al editarlas, la reinstalación que refresca las copias forma parte del cierre de la tarea — la regla y sus detalles viven en `AGENTS.md`—. Las tareas pendientes `[ ]` son las siguientes en ejecutarse. Cada archivo en `docs/tasks/` describe su objetivo, dependencias, resultado esperado y criterios de calidad.

Para ejecutar una tarea, sigue el procedimiento del skill `ejecutar-tareas` o el descrito en su archivo.

> **Nota:** Factory se construye a sí mismo mediante un principio *bootstrap*: cada nueva capacidad se registra como decisión de diseño, se crea como tarea, se ejecuta, se revisa y se commitea dentro del propio sistema. Esto es una herramienta interna de desarrollo, no parte del producto entregable.

---

## Hacia dónde va

Factory avanza hacia un **producto entregable** que cubre el ciclo completo de desarrollo de producto. Lo que existe hoy —del refinamiento de ideas a la ejecución de tareas con revisión técnica independiente y puertas humanas— es un subconjunto del ciclo. El producto entregable lo extenderá:

- **Gestión a nivel de código**: revisión de código como capacidad del producto.
- **Gestión a nivel de producto**: *features*, *releases*, *feedback* de usuarios.

### Flujo asíncrono, no autónomo

El flujo no es autónomo: es asíncrono. El agente avanza el trabajo que puede ejecutar sin supervisión y se detiene en los puntos que requieren revisión o aprobación del usuario. El usuario delega la ejecución pero mantiene el control sobre lo que se hace.

### Validación externa

El producto entregable se validará construyendo un proyecto real con el sistema Factory, no solo usándolo sobre sí mismo. La prueba de concepto adoptada es una **todo app en vanilla JS** conforme a la especificación TodoMVC, construida en la subcarpeta `todo-app/` del repositorio (ver [D018](docs/decisions/D018-todo-app-vanilla-js-prueba-flujo-externo.md)).

### Lo que Factory no es

Factory no es un IDE, ni un gestor de proyectos, ni un sistema de CI/CD. Son skills que un agente de IA usa dentro de las herramientas existentes. No reemplaza las herramientas de desarrollo: las complementa.

---

## Documentación

- [Definición del proyecto](docs/definicion-proyecto.md) — propósito, alcance, estado actual y proceso de trabajo.
- [Mapa de flujos](docs/mapa-de-flujos.md) — conexión exhaustiva de los skills: orquestadores, capacidades, sensores, artefactos de estado y puertas humanas.
- [Visión del proyecto](product-docs/vision.md) — dirección aspiracional.
- [Decisiones de diseño](docs/decisions/) — registro de decisiones.
- [Investigaciones](docs/research/) — análisis que motivan las decisiones.
