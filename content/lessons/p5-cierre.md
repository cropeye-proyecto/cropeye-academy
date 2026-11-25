# Cierre: preguntas de la comisión

Esta parte contó la historia del modelo: cuatro versiones, dos criterios de aceptación, una prueba contaminada y una deuda que sigue abierta. Es la parte que más se pregunta en una defensa, porque obliga a reconocer errores sin restarle mérito al resultado. Responde estas preguntas en voz alta, con las cifras a mano y sin elegir solo las favorables.

:::comision
? La primera versión acertaba casi siempre en laboratorio y muy poco en campo. ¿Fue un error del modelo o de la medición?
Fue un hallazgo del proyecto, y las dos cosas a la vez. El modelo estaba bien implementado: el problema fue haberlo entrenado y evaluado con un conjunto de laboratorio, donde la hoja aparece sola sobre fondo uniforme. Con fotos de campo su exactitud cayó a 0,149, y la misma versión midió 0,235 en PlantDoc y 0,121 de F1 con el protocolo posterior, siempre sobre imágenes distintas. Eso nos enseñó a separar dos objetos: el modelo y el arnés con el que se mide. Desde ahí fijamos las transformaciones antes de comparar, evaluamos con fotos de campo que el modelo nunca vio y elegimos métricas por clase en lugar de exactitud.
! Responder que el modelo "estaba mal entrenado" y omitir que la métrica fue la que falló primero.
:::

:::comision
? ¿Cómo decidieron qué versión del modelo se publicaba?
Con un criterio escrito antes de entrenar: gana la versión con mejor F1 macro sobre la prueba de campo, siempre que mantenga un piso de 0,90 de F1 en PlantVillage. La primera condición evita elegir por laboratorio; la segunda evita el error inverso, que una versión se especialice tanto en campo que olvide lo aprendido y deje de reconocer enfermedades que ya conocía. Al escribirla antes de ver resultados, la decisión deja de ser negociable caso por caso, y eso es exactamente lo que la hace útil.
! Decir que se eligió "la que daba mejores resultados" sin especificar la métrica, el conjunto y el umbral.
:::

:::comision
? La versión 3 tenía la mejor exactitud de campo del proyecto. ¿Por qué no es la versión en uso?
Porque la exactitud no era el criterio. La versión 3 llegó a 0,708 de exactitud en campo, pero su F1 bajó a 0,426 y su F1 de laboratorio a 0,596, así que no cumplía la segunda condición. El patrón está identificado: Septoria concentra cerca de un tercio del conjunto de campo y el modelo aprendió a apostar por ella y por hoja sana, reconociendo cero de veintiséis casos de tizón temprano y cero de veinte de mosaico. Acertar mucho donde ya era fácil no es servir; el criterio se cumplió, la versión se descartó y el número quedó registrado como evidencia.
! Presentar el descarte como un problema del conjunto de prueba en lugar de un colapso por clase mayoritaria.
:::

:::comision
? Encontraron una fuga de datos en su propia evaluación. ¿Cuánto infló el resultado?
La fuga existió: la versión 2 se entrenó con una parte de PlantDoc y la prueba de campo volvió a incluir imágenes de ese mismo conjunto, porque la partición se hizo por carpeta y no por origen. Cuánto influyó, no lo sabemos: el informe de esa noche lo advirtió y se decidió no remedir, así que el 0,498 quedó sin corrección posible. Lo que sí hicimos fue cerrarla estructuralmente en la versión 4: registro de procedencia y licencia por foto, descarte de duplicados por huella perceptual dHash entre entrenamiento y prueba, y un conjunto externo limpio de setenta y seis imágenes donde medimos 0,710 frente a 0,152 de la versión 1. Un número sin magnitud de sesgo no sirve para comparar, y por eso lo tratamos como deuda declarada.
! Afirmar que la fuga "no afectó el resultado" sin haberla medido.
:::

:::comision
? ¿Por qué combinar tres modelos en lugar de entrenar uno mejor?
Porque un único modelo convolucional entrenado con los datos ampliados se quedó en 0,720 de F1 en campo y 0,827 en PlantVillage, por debajo del piso de 0,90. Tres modelos de base ya entrenados con millones de imágenes, con solo una cabeza nueva encima, superaron ese techo sin ajustar sus capas internas: 0,871, 0,845 y 0,867. Afinando los últimos bloques y promediando probabilidades calibradas llegamos a 0,908 y 0,945, con mejor rechazo de imágenes que no son hojas. El costo está declarado: 89,2 milisegundos con tarjeta gráfica, alrededor de 1.550 sin ella, tres juegos de pesos y dos entornos de Python. No es una mejora gratuita; es un intercambio que la métrica de campo justifica.
! Defender el ensemble solo por su exactitud y omitir el costo operativo.
:::

:::comision
? Si mañana otro equipo recibe el proyecto, ¿puede reproducir el modelo y su métrica?
Hoy no, y conviene decirlo primero. Los pesos no están en el repositorio: la carpeta está ignorada y no existe en un clon nuevo. El registro de dependencias de la versión 4 apunta a ruedas locales de una máquina concreta, el archivo general de dependencias no declara las bibliotecas de aprendizaje profundo que el código importa, los modelos de partida se leen desde una ruta fija fuera del repositorio y no hay exportación a un formato portable. La métrica está documentada y sus conjuntos también; lo que falta es el camino desde un clon vacío hasta una predicción idéntica. Ese es el trabajo pendiente más importante del componente de IA.
! Responder que el código está en GitHub y por lo tanto es reproducible.
:::
