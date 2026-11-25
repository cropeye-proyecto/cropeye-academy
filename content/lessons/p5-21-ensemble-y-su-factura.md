# La versión 4: tres modelos, un promedio y una factura

Con la medición ya confiable, el diagnóstico dejó de tener ambigüedad. Entrenar una red convolucional desde cero, con más datos y mejores aumentos, no alcanzaba para llegar al desempeño que el producto necesitaba. La versión 4 nace de aceptar eso y de cambiar la pregunta: en lugar de cómo entrenar mejor un modelo, el equipo se preguntó de dónde conviene partir.

La respuesta fue dejar de entrenar el modelo completo, empezar desde modelos ya entrenados con millones de imágenes, ajustarlos apenas y combinar tres de ellos. Es la decisión más grande de toda esta historia, y también la más cara de sostener.

:::objetivos
- explicar por qué una red entrenada desde cero dejó de alcanzar para el objetivo del proyecto;
- describir qué es un modelo fundacional y por qué se ajusta en lugar de reentrenarse;
- explicar el papel de la calibración de probabilidades antes de promediar modelos;
- enumerar el costo operativo del conjunto y la deuda de reproducibilidad que deja.
:::

## El techo del enfoque anterior

Cuando el conjunto de campo se amplió a más de ocho mil imágenes de entrenamiento, con trece clases más una categoría de rechazo, apareció un candidato convolucional nuevo: la misma familia de la versión 1, pero entrenada con los datos ampliados. Su resultado fue 0,720 de F1 en el conjunto de campo y 0,827 en PlantVillage.

Es una mejora enorme respecto de la versión 1 y sigue siendo insuficiente, por dos motivos a la vez. En campo queda por debajo de lo que el producto necesita, y en laboratorio cae bajo el piso de 0,90 que el criterio de aceptación exigía. No era un problema de épocas ni de tasa de aprendizaje: una red entrenada desde pesos genéricos no tenía suficiente información sobre hojas para aprender, con esos datos, qué le pasa a una hoja.

## Tres modelos que ya saben ver

La alternativa era partir de modelos ya entrenados sobre colecciones enormes de imágenes. Se probaron tres, cada uno con una procedencia distinta.

DINOv2 es un modelo de propósito general entrenado con imágenes diversas, sin etiquetas, que aprendió representaciones visuales muy transferibles. BioCLIP 2 fue entrenado con imágenes de seres vivos y sus nombres científicos, de modo que su espacio visual está organizado alrededor de la diversidad biológica. PlantCLEF viene de un concurso de identificación de plantas y conoce, por construcción, el aspecto de las hojas.

La prueba consistió en congelarlos y entrenar solo una cabeza de catorce salidas encima. Sin ajustar una sola capa interna, midieron 0,871, 0,845 y 0,867 de F1 en el conjunto de campo, y 0,984, 0,953 y 0,992 en PlantVillage. Cualquiera de los tres, sin entrenamiento interno, superaba al candidato convolucional entrenado completo.

Los informes no dejan acta del razonamiento que llevó hasta ahí, y conviene decirlo en lugar de inventarlo. Lo que queda es el resultado y la explicación más económica: un modelo que ya sabe mirar hojas necesita muchos menos datos para aprender qué les pasa, y conserva una noción de textura y forma que el entrenamiento desde cero tiene que reconstruir con los pocos datos disponibles.

## Afinar sin reentrenar

El paso siguiente fue adaptar cada uno a las imágenes del proyecto, pero con la mano liviana. Se descongelaron los últimos cuatro bloques de atención y la cabeza, se entrenó en media precisión, con dos tasas de aprendizaje distintas —una menor para los bloques, otra mayor para la cabeza— y un lote de dieciséis imágenes para que entrara en cuatro gigabytes de memoria de tarjeta gráfica.

```python cropeye-ia/afinar_v4.py
# Solo los últimos bloques se ajustan; el resto del modelo queda congelado.
BLOQUES_AFINADOS = 4
EPOCAS = 4
LR_BLOQUES = 1e-5
LR_CABEZA = 2e-4
LOTE = 16
```

El ajuste subió el desempeño dentro del dominio propio y no necesariamente fuera de él. PlantCLEF afinado llegó a 0,909 de F1 en la validación de campo y a 0,883 en el conjunto de prueba, pero cayó a 0,562 en el conjunto de Pakistán. Adaptar un modelo lo especializa; también lo vuelve más confiado en lo que ya vio.

## Calibrar antes de promediar

La versión final no elige un ganador. Cada uno de los tres modelos afinados produce su propia distribución de probabilidades; esas distribuciones se calibran por temperatura y después se promedian. Sobre el promedio se ajusta además una temperatura del conjunto, que decide cuánto se cree la respuesta combinada. Quedó en 0,85.

```python cropeye-ia/conjunto_v4.py
# Cada miembro se calibra por separado y después se promedian las
# probabilidades. La temperatura del conjunto se ajusta sobre la
# validación de campo, no sobre la prueba.
probs = [calibrar(m.softmax(x), m.temperatura) for m in miembros]
promedio = sum(probs) / len(probs)
confianza = calibrar(promedio, TEMPERATURA_CONJUNTO)
```

El resultado fue 0,908 de F1 y 0,945 de exactitud en el conjunto de campo, 0,995 en PlantVillage, 0,710 en PlantDoc limpio, 0,619 en Pakistán y 0,713 en Tanzania. Sobre imágenes que no son hojas, el sistema rechaza el 74 %; sobre el conjunto de campo, reconoce como desconocido el 98,7 % de las imágenes de la clase de rechazo.

![Tres modelos, un promedio y su costo](assets/diagramas/p5-ensemble-y-su-coste.svg)

La mejora no vino de un modelo mejor. Vino de tres modelos que se equivocan en lugares distintos, y de una calibración que hace comparables sus confianzas. Es la misma idea que sostiene el resto del sistema: cuando no hay una respuesta dominante, conviene combinar criterios antes que elegir uno.

## La factura operativa

El conjunto se paga en operación, no en la pantalla del usuario. Cada análisis ejecuta tres pasadas hacia adelante, una por modelo, y el tiempo total medido con tarjeta gráfica es de 89,2 milisegundos. En un procesador sin tarjeta gráfica, el mismo conjunto tarda alrededor de 1.550 milisegundos: dos órdenes de magnitud que separan una demo fluida de un sistema incómodo.

Cada mapa de calor exige además una pasada hacia atrás sobre el modelo que ganó la predicción. El filtro que decide si la foto es una hoja quedó ejecutándose en el procesador porque la tarjeta gráfica se reserva para los modelos de visión, y esa división obliga a mantener dos entornos de Python con dependencias que no conviven: uno para el filtro y otro para los modelos fundacionales.

A eso se suma el costo de mantener tres modelos en lugar de uno: tres versiones de pesos que actualizar, tres comportamientos que explicar y tres oportunidades de que una actualización rompa algo.

## Lo que no se puede reconstruir

La deuda más seria de esta versión no es de cómputo sino de reproducibilidad, y conviene decirla sin rodeos porque cualquiera que herede el proyecto la va a encontrar.

Los pesos del modelo no están en el repositorio: la carpeta de modelos está ignorada y no existe en un clon nuevo, así que un equipo que clone el proyecto no puede predecir nada hasta conseguir los archivos. El registro de dependencias de la versión 4 apunta a ruedas locales de una máquina concreta, y el archivo general de dependencias no declara las bibliotecas de aprendizaje profundo que el código importa. Los modelos de partida se leen desde una ruta fija fuera del repositorio, y no hay exportación a un formato portable.

:::warning
Un modelo que no se puede reconstruir no es un activo, es un recuerdo. Antes de celebrar una métrica, verifica que exista un camino documentado desde un clon vacío hasta una predicción idéntica: pesos accesibles, dependencias resueltas y una prueba que compare la salida esperada. Si ese camino no existe, la métrica caduca con la máquina que la produjo.
:::

:::autoevaluacion
? ¿Por qué se abandonó la idea de entrenar una red desde cero?
= Porque el mejor candidato convolucional con datos ampliados llegó a 0,720 en campo y 0,827 en PlantVillage, por debajo del piso de 0,90. La arquitectura entrenada desde pesos genéricos no tenía suficiente información sobre hojas. → #el-techo-del-enfoque-anterior
? ¿Qué aporta cada uno de los tres modelos de base?
= DINOv2 aporta representaciones visuales generales, BioCLIP 2 un espacio organizado por diversidad biológica y PlantCLEF experiencia específica en plantas y hojas. Se equivocan en fotos distintas, y el promedio corrige parte del error. → #tres-modelos-que-ya-saben-ver
? ¿Qué significa afinar solo los últimos bloques?
= Congelar casi todo el modelo y entrenar apenas los últimos bloques de atención y la cabeza, con tasas de aprendizaje distintas. Requiere menos memoria y menos datos, y especializa el modelo sin destruir lo que ya sabía ver. → #afinar-sin-reentrenar
? ¿Por qué se calibran las probabilidades antes de promediar?
= Porque cada modelo expresa su confianza a su manera; sin calibrar, un modelo sobreconfiado domina el promedio. La calibración por temperatura hace comparables las distribuciones, y después se ajusta una temperatura del conjunto sobre la validación. → #calibrar-antes-de-promediar
:::

:::comision
? El conjunto de tres modelos es más caro de operar que uno solo. ¿Cómo justifican ese costo?
Lo justificamos con la métrica de campo, que es la que representa el uso real. Un solo modelo convolucional entrenado con los datos ampliados llegaba a 0,720 de F1 en campo y 0,827 en PlantVillage, por debajo del piso que exige nuestro criterio; los tres modelos de base, sin ajustar siquiera sus capas internas, ya lo superaban. El conjunto llega a 0,908 y 0,945, y además mejora el rechazo de imágenes que no son hojas. El costo es real y lo declaramos: 89,2 milisegundos con tarjeta gráfica, alrededor de 1.550 sin ella, tres modelos que mantener y dos entornos de Python. Aceptamos ese costo porque la alternativa no alcanzaba el objetivo del producto, y lo documentamos junto con la deuda de reproducibilidad que deja.
! Presentar el ensemble como una mejora gratuita o afirmar que corre en un teléfono.
:::

## Para profundizar

- `cropeye-ia/tabla_v4.md`: la tabla comparativa de candidatos, conjuntos y latencias.
- `cropeye-ia/fundacional_v4.py`: los tres modelos de base y la evaluación de cada uno por separado.
- `cropeye-ia/conjunto_v4.py`: la calibración por temperatura y el promedio de probabilidades.
- `cropeye-ia/resultados/v4/latencia_cpu.json`: el costo medido sin tarjeta gráfica.
