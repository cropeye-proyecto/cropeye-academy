# La fuga de PlantDoc: la prueba ya estaba en el entrenamiento

Hay un error de evaluación que no se ve en el código, no produce ninguna excepción y hace que una métrica sea falsa sin que nadie haya manipulado nada. Se llama fuga de datos, y en CropEye ocurrió una vez, quedó registrada y se cerró recién en la versión 4.

Esta lección la cuenta con detalle porque es el tipo de defecto que una comisión técnica puede encontrar en cualquier proyecto de aprendizaje automático, incluido el suyo.

:::objetivos
- explicar qué es una fuga de datos entre entrenamiento y prueba, y cómo se produce;
- reconstruir cómo la misma colección de imágenes entró en los dos lados de la medición;
- argumentar por qué una métrica sabida inflada sigue siendo un problema mientras no se sepa cuánto lo está;
- describir un protocolo que impide la fuga verificando contenido y no rutas de archivo.
:::

## Cómo entra PlantDoc en el proyecto

PlantDoc es un conjunto público de fotos de hojas con lesiones, tomadas en condiciones mucho menos controladas que las de PlantVillage. Para un proyecto que acababa de descubrir que el laboratorio no representaba el huerto, era exactamente lo que faltaba: imágenes difíciles, con fondo, con sombras, con lesiones reales.

Cuando se trabajó la versión 2, PlantDoc entró al entrenamiento. El objetivo era mejorar la capacidad del modelo de reconocer lesiones en fotos imperfectas, y el resultado se midió sobre un conjunto de campo construido aparte, con imágenes de ese mismo origen y de otros cinco conjuntos descargados de repositorios públicos.

## Una partición que miró la carpeta y no el origen

La preparación del conjunto de campo tomó los archivos disponibles y los repartió en tres bloques: entrenamiento, validación y prueba, en proporción setenta, diez y veinte. La partición se hizo por carpeta de origen, que es la forma habitual y normalmente correcta.

El problema fue que una misma colección participó de dos momentos. PlantDoc aportó imágenes al entrenamiento del modelo; después, al preparar el conjunto de campo, esas imágenes volvieron a aparecer y una parte de ellas terminó en el bloque de prueba. La partición fue impecable por carpeta y equivocada por origen: el mismo material alimentó los dos lados de la medición.

![El mismo material en el entrenamiento y en la prueba](assets/diagramas/p5-fuga-plantdoc.svg)

El resultado fue un F1 de campo de 0,498 para la versión 2, que mezclaba dos capacidades distintas: reconocer una enfermedad nueva y reconocer una foto ya vista.

## Un número que se sabe alto y no cuánto

El informe de esa noche dejó la advertencia escrita en términos explícitos: la cifra de la versión 2 está inflada porque el modelo se entrenó con una parte de PlantDoc y la prueba de campo incluye una parte de ese mismo conjunto; se propuso medir el desempeño excluyendo esas fotos y se decidió omitirlo, y las otras dos versiones no tenían esa ventaja.

Ahí hay dos hechos separados que conviene no confundir. El primero es la fuga: existió. El segundo es su tamaño: cuántas imágenes de la prueba estaban también en el entrenamiento no se midió, y por eso el 0,498 quedó sin corrección posible. Se sabe que está alto; no se sabe cuánto.

Esa diferencia importa más de lo que parece. Una cifra con un sesgo conocido y acotado se puede usar con una nota al pie. Una cifra con un sesgo de magnitud desconocida no sirve ni para comparar versiones ni para prometer nada, porque no hay forma de saber si la ventaja de una versión sobre otra viene del modelo o de la fuga.

## La decisión de no remedir

La decisión de omitir la remedición se puede discutir, y conviene discutirla, porque fue una decisión de alcance, no un hallazgo. Lo que sí hizo el proyecto fue dejarla registrada en el informe y en el mensaje con el que se cerró esa noche de trabajo.

Ese registro tiene un valor concreto: evita que el número se convierta en creencia. Un error documentado es deuda técnica; un error silencioso es una creencia compartida, y las creencias sobreviven a las personas que las originaron. Cuando más adelante se compararon versiones, el 0,498 apareció siempre con su advertencia.

## Cerrar una fuga por contenido, no por ruta

La versión 4 atacó la causa en lugar del síntoma. El protocolo nuevo tiene tres piezas que funcionan juntas.

La primera es un registro de procedencia: cada foto del conjunto lleva su origen y su licencia en un archivo aparte, de modo que se puede auditar de dónde vino cada imagen sin abrir la imagen.

La segunda es el descarte de duplicados por huella perceptual. Antes de repartir, el sistema calcula una firma visual de cada imagen —dHash, una huella que tolera cambios de tamaño y compresión— y elimina toda foto de prueba cuya firma coincida con alguna de entrenamiento, venga de donde venga. Comparar huellas resuelve lo que comparar nombres de carpeta nunca resolvió: la misma foto puede estar recortada, rotada o guardada con otro nombre.

La tercera es un conjunto externo limpio. Las fotos de PlantDoc que sobrevivieron al filtro formaron un conjunto de setenta y seis imágenes, separado de todo lo usado para entrenar. Sobre ese conjunto, la versión 1 mide 0,250 de exactitud y 0,152 de F1, y la versión 4 reporta 0,710 de F1. La diferencia entre esos dos números, medidos sobre las mismas setenta y seis fotos, es la medida más honesta de lo que cambió el modelo en dos versiones.

## Lo que cuesta medir bien

Un conjunto limpio de setenta y seis fotos tiene mucha varianza: cada imagen mueve alrededor de un punto porcentual. El protocolo de la versión 4 convive con esa incomodidad en lugar de esconderla detrás de un conjunto grande contaminado, y reporta los dos números con propósitos distintos: el conjunto amplio para comparar versiones entre sí, el limpio para saber si el modelo generaliza fuera de su dominio.

Medir bien también cuesta tiempo de ingeniería. El filtro de huellas, el registro de procedencia y la separación explícita entre conjuntos son trabajo que no produce ninguna mejora visible. Su rendimiento se mide al revés: cuando alguien pregunta si el número es real, la respuesta es un archivo que se puede abrir.

:::warning
Dos carpetas distintas no garantizan dos conjuntos distintos. Si tu conjunto de prueba y tu conjunto de entrenamiento provienen de la misma fuente, de la misma sesión de fotos o del mismo repositorio descargado dos veces, tienes fuga aunque el código esté bien escrito. Verifica por contenido, con una huella, antes de creer cualquier métrica.
:::

:::autoevaluacion
? ¿Qué es una fuga de datos entre entrenamiento y prueba?
= Es usar, para evaluar, imágenes que ya se usaron para entrenar. No requiere manipulación ni produce errores: solo hace que la métrica mida memoria en lugar de aprendizaje. → #una-particion-que-miro-la-carpeta-y-no-el-origen
? ¿Por qué la partición por carpeta fue insuficiente?
= Porque la carpeta indica dónde está la imagen, no de dónde viene. PlantDoc aportó imágenes al entrenamiento y las mismas imágenes volvieron a aparecer al preparar el conjunto de campo, así que el mismo material quedó en los dos lados. → #una-particion-que-miro-la-carpeta-y-no-el-origen
? ¿Por qué una métrica sabidamente inflada sigue siendo un problema?
= Porque se desconoce cuánto está inflada. Sin magnitud no sirve para comparar versiones: no se puede saber si la ventaja viene del modelo o de la fuga. → #un-numero-que-se-sabe-alto-y-no-cuanto
? ¿Cómo impide la versión 4 que la fuga vuelva a ocurrir?
= Con registro de procedencia por foto, descarte de duplicados por huella perceptual dHash entre entrenamiento y prueba, y un conjunto externo limpio de setenta y seis imágenes para verificar generalización. → #cerrar-una-fuga-por-contenido-no-por-ruta
:::

:::comision
? ¿Por qué deberíamos confiar en el 0,908 de la versión 4 si antes publicaron un número inflado?
Porque la fuga quedó identificada, documentada y cerrada estructuralmente. La versión 2 se entrenó con una parte de PlantDoc y la prueba de campo volvió a incluir imágenes de ese conjunto; el informe lo dejó escrito, aunque no se midió cuánto influyó. El protocolo de la versión 4 verifica la separación por contenido: cada foto tiene procedencia y licencia registradas, se descartan duplicados comparando huellas perceptuales entre entrenamiento y prueba, y las fotos de PlantDoc que sobreviven al filtro forman un conjunto externo limpio de setenta y seis imágenes, donde medimos 0,710. Además reportamos varios conjuntos, no uno, precisamente para que la cifra se pueda auditar.
! Presentar el 0,908 sin mencionar la fuga anterior y cómo se cerró.
:::

## Para profundizar

- `cropeye-ia/REPORTE_V2.md`: la advertencia original sobre la cifra inflada de la versión 2.
- `cropeye-ia/preparar_v4.py`: la partición, el descarte de duplicados y el registro de procedencia.
- `cropeye-ia/resultados/v4/campo_v4_resumen.json`: el tamaño de cada conjunto del protocolo nuevo.
