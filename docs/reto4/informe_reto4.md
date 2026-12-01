# Informe del Reto 4 · Inventario de imágenes y etiquetas

> **Proyecto:** MatIA · Datos de instrumental quirúrgico con Python y Bash  
> **Asignatura:** Algoritmos y Estructura de Datos · 2.º Grado en Computación e Inteligencia Artificial · UAX Mare Nostrum · ULAB MatIA  
> **Grupo:** Grupo 01  
> **Integrantes:** Pablo Picón, Francisco Jiménez y Giovanni Giove  
> **Archivos analizados:** `herramienta/listar_archivos.sh`, `herramienta/normalizar.py` y `retos/reto4_imagenes.py`

---

## 1. Objetivo del Reto 4

El Reto 4 combina **Bash** y **Python** para inventariar las imágenes y etiquetas del dataset de visión artificial (formato YOLO dividido en `train`, `valid` y `test`) antes de cruzarlas con la tabla de materiales del hospital en el Reto 5:

1. **Inventario en Bash (`herramienta/listar_archivos.sh`):** recorre recursivamente el directorio del dataset y genera `resultados/inventario.csv` con las columnas `carpeta,subcarpeta,nombre,base,extension`, mostrando además un resumen en terminal por extensión y por carpeta/subcarpeta.
2. **Extracción de código (`codigo_de_nombre` en `herramienta/normalizar.py`):** extrae y normaliza el código del instrumento a partir de nombres con patrón `hash-CODIGO_indice_...`, devolviendo `""` si el nombre no encaja en el formato.
3. **Análisis de inventario (`analizar_inventario` en `retos/reto4_imagenes.py`):** contabiliza imágenes y etiquetas por código y por partición (*split*), detecta nombres sin código válido y utiliza **diferencia de conjuntos** (`bases_imagen - bases_etiqueta` y `bases_etiqueta - bases_imagen`) para localizar imágenes sin etiqueta `.txt` y etiquetas huérfanas sin imagen.

---

## 2. Qué se esperaba obtener

Según [`docs/RETOS.md`](../RETOS.md), el código debe superar las pruebas unitarias (`assert`) y producir sobre los datos de ejemplo (`datos_ejemplo/dataset_mini`):

- **Total:** `22` archivos y `11` imágenes (`train: 7`, `valid: 2`, `test: 2`).
- **Códigos principales:** `QB003R` (3 imágenes y 3 etiquetas), `QH110R` (3 y 2), `QC101R` (1 y 2).
- **Problemas esperados:** `2` imágenes sin etiqueta `.txt`, `1` nombre de imagen sin patrón de código y `1` etiqueta sin imagen.

Posteriormente, ejecutando el flujo completo sobre el dataset real (`dataset_limpio`), se busca responder a las cuestiones del informe: qué códigos aparecen en los nombres de las fotografías y cuántas imágenes carecen de etiqueta.

---

## 3. Implementación realizada

### 3.1. Generación de inventario en Bash (`herramienta/listar_archivos.sh`)

![Implementación de listar_archivos.sh](./img/codigo_listar_archivos.png)

### 3.2. Extracción del código del nombre (`herramienta/normalizar.py`)

![Implementación de codigo_de_nombre en normalizar.py](./img/codigo_normalizar_reto4.png)

### 3.3. Análisis de inventario y emparejamiento (`retos/reto4_imagenes.py`)

![Implementación de analizar_inventario en reto4_imagenes.py](./img/codigo_analizar_inventario.png)

---

## 4. Resultados obtenidos

### 4.1. Validación con datos de ejemplo (`datos_ejemplo/dataset_mini`)

La ejecución de `bash herramienta/listar_archivos.sh datos_ejemplo/dataset_mini resultados/inventario.csv` seguida de `python3 retos/reto4_imagenes.py` coincide exactamente con todos los valores esperados en `docs/RETOS.md`:

![Resultado del Reto 4 con datos de ejemplo](./img/resultado_reto4_ejemplo.jpg)

### 4.2. Ejecución sobre los datos reales (`dataset_limpio`)

Al ejecutar el mismo flujo sobre `../matia_yolo_fase1/dataset/dataset_limpio` se obtuvieron **746 archivos** en total, de los cuales **375 son imágenes `.JPG`** y **366 son etiquetas `.txt`** en carpetas `labels/`:

![Resultado del Reto 4 con datos reales](./img/resultado_reto4_real.jpg)

#### Resumen por código del nombre (datos reales)

| Código del nombre | Imágenes | Etiquetas | Diferencia (sin etiqueta) |
| :--- | :---: | :---: | :---: |
| `NB114R` | 219 | 210 | 9 |
| `BN022R` | 69 | 69 | 0 |
| `IMG` | 56 | 56 | 0 |
| `BN090R` | 19 | 19 | 0 |
| `BN204R` | 12 | 12 | 0 |
| **Total** | **375** | **366** | **9** |

- **Imágenes por partición:** `train` 262 · `valid` 75 · `test` 38.
- **Problemas detectados:** `imagen sin etiqueta .txt`: **9 archivos** (`0` nombres sin código y `0` etiquetas sin imagen).

---

## 5. Respuestas a las cuestiones del informe

1. **¿Qué códigos aparecen en los nombres de las imágenes?**  
   En el dataset real aparecen únicamente **5 códigos distintos**: `NB114R` (219 imágenes), `BN022R` (69), `IMG` (56), `BN090R` (19) y `BN204R` (12). De ellos, cuatro (`NB114R`, `BN022R`, `BN090R` y `BN204R`) siguen el formato de código de fabricante, mientras que **`IMG` no corresponde a un código de instrumento**, sino al prefijo genérico de cámara (`IMG_...`), lo que impide identificar el material solo a partir del nombre del archivo.

2. **¿Cuántas imágenes no tienen etiqueta?**  
   Existen **9 imágenes sin archivo de etiqueta `.txt`**, todas ellas pertenecientes al código **`NB114R`** (`8` en la partición `train` y `1` en `valid`; en `test` las 38 imágenes están completamente etiquetadas). No se ha encontrado ninguna etiqueta huérfana sin imagen ni ningún archivo fuera del patrón `hash-CODIGO_...`.

3. **Otros archivos detectados en el directorio del dataset:**  
   Además de las 375 imágenes y 366 etiquetas, el script en Bash identifica 5 archivos auxiliares o residuales: `data.yaml` (1), `README.roboflow.txt` (1), dos archivos `.cache` generados por YOLO en `train/` y `valid/` (2), y un archivo oculto `.DS_Store` de macOS (1).

---

## 6. Conclusión

El Reto 4 se ha completado con éxito: todas las pruebas unitarias pasan, la validación con `dataset_mini` reproduce exactamente los valores de referencia y el inventario real queda generado en `resultados/inventario.csv` listo para el cruce de conjuntos del Reto 5. El análisis evidencia además tres hallazgos clave para el proyecto MatIA: el fuerte predominio de `NB114R`, las 9 imágenes sin etiqueta en dicho código y la presencia de 56 imágenes etiquetadas bajo el prefijo genérico `IMG`.
