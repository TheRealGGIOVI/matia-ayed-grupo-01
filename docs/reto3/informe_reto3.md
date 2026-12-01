# Informe del Reto 3 · Contar piezas por caja

> **Proyecto:** MatIA · Datos de instrumental quirúrgico con Python y Bash  
> **Asignatura:** Algoritmos y Estructura de Datos · 2.º Grado en Computación e Inteligencia Artificial · UAX Mare Nostrum · ULAB MatIA  
> **Grupo:** Grupo 01  
> **Integrantes:** Pablo Picón, Francisco Jiménez y Giovanni Giove  
> **Archivo analizado:** `retos/reto3_cajas.py`  
> **Datos utilizados:** `datos_ejemplo/ejemplo_matia.xlsx` (19 registros) para comprobar el programa y `matIA-Data Set.xlsx` (208 registros) para el análisis  
> **Documento complementario:** [informe_reto3_analisis.md](./informe_reto3_analisis.md)

---

## 1. Objetivo del Reto 3

Cada hoja «Caja …» del Excel indica qué materiales lleva una caja y cuántas unidades de cada uno. El objetivo es **calcular las piezas de cada caja** y compararlas con el total escrito a mano, a pesar de varios problemas en los datos:

- Unas líneas citan el `id_material` y otras el `codigo_material`.
- El código de caja solo aparece en una fila de cada hoja.
- Hay referencias que no existen y puede haber códigos compartidos por varios materiales.
- La última fila no es un material, sino un **total escrito a mano**.

El equipo debía implementar tres funciones:

1. **`construir_indices(materiales)`:** crea los diccionarios para buscar un material por id o por código.
2. **`resolver(referencia, por_id, por_codigo)`:** encuentra el material citado o explica por qué no se puede determinar.
3. **`cantidad_valida(texto)`:** acepta solo cantidades enteras mayores que 0.

El recorrido de las hojas y la generación del informe ya estaban hechos; se explican en el apartado 3.3.

---

## 2. Comprobación con los datos de ejemplo

Según [`docs/RETOS.md`](../RETOS.md), el programa debe superar las pruebas (`assert`) y producir los siguientes valores con los datos de ejemplo:

| Comprobación | Valor esperado | Valor obtenido |
| :--- | :---: | :---: |
| Piezas de CG-A (total escrito) | 8 (12) | 8 (12) |
| Piezas de CG-B (total escrito) | 7 (8) | 7 (8) |
| Caja repetida en la hoja `Cajas` | CG-A | CG-A |
| Caja que no está en la hoja `Cajas` | CG-B | CG-B |
| Referencias que no existen | 2 | 2 |
| Cantidades no válidas | 2 | 2 |
| Filas de total | 2 | 2 |
| Referencias ambiguas | 1 | 1 |
| Códigos de caja con espacios | 1 | 1 |
| Líneas repetidas | 1 | 1 |

**Todas las pruebas se superan y todos los valores coinciden.** Esta es la salida **con los datos de ejemplo**:

![Datos de ejemplo: piezas por caja e incidencias por motivo](./img/resultado_reto3.png)

![Datos de ejemplo: materiales con más unidades](./img/grafico_unidades.png)

### 2.1. Por qué no coinciden los totales del ejemplo

- **CG-A (faltan 4 piezas):** 2 corresponden a `QF200R`, un código ambiguo, y 1 a `QZ999R`, que no existe. Queda 1 sin explicar. La cantidad de `ej015` está vacía: si fuera 1, el total cuadraría, pero es solo una hipótesis.
- **CG-B (falta 1 pieza):** corresponde a `CASA-A 20 USOS`, una referencia que no existe. El total escrito incluye las dos líneas de `ej006`, que está repetido.

### 2.2. Por qué 7 materiales con caja y 11 sin caja no suman 19

La tabla de ejemplo tiene **19 filas, pero solo 18 ids distintos**, porque `ej013` está repetido. La comparación correcta es **7 + 11 = 18 ids**. Además, solo 8 de los 11 materiales «sin caja» no aparecen en ninguna línea. `ej012` y `ej015` sí aparecen, pero con una cantidad no válida, y `ej009` podría ser el material de la referencia ambigua `QF200R`.

---

## 3. Implementación realizada

### 3.1. Índices de materiales (`construir_indices`)

![Implementación de construir_indices en retos/reto3_cajas.py](./img/codigo_construir_indices.png)

La función recorre los materiales una sola vez y crea dos diccionarios:

- **`por_id`:** relaciona cada `id_material`, sin espacios laterales, con su material.
- **`por_codigo`:** relaciona cada código normalizado con una **lista** de materiales. Si se guardase un solo material por código, el último sustituiría al anterior y no se detectarían los códigos repetidos.

Los ids y códigos vacíos no se añaden. Para normalizar los códigos se reutiliza `normalizar_codigo`, del Reto 2.

### 3.2. Búsqueda de referencias, validación y pruebas

![Implementación de resolver y cantidad_valida, junto con las pruebas](./img/codigo_resolver_cantidad.png)

**`resolver`** busca primero por id. Si no lo encuentra, busca por código normalizado:

| Situación | Resultado |
| :--- | :--- |
| La referencia es un id | Devuelve el material y `"id"` |
| El código corresponde a un solo material | Devuelve el material y `"código"` |
| El código corresponde a varios materiales | Devuelve `None` y `"referencia ambigua: …"` |
| No aparece como id ni como código | Devuelve `None` y `"referencia que no existe"` |

Ante una referencia ambigua, la función **no elige un material al azar**: devuelve el motivo para registrarlo como incidencia.

**`cantidad_valida`** quita los espacios laterales y comprueba primero con `isdigit()` que el texto esté formado por cifras. Solo entonces lo convierte con `int()`. Gracias al cortocircuito de `and`, los textos `""`, `"-1"` y `"uno"` devuelven `False` sin provocar un error. El valor `"0"` también se rechaza, porque no es mayor que 0.

**`pruebas`** ejecuta también las pruebas del Reto 2. Después comprueba las búsquedas por id y por código normalizado, una referencia ausente, los índices vacíos y varias cantidades.

### 3.3. Recorrido de las hojas y resumen (código proporcionado)

El programa recorre las hojas cuyo nombre empieza por `"Caja "`. En cada fila:

1. **Identifica la caja.** Si la celda está vacía, usa el último código de caja leído. Al empezar la hoja, parte del código que aparece en su nombre. También registra los códigos que cambian al normalizarlos.
2. **Separa los totales.** Una fila sin referencia y con una cantidad numérica se guarda en `total_escrito`, pero no se suma como material.
3. **Resuelve la referencia.** Si no se puede resolver, registra el motivo y pasa a la siguiente fila.
4. **Comprueba si la línea está repetida.** El conjunto `vistas` guarda parejas `(caja, id)`. Una repetición se registra como incidencia, pero **sí se suma** si su cantidad es válida, porque el programa no puede saber si es un error o hay más unidades.
5. **Valida y suma la cantidad.** Si no es válida, registra la incidencia sin sumarla. Si es válida, actualiza las piezas y líneas de la caja, las unidades del material y las cajas en las que aparece.

Usar el nombre de la hoja como punto de partida es imprescindible en `CG-LAPAROTOMIA`: su código no está en la primera fila de datos, sino en la **fila 58**. Sin ese valor inicial, las **56 líneas anteriores** (filas 2 a 57) no tendrían caja asignada.

La siguiente captura muestra el final del recorrido, desde la resolución de referencias, y la preparación del resumen:

![Resolución de referencias, acumulación de cantidades y preparación del resumen](./img/codigo_recorrido_resumen.png)

Al terminar, el programa detecta las cajas repetidas o no declaradas, obtiene los materiales sin caja y agrupa las incidencias por motivo. Por último, guarda un informe en Markdown y dos archivos CSV: uno de incidencias y otro de unidades por material. Todos quedan en `resultados/`, una carpeta que no se sube a GitHub.

![Guardado de los resultados en Markdown y CSV](./img/codigo_guardado.png)

---

## 4. Resultados obtenidos con el Excel de 208 registros

Se ejecutó `retos/reto3_cajas.py` con `matIA-Data Set.xlsx`, configurado en `config_local.py`. Todas las pruebas se superaron. Los resultados de este apartado **no corresponden a las capturas del apartado 2**, que muestran los datos de ejemplo.

### 4.1. Piezas por caja

| Caja | Líneas válidas | Piezas calculadas | Total escrito | Diferencia | ¿Está en la hoja `Cajas`? |
| :--- | :---: | :---: | :---: | :---: | :---: |
| CG-LAPAROTOMIA | 95 | 146 | 146 | 0 | Sí (3 veces) |
| CG-TIROIDES | 46 | 66 | 66 | 0 | Sí |
| CG-APENDICE | 37 | 52 | 52 | 0 | **No** |
| CG-BASICA | 35 | 49 | 49 | 0 | Sí |
| CG-HERNIA | 33 | 46 | 46 | 0 | Sí |
| **CG-LPS_OBESIDAD** | 30 | 40 | 43 | **3** | Sí |
| CG-AMBULATORIA | 14 | 23 | 23 | 0 | Sí |
| CG-LPS_O_LAPAROSCOPIA | 20 | 21 | 21 | 0 | Sí |
| **CG-FISTULA** | 20 | 20 | 21 | **1** | Sí (2 veces) |
| **Total** | **330** | **463** | **467** | **4** | — |

- **Materiales con unidades contabilizadas:** 179 de 208.
- **Materiales sin caja:** 29. Aquí sí se cumple que 179 + 29 = 208, porque no hay ids repetidos.

### 4.2. Incidencias

El programa registró **14 incidencias**: 9 filas de total (una por caja), 4 referencias que no existen y 1 código de caja con un espacio inicial. No encontró referencias ambiguas, líneas repetidas ni cantidades no válidas en las referencias resueltas.

Las 9 filas de total son esperables. Estas son las otras 5 incidencias, con el número de fila de Excel:

| Hoja | Fila | Valor original | Cantidad | Incidencia |
| :--- | :---: | :--- | :---: | :--- |
| Caja CG-FISTULA | 2 | `' CG-FISTULA'` | — | Código de caja con un espacio inicial (la línea sí se suma) |
| Caja CG-FISTULA | 22 | `EA831R5` | 1 | Referencia que no existe |
| Caja CG-LPS_OBESIDAD | 2 | `HARMONIC` | 1 | Referencia que no existe |
| Caja CG-LPS_OBESIDAD | 16 | `20 USOS` | 1 | Referencia que no existe |
| Caja CG-LPS_OBESIDAD | 27 | `SIN REFERENCIA` | 1 | Referencia que no existe |

### 4.3. Posibles correspondencias

Al revisar las referencias sin resolver, se encontraron dos posibles coincidencias. Las dos corresponden a **materiales que figuran sin caja**:

| Referencia de la caja | Posible material | Indicio | Duda |
| :--- | :--- | :--- | :--- |
| `EA831R5` | `matcg000157` (`EA831R`, categoría `ANOSCOPIO`) | Los códigos solo se diferencian en el `5` final | `EA831R5` también tiene un formato de fabricante válido, por lo que podría ser otro modelo |
| `HARMONIC` | `matcg000183` (categoría `HARMONIC`) | Coincide con la categoría | El material no tiene código, y `resolver` no busca por categoría |

`20 USOS` y `SIN REFERENCIA` no identifican ningún material concreto, por lo que no se propone ninguna correspondencia. **No se ha sustituido ninguna referencia**: las dos posibles coincidencias deben revisarse con el catálogo o la caja física.

### 4.4. Hoja `Cajas`

La hoja tiene 12 filas y 9 códigos distintos:

- **Códigos repetidos:** `CG-LAPAROTOMIA` aparece 3 veces, con las descripciones `LAPAROTOMIA 1`, `2` y `3`. `CG-FISTULA` aparece 2 veces, como `FISTULA 1` y `2`. Los números sugieren que podrían ser **varias cajas con el mismo código**, no necesariamente un error. Aun así, un código que debería identificar una sola caja no permite distinguirlas.
- **Código sin guion:** la hoja de composición usa `CG-APENDICE`, pero en `Cajas` figura `CGAPENDICE`, con la descripción `APENDICE`. Probablemente sea la misma caja. `normalizar_codigo` no añade guiones, por lo que el programa las considera distintas.

### 4.5. Materiales con más unidades

Los códigos y las categorías se muestran tal como figuran en la tabla:

| Material | Código | Categoría | Unidades | N.º de cajas |
| :--- | :--- | :--- | :---: | :---: |
| `matcg000052` | `BH111R` | `MOSQUITO CURVO` | 33 | 9 |
| `matcg000051` | `BH110R` | `MOSQUITO RECTO` | 14 | 8 |
| `matcg000119` | `BT020R` | `FARABEAUF` | 14 | 7 |
| `matcg000036` | `BD511R` | `ADSON C/D` | 11 | 6 |
| `matcg000035` | `BD222R` | `ADSON S/D` | 11 | 6 |
| `matcg000031` | `BD050R` | `PINZA DISECCION S/D` | 10 | 6 |
| `matcg000071` | `BH443R` | `KOCHER CURVO S/D` | 10 | 5 |
| `matcg000120` | `BT021R` | `FARABEAUF` | 10 | 5 |

`matcg000052` es el material con más unidades y **el único que aparece en las 9 cajas**.

---

## 5. Respuestas a las cuestiones del informe

Las respuestas se refieren al Excel de 208 registros. El análisis del ejemplo está en los apartados 2.1 y 2.2.

1. **¿Coincide el total escrito con la suma?**

   **Coincide en 7 de las 9 cajas.** Faltan 3 piezas en CG-LPS_OBESIDAD (40 calculadas y 43 escritas) y 1 en CG-FISTULA (20 calculadas y 21 escritas).

2. **Cuando no coincide, ¿qué explica la diferencia?**

   **Las 4 referencias que no existen en la tabla explican toda la diferencia**, ya que cada una tiene 1 unidad:

   - **CG-LPS_OBESIDAD:** 40 + 3 (`HARMONIC`, `20 USOS` y `SIN REFERENCIA`) = **43**.
   - **CG-FISTULA:** 20 + 1 (`EA831R5`) = **21**.

   Por tanto, los totales coinciden con las cantidades anotadas en las hojas. El problema está en **identificar los materiales**, no en la suma. Esto no demuestra que las cantidades coincidan con las piezas físicas: si una cantidad anotada y su total contienen el mismo error, la comparación no lo detecta.

3. **¿Qué materiales no están en ninguna caja?**

   El programa no encuentra unidades en las cajas para **29 materiales**, y ninguno aparece en las líneas que se han podido resolver:

   | Situación | Materiales | Cantidad |
   | :--- | :--- | :---: |
   | Sin categoría | `matcg000181` y del `matcg000184` al `matcg000208` | 26 |
   | Posible correspondencia con una referencia no resuelta | `matcg000157` y `matcg000183` | 2 |
   | Con categoría y sin correspondencia propuesta | `matcg000009` (código `CONMED`) | 1 |

   **Los 26 materiales sin categoría detectados en el Reto 1 coinciden exactamente con 26 de los 29 materiales sin caja.** Una posible explicación es que se añadieran a la tabla más tarde y sus datos quedaran incompletos, ya que 25 tienen ids consecutivos. Los datos no permiten confirmarlo. El caso restante, `matcg000181`, tampoco tiene código ni descripción.

   No se puede asegurar que los 29 estén fuera de todas las cajas, porque hay 4 referencias sin identificar. Si se confirmaran las dos correspondencias propuestas, quedarían **27 materiales sin caja**. Incluso entonces, `20 USOS` y `SIN REFERENCIA` seguirían sin identificar.

---

## 6. Limitaciones y propuestas de mejora

- **Las piezas se cuentan una vez por hoja de composición.** El total de 463 no tiene en cuenta si hay varias cajas físicas con el mismo código. Habría que confirmar si `LAPAROTOMIA 1`, `2` y `3`, y `FISTULA 1` y `2`, son cajas distintas con la misma composición. Si es así, cada una debería tener un código propio.
- **Los ids repetidos no se registran como incidencia.** En los datos de ejemplo, `ej013` corresponde a `QM300R` y a `QM301R`. Como `por_id` guarda un solo material por id, la segunda fila sustituye a la primera. El Excel de 208 registros no tiene ids repetidos. Guardar una lista por id, como en `por_codigo`, permitiría detectarlos.
- **No se diferencian los tipos de referencias sin resolver.** `HARMONIC` podría ser un material sin código, `20 USOS` parece una anotación y `EA831R5` tiene formato de código. Separarlos facilitaría la revisión. Las posibles coincidencias deberían proponerse a una persona, nunca aplicarse automáticamente.
- **Los códigos de caja no se comparan sin guiones.** Se podría avisar de casos como `CGAPENDICE` y `CG-APENDICE` sin unirlos automáticamente.
- **`isdigit()` acepta algunos caracteres que `int()` no puede convertir.** Por ejemplo, `"²".isdigit()` es `True`, pero `int("²")` provoca un error. No ocurre en ninguno de los dos archivos. Se puede evitar usando `isdecimal()`.

---

## 7. Conclusión

El programa del Reto 3 supera todas las pruebas y obtiene **todos los valores esperados** con los datos de ejemplo. En el Excel de 208 registros, resuelve 330 de las 334 líneas de material y calcula **463 piezas en 9 cajas**. El total coincide con el escrito en 7 de ellas.

Las 4 piezas de diferencia corresponden exactamente a las **4 referencias no resueltas**. Dos de ellas podrían corresponder a materiales que figuran sin caja. Además, los **26 materiales sin categoría del Reto 1 no aparecen en ninguna línea resuelta**. Estos resultados muestran qué filas revisar primero, pero las correspondencias deben confirmarse antes de modificar los datos.
