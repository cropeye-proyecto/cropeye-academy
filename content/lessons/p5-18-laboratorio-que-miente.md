# La versión 1: cuando el laboratorio miente

Esta parte cuenta la historia del modelo de CropEye, no su estado final. La Parte 3 explicó cómo funciona el sistema que hoy está en producción; aquí interesa el camino, porque casi todo lo que el equipo sabe sobre su propio modelo lo aprendió equivocándose. Una versión que parecía terminada, una que se descartó teniendo el mejor número, una prueba contaminada sin que nadie lo advirtiera a tiempo y un cambio de estrategia que llegó después de aceptar que la anterior no alcanzaba.

Empezamos por el principio, porque la primera versión contiene la lección más incómoda y más útil del proyecto.

:::objetivos
- reconstruir cómo se construyó y se midió la primera versión del modelo;
- explicar por qué una exactitud alta en laboratorio no anticipa el desempeño en un huerto;
- distinguir el modelo del arnés con el que se lo mide, y mostrar por qué el segundo puede cambiar el veredicto;
- justificar por qué una misma versión puede reportar cifras distintas sin que ninguna esté mal calculada.
:::

## Una cifra que parecía definitiva

La primera versión del modelo se construyó sobre MobileNetV2, una red convolucional liviana, entrenada con trece categorías de enfermedades y hoja sana de tomate y papa. El entrenamiento se hizo en dos tramos: diez épocas con la base congelada, para que la cabeza nueva se adaptara sin destruir lo que la red ya sabía ver, y cinco épocas de ajuste fino sobre el conjunto completo.

El resultado en validación fue 0,94 de exactitud. Sobre el conjunto de prueba de PlantVillage, el criterio de aceptación del proyecto —CP-09— quedó cumplido con 0,950 de exactitud y 0,941 de F1 macro. Alrededor del modelo ya existía lo demás: el filtro que rechaza una foto que no es una hoja, la generación del mapa de calor, las pruebas de la API y la respuesta medida con peticiones reales, entre 171 y 905 milisegundos según si la tarjeta gráfica estaba caliente.

Todo indicaba que la fase estaba cerrada. Y lo estaba, respecto de la pregunta que se había hecho. El problema es que esa pregunta no era la que importaba.

## El terreno cobra la factura

PlantVillage es un conjunto de laboratorio: una hoja arrancada, sobre un fondo uniforme, con luz pareja y sin nada alrededor. Las fotos de entrenamiento y las de prueba comparten esas condiciones, así que medir sobre ellas responde cuánto aprendió el modelo del conjunto, no cuánto sirve en un huerto.

La primera evaluación con fotografías reales se hizo sobre PlantDoc, un conjunto de imágenes tomadas en condiciones menos controladas. El resultado fue 0,235 de exactitud y 0,161 de F1 macro. La caída no venía de un archivo mal cargado ni de un error de implementación: venía de que el mundo del huerto tiene sombras, otras hojas, tierra, mallas, reflejos y encuadres imperfectos, y el modelo había aprendido los atajos del laboratorio, empezando por el fondo limpio.

## Tres mediciones del mismo archivo

La prueba siguiente fue más incómoda, porque ni siquiera coincidió con la anterior. Sobre el conjunto de campo del proyecto, sin normalizar la orientación de la foto ni recortar el centro, v1 midió 0,149 de exactitud y 0,110 de F1. Con el mismo conjunto y el protocolo que después adoptaría la versión 4 —leer la orientación desde el EXIF y recortar el centro antes de predecir—, el F1 quedó en 0,121.

![El mismo archivo de pesos medido de cuatro maneras](assets/diagramas/p5-mediciones-del-mismo-modelo.svg)

```text
v1   PlantVillage                   exactitud 0.950   F1 0.941
v1   PlantDoc, primera medición     exactitud 0.235   F1 0.161
v1   campo, sin EXIF ni recorte     exactitud 0.149   F1 0.110
v1   campo, protocolo de v4         F1 0.121
```

Las cuatro filas describen el mismo conjunto de pesos. Lo que cambia es la pregunta: sobre qué imágenes, con qué transformaciones previas y con qué promedio se mide. La diferencia entre 0,110 y 0,121 es pequeña en apariencia, pero basta para que dos versiones se ordenen distinto si cada una se midió con un procedimiento diferente.

:::warning
Una cifra de exactitud sin decir con qué fotos y con qué transformaciones se obtuvo no significa nada. Si al comparar dos versiones del modelo no puedes afirmar que se midieron igual, no tienes una comparación: tienes dos anécdotas con formato de tabla.
:::

## El modelo y el arnés son dos cosas

Conviene separar dos objetos que suelen confundirse. El modelo es el archivo de pesos. El arnés es todo lo que se ejecuta antes de llegar a él: cómo se abre la imagen, cómo se corrige su orientación, cuánto se recorta, en qué tamaño se redimensiona y cómo se combinan las salidas cuando hay varias.

Un arnés inestable produce tres efectos, todos vistos en el proyecto. Primero, vuelve incomparables las versiones entre sí. Segundo, esconde mejoras: parte de lo que después se atribuyó a más datos pudo venir de predecir sobre imágenes mejor preparadas. Tercero, y el más peligroso, permite elegir el número que conviene mostrando el procedimiento que lo produce.

La respuesta del proyecto fue fijar el protocolo antes de comparar: las mismas transformaciones para todas las versiones, aplicadas sobre conjuntos identificados, con el conjunto limpio separado del amplio. Desde entonces la evaluación dejó de ser un trámite al final de cada versión y pasó a ser parte del diseño.

## Lo que se hizo con el diagnóstico

La reacción no fue entrenar más épocas sobre los mismos datos, porque el problema no era de capacidad. Fue cambiar los datos y las barreras del sistema.

Se incorporaron conjuntos de fotos de campo de distintas procedencias, con un registro de origen y licencia por imagen, y una preparación que descarta duplicados antes de repartir. Se agregó un filtro previo que rechaza lo que no es hoja de un cultivo conocido, y más adelante un control de calidad para descartar capturas de pantallas, documentos y códigos QR. Se incorporó calibración de probabilidades, para que un 0,70 del modelo signifique aproximadamente lo que un 0,70 debería significar.

Ninguna de esas piezas es espectacular por separado. Juntas convierten un clasificador de laboratorio en un sistema que puede negarse a responder, que es la única forma honesta de funcionar con fotos impredecibles.

:::note
Una versión del modelo puede cambiar sin que el resto del sistema lo note. Mientras respete el contrato de la respuesta, el equipo puede reemplazar los pesos, el conjunto de modelos o incluso el vocabulario de clases sin tocar la App ni el Backend. Esa separación es la que permite que esta historia siga teniendo capítulos.
:::

:::autoevaluacion
? ¿Por qué el 0,950 de PlantVillage no era una buena noticia?
= Porque PlantVillage son fotos de laboratorio parecidas a las de entrenamiento; la cifra describía el ajuste al conjunto, no el desempeño en un huerto, donde el mismo modelo cayó a 0,149 de exactitud. → #el-terreno-cobra-la-factura
? ¿Qué diferencia hay entre el modelo y el arnés de evaluación?
= El modelo es el archivo de pesos; el arnés es todo lo que se ejecuta antes de predecir: orientación desde el EXIF, recorte, redimensionado y combinación de salidas. Cambiar el arnés cambia la cifra sin cambiar el modelo. → #el-modelo-y-el-arnes-son-dos-cosas
? ¿Cómo se explica que el mismo archivo dé 0,110 y 0,121 de F1 en campo?
= Porque las mediciones se hicieron con protocolos distintos: una sin normalizar la orientación ni recortar el centro, otra con el protocolo posterior de la versión 4. La diferencia mide el procedimiento, no el aprendizaje. → #tres-mediciones-del-mismo-archivo
? ¿Qué se agregó al sistema tras reconocer el fracaso en campo?
= Conjuntos de fotos de campo con registro de origen y licencia, descarte de duplicados, un filtro que rechaza lo que no es hoja, control de capturas no fotográficas y calibración de probabilidades. → #lo-que-se-hizo-con-el-diagnostico
:::

:::comision
? Ustedes reportaron 0,95 de exactitud en PlantVillage y 0,15 en campo. ¿Cuál de los dos números es el real?
Los dos, y por eso el segundo es el que usamos para decidir. Son el mismo modelo evaluado con distribuciones de imágenes distintas: el 0,95 corresponde a fotos de laboratorio, con la hoja sola y fondo uniforme, y el 0,15 a fotos de campo, que es donde el producto se usa. La diferencia no fue un error de cálculo sino un hallazgo del proyecto: el modelo había aprendido atajos del laboratorio. A partir de ahí fijamos un protocolo de evaluación único, incorporamos conjuntos de campo con procedencia registrada y agregamos barreras para que el sistema pueda no responder cuando no está seguro.
! Elegir uno de los dos números y presentarlo como "la precisión del sistema".
:::

## Para profundizar

- `cropeye-ia/REPORTE_NOCHE.md`: el reporte de la primera entrega, con las fases y las cifras originales.
- `cropeye-ia/REPORTE_V2.md`: el informe que pone en la misma tabla las mediciones de laboratorio y de campo.
- `cropeye-ia/evaluar_v4.py`: el protocolo de evaluación que fijó las transformaciones y el criterio de rechazo.
