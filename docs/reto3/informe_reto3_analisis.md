# Análisis Cuantitativo y Estadístico · Reto 3

> **Proyecto:** MatIA · Datos de instrumental quirúrgico con Python y Bash  
> **Asignatura:** Algoritmos y Estructura de Datos · 2.º Grado en Computación e Inteligencia Artificial · UAX Mare Nostrum · ULAB MatIA  
> **Grupo:** Grupo 01  
> **Integrantes:** Pablo Picón, Francisco Jiménez y Giovanni Giove  
> **Datos utilizados:** `matIA-Data Set.xlsx` (208 registros) para el análisis principal y `datos_ejemplo/ejemplo_matia.xlsx` (19 registros) para la comparación  
> **Documento complementario:** [informe_reto3.md](./informe_reto3.md)

---

## 1. Resumen ejecutivo

Este informe analiza los resultados de `retos/reto3_cajas.py` con los **208 materiales** y las **9 hojas de composición de cajas** de `matIA-Data Set.xlsx`. Estas hojas suman **343 filas**: 334 líneas de material y 9 totales escritos a mano. El apartado 7 compara los resultados con los datos de ejemplo.

### Indicadores clave (KPIs)

| Indicador | Valor obtenido | Porcentaje / Referencia |
| :--- | :---: | :--- |
| **Referencias resueltas** | `330` de `334` | `98,80 %` de las líneas de material |
| **Líneas válidas (sumadas)** | `330` de `334` | `98,80 %`; todas las resueltas tienen una cantidad válida |
| **Piezas calculadas / escritas** | `463` / `467` | `99,14 %` del total escrito |
| **Cajas cuyo total coincide** | `7` de `9` | `77,78 %` |
| **Diferencia explicada por referencias no resueltas** | `4` de `4` piezas | `100,00 %` de la diferencia |
| **Filas con incidencia** | `14` de `343` | `4,08 %`; 9 son filas de total |
| **Materiales con unidades contabilizadas** | `179` de `208` | `86,06 %` de los materiales |
| **Materiales sin categoría y sin caja** | `26` de `26` | `100,00 %` de los materiales sin categoría |
| **Operaciones con diccionarios / búsqueda lineal** | `658` / `66.492` | `99,01 %` menos (recuento teórico) |

---

## 2. Diferencias entre las piezas calculadas y los totales escritos

### 2.1. Comparación por caja

| Caja | Líneas de material | Líneas válidas | Piezas calculadas | % sobre `463` | Total escrito | Diferencia | Piezas por línea válida |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| CG-LAPAROTOMIA | 95 | 95 | 146 | `31,53 %` | 146 | 0 | `1,54` |
| CG-TIROIDES | 46 | 46 | 66 | `14,25 %` | 66 | 0 | `1,43` |
| CG-APENDICE | 37 | 37 | 52 | `11,23 %` | 52 | 0 | `1,41` |
| CG-BASICA | 35 | 35 | 49 | `10,58 %` | 49 | 0 | `1,40` |
| CG-HERNIA | 33 | 33 | 46 | `9,94 %` | 46 | 0 | `1,39` |
| **CG-LPS_OBESIDAD** | 33 | 30 | 40 | `8,64 %` | 43 | **3** | `1,33` |
| CG-AMBULATORIA | 14 | 14 | 23 | `4,97 %` | 23 | 0 | `1,64` |
| CG-LPS_O_LAPAROSCOPIA | 20 | 20 | 21 | `4,54 %` | 21 | 0 | `1,05` |
| **CG-FISTULA** | 21 | 20 | 20 | `4,32 %` | 21 | **1** | `1,00` |
| **Total** | **334** | **330** | **463** | **`100,00 %`** | **467** | **4** | **`1,40`** |

- **CG-LAPAROTOMIA** reúne casi un tercio de las piezas (`31,53 %`). Junto con CG-TIROIDES y CG-APENDICE, suma 264 de las 463 (`57,02 %`).
- La diferencia supone el `6,98 %` del total escrito en CG-LPS_OBESIDAD y el `4,76 %` en CG-FISTULA. En conjunto, es del **`0,86 %`** ($4 / 467$).
- **CG-FISTULA** es la única caja en la que todas las líneas válidas tienen exactamente 1 unidad.

### 2.2. Origen de la diferencia

| Referencia no resuelta | Caja | Piezas | % de la diferencia (`4`) |
| :--- | :--- | :---: | :---: |
| `HARMONIC` | CG-LPS_OBESIDAD | 1 | `25,00 %` |
| `20 USOS` | CG-LPS_OBESIDAD | 1 | `25,00 %` |
| `SIN REFERENCIA` | CG-LPS_OBESIDAD | 1 | `25,00 %` |
| `EA831R5` | CG-FISTULA | 1 | `25,00 %` |
| **Total** | — | **4** | **`100,00 %`** |

Para comprobarlo, se suman todas las cantidades de las líneas de material, aunque la referencia no se haya podido resolver:

$$\text{CG-LPS\_OBESIDAD} = 40 + 3 = 43 \qquad \text{CG-FISTULA} = 20 + 1 = 21$$

$$\text{Total} = 463 + 4 = 467$$

Así, **los 9 totales escritos coinciden con las cantidades anotadas** (`100,00 %`). En este archivo, la diferencia procede de referencias sin identificar, no de errores en las sumas. Sin embargo, esto no confirma que las cantidades anotadas coincidan con las piezas físicas.

### 2.3. Posible efecto de los códigos de caja repetidos

Las 463 piezas cuentan **una vez cada hoja de composición**. Sin embargo, en la hoja `Cajas`, CG-LAPAROTOMIA aparece 3 veces y CG-FISTULA, 2. Si cada fila fuera una caja física con la misma composición, el número de piezas sería:

| Escenario | Cálculo con las piezas identificadas | Piezas |
| :--- | :--- | :---: |
| Una caja por hoja de composición (resultado del programa) | — | **463** |
| Una caja por cada fila de `Cajas` (hipótesis) | $463 + (2 \times 146) + (1 \times 20)$ | **775** |

La segunda cifra supera a la primera en 312 piezas (`67,39 %`). También supone que `CGAPENDICE` y `CG-APENDICE` son la misma caja. **No es un resultado confirmado**, pero muestra por qué hay que aclarar los códigos repetidos antes de calcular un inventario total.

---

## 3. Análisis de las referencias

### 3.1. Resultado de las 334 búsquedas

| Resultado de `resolver` | Referencias | % sobre `334` |
| :--- | :---: | :---: |
| Encontrada por `id_material` | 218 | `65,27 %` |
| Encontrada por `codigo_material` | 112 | `33,53 %` |
| No existe | 4 | `1,20 %` |
| Ambigua | 0 | `0,00 %` |
| **Total** | **334** | **`100,00 %`** |

De las **330 referencias resueltas**, 218 se encontraron por id (`66,06 %`) y 112 por código (`33,94 %`). **Buscar solo por id dejaría sin resolver esas 112 referencias**, aproximadamente una de cada tres.

### 3.2. Uso de ids y códigos en cada caja

| Caja | Por id | Por código | No resueltas | % por código sobre las líneas de material |
| :--- | :---: | :---: | :---: | :---: |
| CG-LAPAROTOMIA | 60 | 35 | 0 | `36,84 %` |
| CG-TIROIDES | 30 | 16 | 0 | `34,78 %` |
| CG-APENDICE | 25 | 12 | 0 | `32,43 %` |
| CG-BASICA | 33 | 2 | 0 | `5,71 %` |
| CG-HERNIA | 27 | 6 | 0 | `18,18 %` |
| CG-LPS_OBESIDAD | 10 | 20 | 3 | `60,61 %` |
| CG-AMBULATORIA | 12 | 2 | 0 | `14,29 %` |
| CG-LPS_O_LAPAROSCOPIA | 12 | 8 | 0 | `40,00 %` |
| CG-FISTULA | 9 | 11 | 1 | `52,38 %` |
| **Total** | **218** | **112** | **4** | **`33,53 %`** |

Las **9 cajas mezclan ids y códigos**. Las dos con mayor proporción de referencias resueltas por código, CG-LPS_OBESIDAD y CG-FISTULA, son también las únicas con referencias no resueltas. Con solo 9 cajas y 4 casos, esto **no demuestra que usar códigos cause los errores**.

### 3.3. Efecto de normalizar los códigos de material

| Método | Referencias resueltas | % sobre `334` |
| :--- | :---: | :---: |
| Comparación exacta, sin normalizar ningún valor | 330 | `98,80 %` |
| Normalizando ambos valores (programa actual) | 330 | `98,80 %` |
| Normalizando solo la tabla o solo las referencias | 329 | `98,50 %` |

La normalización no recupera más referencias de material en este archivo. El Reto 2 detectó que el código de `matcg000108` era `'BN012R '`, con un espacio final. La caja CG-FISTULA contiene **exactamente el mismo espacio** (fila 7), por lo que los dos valores ya coincidían.

Este caso muestra que **hay que normalizar ambos valores**. Si solo se limpiara uno, la referencia dejaría de encontrarse. La normalización sí corrige el código de caja `' CG-FISTULA'`.

---

## 4. Análisis de las incidencias

### 4.1. Distribución por motivo

| Motivo | Filas | % sobre `14` | % sobre `343` filas | Piezas no sumadas |
| :--- | :---: | :---: | :---: | :---: |
| Fila de total mezclada con los datos | 9 | `64,29 %` | `2,62 %` | No corresponde: no es un material |
| Referencia que no existe | 4 | `28,57 %` | `1,17 %` | 4 |
| Código de caja con espacios o minúsculas | 1 | `7,14 %` | `0,29 %` | 0 |
| **Total** | **14** | **`100,00 %`** | **`4,08 %`** | **4** |

### 4.2. Interpretación

- Las 14 incidencias están en **14 filas distintas**. Las 9 filas de total se deben a cómo está organizado el Excel: hay una en cada caja.
- Sin contar esas filas, quedan **5 incidencias**. Afectan a 5 de las 334 líneas de material (`1,50 %`). Solo 4 impiden sumar la línea.
- **CG-LPS_OBESIDAD** reúne 3 de las 4 referencias no resueltas (`75,00 %`) y CG-FISTULA, la otra (`25,00 %`). No se resuelven el `9,09 %` de las líneas de CG-LPS_OBESIDAD ni el `4,76 %` de las de CG-FISTULA.
- **Sumar los totales como si fueran piezas duplicaría el resultado.** Se añadirían 467 piezas a las 463 calculadas, hasta llegar a **930**: un `100,86 %` más.
- El código de CG-LAPAROTOMIA está en la fila 58. Las **56 líneas anteriores** dependen del nombre de la hoja para saber a qué caja pertenecen. Son el `58,95 %` de las 95 líneas de esa caja y el `16,77 %` de las 334 líneas de material.

### 4.3. Calidad de la hoja `Cajas`

| Indicador | Valor | Porcentaje |
| :--- | :---: | :---: |
| Filas / códigos distintos | 12 / 9 | `75,00 %` de códigos distintos respecto a las filas |
| Códigos repetidos | 2 de 9 | `22,22 %` de los códigos |
| Filas con un código repetido | 5 de 12 | `41,67 %` de las filas |
| Cajas con composición cuyo código aparece en `Cajas` | 8 de 9 | `88,89 %` |

La única caja que no coincide es `CG-APENDICE`, que figura como `CGAPENDICE`. Si se confirma que son la misma, las **9 cajas (`100,00 %`)** tendrían su código en esa hoja. Los códigos repetidos deben revisarse, pero podrían representar varias cajas físicas.

---

## 5. Distribución de las unidades por material

### 5.1. Medidas estadísticas

Las medidas incluyen solo los **179 materiales con unidades contabilizadas**, que suman 463 unidades:

| Medida | Valor |
| :--- | :---: |
| Media | `2,59` unidades |
| Mediana | `1` unidad |
| Primer cuartil ($Q_1$) – tercer cuartil ($Q_3$) | `1 – 3` unidades |
| Mínimo – máximo | `1 – 33` unidades |
| Desviación típica poblacional | `3,34` unidades |

La media (`2,59`) es mayor que la mediana (`1`) porque unos pocos materiales tienen muchas unidades. La distribución es, por tanto, **asimétrica hacia la derecha**. El caso más destacado es `matcg000052`, con 33 unidades, 19 más que los dos materiales siguientes.

### 5.2. Distribución por número de unidades

| Unidades por material | Materiales | % sobre `179` | Unidades totales | % sobre `463` |
| :--- | :---: | :---: | :---: | :---: |
| 1 | 90 | `50,28 %` | 90 | `19,44 %` |
| 2 | 44 | `24,58 %` | 88 | `19,01 %` |
| 3 o más | 45 | `25,14 %` | 285 | `61,56 %` |
| **Total** | **179** | **`100,00 %`** | **463** | **`100,00 %`** |

*Los porcentajes están redondeados, por lo que su suma puede diferir ligeramente del 100 %.*

Aproximadamente **la mitad de los materiales tiene una sola unidad**. En cambio, los que tienen 3 o más representan una cuarta parte de los materiales y reúnen el **`61,56 %`** de las unidades.

### 5.3. Materiales con más unidades

La tabla incluye los 9 primeros porque hay 3 materiales empatados en la décima posición, con 8 unidades:

| Pos. | Material | Categoría | Unidades | % sobre `463` | % acumulado | N.º de cajas |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | `matcg000052` | `MOSQUITO CURVO` | 33 | `7,13 %` | `7,13 %` | 9 |
| 2 | `matcg000051` | `MOSQUITO RECTO` | 14 | `3,02 %` | `10,15 %` | 8 |
| 3 | `matcg000119` | `FARABEAUF` | 14 | `3,02 %` | `13,17 %` | 7 |
| 4 | `matcg000036` | `ADSON C/D` | 11 | `2,38 %` | `15,55 %` | 6 |
| 5 | `matcg000035` | `ADSON S/D` | 11 | `2,38 %` | `17,93 %` | 6 |
| 6 | `matcg000031` | `PINZA DISECCION S/D` | 10 | `2,16 %` | `20,09 %` | 6 |
| 7 | `matcg000071` | `KOCHER CURVO S/D` | 10 | `2,16 %` | `22,25 %` | 5 |
| 8 | `matcg000120` | `FARABEAUF` | 10 | `2,16 %` | `24,41 %` | 5 |
| 9 | `matcg000048` | `PERCHA` | 9 | `1,94 %` | `26,35 %` | 6 |
| — | **Subtotal de los 9 primeros** | — | **122** | **`26,35 %`** | **`26,35 %`** | — |

*El porcentaje acumulado se calcula con las unidades, no sumando porcentajes redondeados. Entre materiales empatados, la posición no indica prioridad.*

**Concentración:** los 9 primeros son el `5,03 %` de los 179 materiales y suman el `26,35 %` de las unidades. Con los **29 primeros (`16,20 %`)** se alcanza al menos el 50 % de las unidades y con los **88 primeros (`49,16 %`)**, al menos el 80 %.

### 5.4. Materiales compartidos entre cajas

| N.º de cajas en las que aparece | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Total |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Materiales** | 126 | 18 | 8 | 8 | 10 | 5 | 1 | 2 | 1 | **179** |

**126 materiales (`70,39 %`)** aparecen en una sola caja y **53 (`29,61 %`)**, en dos o más. Solo `matcg000052` aparece en las 9.

La siguiente tabla muestra cuántos materiales aparecen solo en cada caja. Como no hay líneas repetidas, el número de líneas válidas coincide con el de materiales distintos de cada caja:

| Caja | Materiales distintos | Solo en esta caja | % solo en esta caja |
| :--- | :---: | :---: | :---: |
| CG-LPS_OBESIDAD | 30 | 22 | `73,33 %` |
| CG-LAPAROTOMIA | 95 | 65 | `68,42 %` |
| CG-FISTULA | 20 | 10 | `50,00 %` |
| CG-TIROIDES | 46 | 12 | `26,09 %` |
| CG-APENDICE | 37 | 8 | `21,62 %` |
| CG-LPS_O_LAPAROSCOPIA | 20 | 4 | `20,00 %` |
| CG-BASICA | 35 | 3 | `8,57 %` |
| CG-HERNIA | 33 | 2 | `6,06 %` |
| CG-AMBULATORIA | 14 | 0 | `0,00 %` |

CG-LPS_OBESIDAD y CG-LAPAROTOMIA son las cajas con **mayor proporción de materiales exclusivos**. En cambio, todos los materiales de CG-AMBULATORIA aparecen también en otras cajas.

---

## 6. Materiales con y sin unidades contabilizadas

| Situación | Materiales | % sobre `208` |
| :--- | :---: | :---: |
| **Con unidades contabilizadas** | **179** | **`86,06 %`** |
| Sin caja y sin categoría | 26 | `12,50 %` |
| Sin caja, con posible correspondencia (`matcg000157` y `matcg000183`) | 2 | `0,96 %` |
| Sin caja, con categoría y sin correspondencia propuesta (`matcg000009`) | 1 | `0,48 %` |
| **Subtotal sin unidades contabilizadas** | **29** | **`13,94 %`** |
| **Total** | **208** | **`100,00 %`** |

### 6.1. Relación entre la falta de categoría y la falta de caja

| | Con caja | Sin caja | Total | % sin caja |
| :--- | :---: | :---: | :---: | :---: |
| **Con categoría** | 179 | 3 | 182 | `1,65 %` |
| **Sin categoría** | 0 | 26 | 26 | `100,00 %` |
| **Total** | **179** | **29** | **208** | **`13,94 %`** |

**Ninguno de los 26 materiales sin categoría tiene unidades contabilizadas**, y representan el `89,66 %` de los 29 materiales sin caja ($26 / 29$). Entre los que sí tienen categoría, solo 3 de 182 están sin caja.

Las dos características coinciden claramente, pero eso **no demuestra que una cause la otra**. Como 25 de los 26 tienen ids consecutivos (del `matcg000184` al `matcg000208`), es posible que se añadieran juntos con datos incompletos. Habría que confirmarlo con el responsable de la tabla.

### 6.2. Si se confirmaran las correspondencias

`EA831R5` podría corresponder a `matcg000157` (`EA831R`), y `HARMONIC`, a `matcg000183`. Si se confirmaran ambas correspondencias:

| Indicador | Actual | Si se confirman las dos |
| :--- | :---: | :---: |
| Referencias resueltas | 330 (`98,80 %`) | 332 (`99,40 %`) |
| Piezas calculadas | 463 (`99,14 %` de 467) | 465 (`99,57 %` de 467) |
| Cajas cuyo total coincide | 7 de 9 (`77,78 %`) | 8 de 9 (`88,89 %`) |
| Materiales sin caja | 29 (`13,94 %`) | 27 (`12,98 %`) |

CG-FISTULA pasaría a coincidir con su total. A CG-LPS_OBESIDAD aún le faltarían 2 piezas: `20 USOS` y `SIN REFERENCIA`. Entre `EA831R5` y `EA831R`, la similitud de `SequenceMatcher` es de `0,92`, por encima del umbral de `0,85` del Reto 2. Sin embargo, **los dos códigos tienen un formato válido y podrían ser modelos distintos**. Como se vio en el Reto 2, una similitud alta no basta para unir dos elementos.

---

## 7. Comparación con los datos de ejemplo

Estas capturas corresponden a los **datos de ejemplo**, no al Excel de 208 registros:

![Datos de ejemplo: piezas por caja e incidencias](./img/resultado_reto3.png)

![Datos de ejemplo: unidades por material](./img/grafico_unidades.png)

| Indicador | Datos de ejemplo | Excel de 208 registros |
| :--- | :---: | :---: |
| Filas de materiales / ids distintos | 19 / 18 | 208 / 208 |
| Hojas de composición de cajas | 2 | 9 |
| Líneas de material | 14 | 334 |
| Referencias resueltas | 11 (`78,57 %`) | 330 (`98,80 %`) |
| Líneas válidas | 9 (`64,29 %`) | 330 (`98,80 %`) |
| Piezas calculadas / escritas | 15 / 20 (`75,00 %`) | 463 / 467 (`99,14 %`) |
| Cajas cuyo total coincide | 0 de 2 (`0,00 %`) | 7 de 9 (`77,78 %`) |
| Diferencia explicada por referencias no resueltas | 4 de 5 (`80,00 %`) | 4 de 4 (`100,00 %`) |
| Filas con incidencia | 9 de 16 (`56,25 %`) | 14 de 343 (`4,08 %`) |
| Ids distintos con unidades contabilizadas | 7 de 18 (`38,89 %`) | 179 de 208 (`86,06 %`) |
| Media / mediana de unidades por material | `2,14` / `2` | `2,59` / `1` |

El ejemplo reúne muchos errores en pocas filas para comprobar distintos casos. Incluye referencias ambiguas, cantidades no válidas, líneas repetidas e ids repetidos, que no aparecen en el otro archivo. Por eso **sus porcentajes no permiten estimar la calidad del Excel de 208 registros**. Los dos archivos sí comparten otros problemas: referencias que no existen, filas de total, espacios en un código de caja y códigos repetidos o sin guion en la hoja `Cajas`.

---

## 8. Análisis algorítmico

### 8.1. Tamaño de los índices

| Índice | Claves con 19 registros | Claves con 208 registros | Observación |
| :--- | :---: | :---: | :--- |
| `por_id` | 18 | 208 | En el ejemplo, una de las dos filas de `ej013` se sustituye |
| `por_codigo` | 17 | 206 | El ejemplo tiene 1 código vacío y 1 repetido; el otro archivo tiene 2 vacíos y ninguno repetido |

En el Excel de 208 registros, cada clave de `por_codigo` corresponde a un solo material. Por eso no hay referencias ambiguas. Los 2 materiales sin código (`matcg000181` y `matcg000183`) solo se pueden encontrar por su id.

### 8.2. Coste teórico de las búsquedas

Sean $m = 208$ los materiales y $r = 334$ las referencias. Este cálculo cuenta los materiales recorridos para crear los índices y las búsquedas realizadas. No incluye el coste de normalizar los textos ni mide el tiempo de ejecución.

**Con diccionarios:**

- Crear los índices requiere recorrer 208 materiales.
- Las 218 referencias encontradas por id necesitan 1 búsqueda cada una. Las otras 116 necesitan 2: primero por id y después por código.

$$208 + (218 \times 1) + (116 \times 2) = 658 \text{ operaciones}$$

**Con búsqueda lineal:**

- Las 218 referencias por id requieren 18.236 comparaciones, ya que la búsqueda se detiene al encontrar el id.
- Las otras 116 se comparan con los 208 ids y los 208 códigos. Se revisan todos los códigos para detectar si alguno está repetido.

$$18.236 + 116 \times (208 + 208) = 66.492 \text{ comparaciones}$$

| Datos | $m$ | $r$ | Búsqueda lineal | Diccionarios | Relación | Reducción |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Ejemplo | 19 | 14 | 287 | 39 | `7,36×` | `86,41 %` |
| **Excel de 208 registros** | **208** | **334** | **66.492** | **658** | **`101,05×`** | **`99,01 %`** |

La búsqueda lineal tiene una complejidad $O(m \cdot r)$. Con diccionarios, la complejidad promedio es $O(m + r)$. Por eso la diferencia crece de **`7,36×` a `101,05×`** al aumentar los datos. Esta relación compara operaciones, no tiempos: **no significa que el programa sea 101 veces más rápido**. A cambio, los índices necesitan memoria adicional, $O(m)$.

`resolver` solo consulta el tamaño de la lista de candidatos y, si hay un único material, lo devuelve. No recorre la lista. Las operaciones con los conjuntos y diccionarios que acumulan los resultados también tienen un coste promedio de $O(1)$ por línea.

---

## 9. Conclusiones y recomendaciones

1. **Revisar las 4 referencias no resueltas.** Son solo el `1,20 %` de las líneas de material, pero explican toda la diferencia. Al incluir sus cantidades, coinciden los 9 totales escritos. Conviene empezar por `EA831R5` y `HARMONIC`, que tienen una posible correspondencia.
2. **Revisar juntos los 26 materiales sin categoría.** Ninguno tiene unidades contabilizadas y representan el `89,66 %` de los materiales sin caja. Hay que confirmar si todavía no se han asignado o si sus datos están incompletos.
3. **Dar un código único a cada caja física.** Hay que aclarar qué significan los códigos repetidos, porque el resultado podría pasar de 463 a 775 piezas. También debe confirmarse si `CGAPENDICE` y `CG-APENDICE` son la misma caja.
4. **Mantener la búsqueda por id y por código.** El `33,53 %` de las referencias se resuelve por código. La normalización debe aplicarse siempre a los dos valores, como demuestra `'BN012R '`.
5. **No usar el total escrito como única comprobación.** Que coincida con las cantidades anotadas no garantiza que estas coincidan con las piezas físicas.
6. **Preparar el Reto 5.** Los códigos del Excel de 208 registros no están repetidos, lo que facilita el cruce con las imágenes. Sin embargo, `matcg000181` y `matcg000183` no tienen código, por lo que no podrán cruzarse por ese campo.
