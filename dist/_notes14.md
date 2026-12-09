## v1.0.14 — Hub de ayuda (/ayuda) arreglado

Dos bugs combinados hacían que las tarjetas del centro de ayuda se vieran **vacías**:

1. **Títulos negros** — la hoja del hub fija `--andes-color-text-primary: rgba(0,0,0,.9)` y lo pinta con `!important`; como el hub re-declara la variable en contenedores intermedios, el fix remapea las variables semánticas `andes` de texto/icono con `!important` en `html *`.
2. **Botón opaco encima de las filas** — el tema pintaba opaco `andes-ui-list__item-actionable`, un botón vacío y absoluto que cubre toda la fila (era transparente por diseño). Ahora se deja transparente.

Verificado en `/ayuda` (5 → 0) y sin regresión en `/gz/cart/v2` (0).
