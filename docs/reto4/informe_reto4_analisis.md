# Análisis Cuantitativo y Estadístico · Reto 4

> **Proyecto:** MatIA · Datos de instrumental quirúrgico con Python y Bash  
> **Asignatura:** Algoritmos y Estructura de Datos · 2.º Grado en Computación e Inteligencia Artificial · UAX Mare Nostrum · ULAB MatIA  
> **Grupo:** Grupo 01  
> **Integrantes:** Pablo Picón, Francisco Jiménez y Giovanni Giove  
> **Documento complementario:** [informe_reto4.md](./informe_reto4.md)

---

## 1. Resumen ejecutivo

Este informe detalla el análisis cuantitativo, estadístico y de calidad del inventario del dataset real de visión artificial (`dataset_limpio`), generado con `herramienta/listar_archivos.sh` y procesado mediante `retos/reto4_imagenes.py`.

### Indicadores clave (KPIs)

| Indicador | Valor obtenido | Porcentaje / Referencia |
| :--- | :---: | :---: |
| **Total de archivos inventariados** | `746` archivos | `100,00 %` del directorio `dataset_limpio` |
| **Total de imágenes (`.JPG`)** | `375` imágenes | `50,27 %` de los archivos totales |
| **Total de etiquetas válidas (`labels/*.txt`)** | `366` etiquetas | `97,60 %` de cobertura sobre las 375 imágenes |
| **Imágenes sin etiqueta `.txt`** | `9` imágenes | `2,40 %` de las imágenes (todas en `NB114R`) |
| **Etiquetas huérfanas / nombres sin patrón** | `0` archivos | `0,00 %` |
| **Códigos distintos extraídos** | `5` códigos | `4` de fabricante + `1` prefijo genérico (`IMG`) |
| **Ratio de desbalanceo (máx. / mín.)** | `18,25 : 1` | `NB114R` (`219`) frente a `BN204R` (`12`) |
| **Imágenes no trazables por nombre (`IMG`)** | `56` imágenes | `14,93 %` del dataset de imágenes |

---

## 2. Composición del directorio del dataset (`746` archivos)

### 2.1. Distribución por extensión de archivo

| Extensión | Archivos | % sobre total (`746`) | Rol en el dataset |
| :--- | :---: | :---: | :--- |
| `JPG` | 375 | `50,27 %` | Imágenes del instrumental (`images/`) |
| `txt` | 367 | `49,20 %` | 366 etiquetas YOLO (`labels/`) + 1 `README.roboflow.txt` |
| `cache` | 2 | `0,27 %` | Cachés generadas por entrenamiento YOLO (`train/`, `valid/`) |
| `yaml` | 1 | `0,13 %` | Configuración de clases del dataset (`data.yaml`) |
| `DS_Store` | 1 | `0,13 %` | Archivo de metadatos residual de macOS (`.DS_Store`) |
| **Total** | **746** | **`100,00 %`** | **5 archivos auxiliares/residuales (`0,67 %`)** |

---

## 3. Análisis de particiones (*train / valid / test*)

| Partición (*split*) | Imágenes (`images/`) | % de imágenes (`375`) | Etiquetas (`labels/`) | Imágenes sin etiqueta | Tasa de emparejamiento |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `train` | 262 | `69,87 %` | 254 | 8 | `96,95 %` |
| `valid` | 75 | `20,00 %` | 74 | 1 | `98,67 %` |
| `test` | 38 | `10,13 %` | 38 | 0 | `100,00 %` |
| **Total** | **375** | **`100,00 %`** | **366** | **9** | **`97,60 %`** |

### Lectura estadística de las particiones

- **Proporción del *split*:** el reparto real (`69,87 % / 20,00 % / 10,13 %`) se ajusta con gran precisión al estándar **70 / 20 / 10** habitual en exportación desde Roboflow/YOLO.
- **Localización de la pérdida de etiquetas:** el **`88,89 %`** de las imágenes sin etiqueta (`8` de `9`) se concentra en `train` (tasa de fallo del `3,05 %` en entrenamiento), el **`11,11 %`** (`1` de `9`) en `valid` (`1,33 %`), mientras que el conjunto de `test` está **`100,00 %` íntegro**.

---

## 4. Distribución de frecuencias y desbalanceo por código

| Pos. | Código del nombre | Imágenes | % sobre `375` | % acumulado | Etiquetas | Cobertura (%) | Tipo de código |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | `NB114R` | 219 | `58,40 %` | `58,40 %` | 210 | `95,89 %` | Código de fabricante |
| 2 | `BN022R` | 69 | `18,40 %` | `76,80 %` | 69 | `100,00 %` | Código de fabricante |
| 3 | `IMG` | 56 | `14,93 %` | `91,73 %` | 56 | `100,00 %` | Prefijo genérico (no fabricante) |
| 4 | `BN090R` | 19 | `5,07 %` | `96,80 %` | 19 | `100,00 %` | Código de fabricante |
| 5 | `BN204R` | 12 | `3,20 %` | `100,00 %` | 12 | `100,00 %` | Código de fabricante |
| — | **Total** | **375** | **`100,00 %`** | **`100,00 %`** | **366** | **`97,60 %`** | — |

### Hallazgos estadísticos críticos

1. **Desbalanceo severo de clases (`18,25 : 1`):**
   - Una sola clase (`NB114R`) acapara más de la mitad de todo el dataset (**`58,40 %`**).
   - Las dos clases mayoritarias (`NB114R` + `BN022R`) concentran el **`76,80 %`** de las imágenes (`288` de `375`).
   - En el extremo opuesto, `BN090R` y `BN204R` suman juntas apenas **31 imágenes (`8,27 %`)**, lo que supone un riesgo alto de infrarrepresentación durante el entrenamiento y validación del detector.

2. **Concentración total de las incidencias de etiquetado (`100 %` en `NB114R`):**
   - Todas las imágenes sin etiqueta `.txt` (`9` de `9`) pertenecen a `NB114R`, lo que representa un **`4,11 %`** de pérdida dentro de esa clase, frente a un `100,00 %` de cobertura en las otras cuatro categorías.

3. **Pérdida de trazabilidad por nomenclatura (`IMG`):**
   - **56 imágenes (`14,93 %`)** llevan el prefijo `IMG` en lugar de un código de fabricante. Aunque cuentan con su archivo `.txt` (`100 %` emparejadas), no podrán vincularse automáticamente por nombre con la hoja `Materiales` en el Reto 5.

4. **Brecha de cobertura respecto al catálogo hospitalario:**
   - Frente a los **206 códigos distintos** no vacíos registrados en la hoja `Materiales` (Reto 1 y Reto 2), en las fotografías solo aparecen **4 códigos de fabricante** (`NB114R`, `BN022R`, `BN090R`, `BN204R`), lo que representa como máximo un **`1,94 %`** del catálogo total del Excel (pendiente de verificar en el Reto 5 cuántos de esos 4 existen realmente en la tabla).

---

## 5. Eficiencia algorítmica del emparejamiento

La función `analizar_inventario()` resuelve el emparejamiento entre imágenes y etiquetas mediante operaciones de **conjuntos (`set`)** en Python (`bases_imagen - bases_etiqueta` y `bases_etiqueta - bases_imagen`):

- **Coste computacional:** $O(N)$ en tiempo promedio para construir los conjuntos y calcular las diferencias sobre los $N = 746$ registros del CSV, evitando búsquedas anidadas $O(N^2)$ que habrían requerido del orden de $375 \times 366 = 137.250$ comparaciones.
- **Integración Bash + Python:** el uso de expansiones de parámetros nativas de Bash (`${var##*/}`, `${var%.*}`) en `listar_archivos.sh` evita lanzar subprocesos externos por cada uno de los 746 archivos, haciendo el inventariado prácticamente instantáneo.

---

## 6. Conclusiones y anticipación del Reto 5

1. **Integridad alta (`97,60 %`), pero mejorable:** basta con revisar o generar las **9 etiquetas faltantes** de `NB114R` (8 en `train`, 1 en `valid`) y limpiar los 3 archivos residuales (`.DS_Store` y los 2 `.cache`) para dejar el dataset técnicamente limpio.
2. **Riesgo principal para el modelado:** el desbalanceo de **`18,25 : 1`** y la presencia de **`14,93 %`** de imágenes con código genérico `IMG` son los dos factores de mayor impacto de cara al entrenamiento y al cruce de conjuntos del Reto 5.
