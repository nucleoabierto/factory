# D041: Piezas de artefactos fusionadas en `references/` de cada consumidor

## Estado

Aceptada

## Contexto

D040 integró las siete piezas de artefactos (`consultar-artefactos`, `actualizar-artefactos`, `consultar-lecciones`, `consultar-decisiones`, `priorizar-lineas`, `operar-changelog` y `operar-experiencias`) como carpetas completas de skill dentro de cada conjunto que las consume. Así cada conjunto siguió siendo autocontenido, pero las piezas seguían existiendo como skills independientes, con su propio `SKILL.md`, invocables por nombre y copiadas en varios conjuntos. Eso mantenía visibles las copias como piezas y obligaba a degradar las referencias entre ellas.

## Decisión

Las siete piezas dejan de existir como skills independientes. Su contenido se fusiona en `references/` de cada pieza consumidora: cada consumidor lleva un documento por pieza integrada (`references/<pieza>.md`) y una carpeta con sus reglas (`references/<pieza>/`). El `SKILL.md` del consumidor apunta a esos documentos donde los usa. Las referencias que antes eran invocaciones por nombre pasan a ser lecturas de esos documentos.

El conjunto `gestores` ya no existe como paquete, y tampoco existen sus piezas como carpetas en `packages/` ni en `.agents/skills/`.

## Justificación

- **Ninguna pieza de artefactos es ya un skill independiente.** Desaparecen las copias como unidades visibles y las degradaciones entre ellas, porque ya no hay invocaciones que degradar.
- **Cada consumidor es autocontenido en sentido estricto:** lleva lo que lee, sin depender de que otro skill esté instalado junto a él.
- **Se respeta el formato de D005:** el material largo vive en `references/`, y el cuerpo del `SKILL.md` del consumidor se mantiene dentro de su límite.

Alternativas descartadas:
- **Fusionar el texto en el `SKILL.md` de cada consumidor:** lleva las reglas al cuerpo y rompe la división progresiva de D005.
- **Mantener las carpetas de D040:** deja las piezas como skills independientes, que es lo que se quiere eliminar.
- **Conservar una pieza de artefactos en un único conjunto y declararla como dependencia:** vuelve a crear la arista transitiva que D040 quitó.

## Consecuencias

- **Duplicación de reglas.** Cada consumidor lleva su copia de las reglas que usa. En la versión fusionada son 24 consumidores y unas 5.200 líneas de reglas, frente a las unas 1.070 de las siete piezas originales. Es un coste de tamaño, y es el precio de que cada consumidor sea autocontenido.
- **Edición en cada copia.** Un cambio en una regla de artefactos debe aplicarse en todas sus copias. El instalador edita los literales de personalización en cada archivo que los contiene, pero la edición de contenido sigue siendo manual. La sincronía entre copias queda pendiente de un script de comprobación.
- **Las guías de personalización** apuntan a `references/<pieza>/` dentro de cada consumidor, y se describe en ellas que el instalador edita todas las copias.
- **Los conjuntos conservan sus dependencias declaradas.** Ninguna se añade ni se retira por esta decisión.

## Referencias

- `docs/decisions/D040-piezas-inline-en-conjuntos.md` — la decisión que esta sustituye en lo que toca a las carpetas de skill.
- `docs/decisions/D005-division-progresiva-con-references.md` — el formato que se respeta.
- `docs/decisions/D003-skills-como-unidades-autocontenidas.md` — la unidad de distribución que se mantiene para los consumidores.
- `docs/tasks/157-gestores-inline-conjuntos.md` — la tarea que ejecuta la fusión.
