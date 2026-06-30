# Proyecto QUBO-QAOA: matching bipartito 4x4 con morbilidad de consulta externa

## Dataset
Nombre del dataset: INP_4_Morbilidad_Consulta_Externa.csv

Fuente usada: archivo CSV proporcionado para el proyecto y contrastado con el portal oficial de datos abiertos del Gobierno de México.

Institución responsable: datos.gob.mx, con origen en el conjunto de datos de causas de morbilidad de consulta externa.

URL de la fuente: https://www.datos.gob.mx/dataset/causas_morbilidad_consulta_externa

URL raw del CSV usado en `data/`: https://github.com/vandread12/INP_Morbilidad_Consulta_Externa/blob/main/INP_4_Morbilidad_Consulta_Externa.csv

Licencia o condiciones de uso: Creative Commons Attribution 4.0.

Fecha de consulta: 2026-06-29.

Dominio del problema: salud pública, morbilidad agregada de consulta externa.

## Modelado
Conjunto A: cuatro años seleccionados del dataset.

Criterio para elegir exactamente 4 elementos de A: se seleccionan los cuatro años con mayor suma total de casos registrados en el CSV. Esta regla es reproducible y depende únicamente de la agregación de la columna `casos` por `anio`.

Conjunto B: cuatro causas diagnósticas seleccionadas del dataset.

Criterio para elegir exactamente 4 elementos de B: se eligen las cuatro causas con mayor recurrencia temporal y mayor acumulado de casos. En la práctica, primero se ordenan por número de años en los que aparecen y luego por total de casos acumulados.

Definición de `x_ij = 1`: el año `i` queda asignado a la causa `j` dentro del matching bipartito 4x4.

Interpretación de `x_ij = 0`: ese emparejamiento no forma parte de la solución elegida.

## Justificación del matching bipartito
El dataset no contiene dos poblaciones naturales de asignación individual, como pacientes y hospitales. Por ello, se propone una abstracción matemática controlada: modelar un lado del grafo bipartito con años y el otro con causas diagnósticas.

Esta transformación es válida para fines educativos porque existen dos conjuntos distinguibles, `anio` y `causas`, puede construirse una matriz 4x4 con una regla objetiva y reproducible, cada entrada de la matriz tiene una interpretación directa como número de casos observados y el problema resultante puede formularse como asignación uno-a-uno y resolverse con QUBO y QAOA.

No se afirma que esta formulación represente una decisión clínica real. Se trata de una adaptación académica del dataset al formato exigido por el proyecto.

## Matriz de score
Columnas usadas del CSV:

- `anio`
- `clave`
- `causas`
- `casos`

Fórmula exacta de `S_ij`:

`S_ij = número de casos observados de la causa j en el año i`

Normalización aplicada: no se aplica normalización en la versión base. El score usa directamente la variable `casos`, porque ya es una magnitud cuantitativa interpretable y comparable dentro del mismo dataset.

Matriz `S` 4x4: se construye con una tabla pivote donde las filas son los 4 años seleccionados y las columnas son las 4 causas seleccionadas. Cada celda contiene el total de `casos` para ese par año-causa.

## Restricciones
Restricción por filas: cada año debe asignarse exactamente a una causa.

Restricción por columnas: cada causa debe recibir exactamente una asignación.

Otras restricciones: no se consideran capacidades adicionales, prioridades clínicas, restricciones geográficas ni dependencia temporal entre años.

Justificación de por qué el problema es matching bipartito: porque se definen dos conjuntos disjuntos de cardinalidad 4 y una variable binaria `x_ij` para cada posible conexión entre ambos lados, imponiendo restricciones uno-a-uno.

Justificación de por qué es razonable modelarlo como QUBO: el objetivo de maximizar la suma de scores puede reescribirse como una minimización binaria cuadrática añadiendo penalizaciones por violación de restricciones de fila y columna. Esto permite implementar el pipeline exigido por el notebook original: construcción del QUBO, validación clásica y aproximación con QAOA local.

## Resultados
Solución clásica exacta: se obtiene evaluando todas las configuraciones binarias o, equivalentemente, las permutaciones factibles del matching 4x4.

Resultado QAOA local: se obtiene mediante una simulación ligera en `numpy` y `scipy`, usando el Hamiltoniano de costo derivado del QUBO.

Comparación clásico vs QAOA local: se reporta comparando energía, score total y factibilidad de la solución obtenida.

## Ética y limitaciones
Riesgos éticos:

- El dominio es salud, por lo que cualquier interpretación excesiva del modelo podría inducir conclusiones inapropiadas.
- Un matching entre años y causas no debe interpretarse como recomendación médica ni como herramienta de asignación de recursos en salud.

Medidas de mitigación:

- Se utilizan datos agregados, sin nombres, expedientes ni identificadores personales.
- La formulación se presenta únicamente con fines educativos.
- No se usa la salida del modelo para toma de decisiones reales.

Limitaciones del modelo:

- La estructura bipartita no surge naturalmente del fenómeno epidemiológico, sino de una adaptación metodológica.
- El score usa solo `casos`, sin incorporar `tasa` u otras variables de contexto.
- La instancia se reduce a 4x4 por requerimiento del proyecto, por lo que no representa toda la complejidad del dataset.
- Los resultados dependen del criterio de selección de años y causas.
