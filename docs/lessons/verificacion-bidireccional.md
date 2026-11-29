# Verificación bidireccional

## Lecciones

- **Al verificar un modelo declarado contra la realidad, audita en las dos direcciones: que lo existente conforma con el modelo y que el modelo cubre lo necesario.** Por qué: la auditoría del grafo de dependencias verificó solo que las referencias cruzadas tenían dependencia declarada —conformidad— y concluyó el grafo fiel; la pregunta inversa —¿hay invocaciones obligatorias sin declarar?— reveló dos dependencias estructurales ausentes que la degradación no podía cubrir sin rediseño. La verificación en una sola dirección produce confianza falsa con evidencia verdadera.
  Disparadores: verificación, auditoría, grafo de dependencias, modelo declarado, conformidad, cobertura, comparar modelo con realidad, invariante, barrido estático
  Origen: 20261128T192157
