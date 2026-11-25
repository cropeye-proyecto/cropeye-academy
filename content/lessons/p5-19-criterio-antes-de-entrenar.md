# La versión 3: el criterio que se escribe antes

La primera versión enseñó que el laboratorio miente. La segunda lección de esta historia es más sutil y más difícil de aceptar: mejorar no es suficiente. Entre la versión 2 y la versión 3, el proyecto aprendió que el criterio con el que se acepta un modelo tiene que existir antes de que el modelo exista, y que un criterio de progreso no sirve como criterio de aceptación.

:::objetivos
- explicar por qué un criterio de aceptación debe declararse antes de entrenar;
- distinguir un umbral de progreso de un umbral de suficiencia y describir el error que produce confundirlos;
- leer la brecha entre exactitud y F1 como un síntoma de desbalance de clases;
- explicar por qué se descartó una versión con la mejor exactitud de campo del proyecto.
:::

## Un criterio escrito antes de entrenar

El proyecto venía de una lección aprendida a golpes: si se elige la versión después de mirar los resultados, siempre hay una excusa disponible. Cualquier número puede parecer bueno si se lo compara con el que conviene, y cualquier caída puede explicarse por el conjunto, por el clima o por una clase rara.

Para la noche de trabajo que produjo las versiones 2 y 3, el equipo escribió el criterio antes de empezar. La regla quedó así: gana el mejor F1 sobre la prueba de campo, siempre que en PlantVillage el modelo se mantenga por encima de 0,90.

Esa frase tiene dos mitades y cada una cubre un modo distinto de fracasar. La primera evita elegir por laboratorio, que es el error de la versión 1. La segunda evita el error opuesto: un modelo que abandona el dominio de laboratorio gana en campo y pierde la capacidad de reconocer lo que ya sabía, lo que en la práctica significa un sistema que acierta en el huerto pero deja de servir como referencia.

## Las dos mitades de la regla

El F1 macro como métrica principal, y no la exactitud, ya era una decisión de fondo. La exactitud premia acertar en las clases frecuentes; el F1 macro promedia el desempeño por clase, de modo que equivocarse siempre en una enfermedad poco representada castiga tanto como equivocarse mucho en la más común.

La segunda mitad, el piso de 0,90 en PlantVillage, funcionaba como red de seguridad. No medía utilidad: medía que el modelo no hubiera olvidado lo aprendido. Un modelo que se especializa demasiado en fotos de campo puede volverse ciego a las enfermedades que solo aparecen en los conjuntos de laboratorio, y esa ceguera se descubre tarde, cuando ya está en producción.

![Dos condiciones y un solo veredicto](assets/diagramas/p5-criterio-aceptacion.svg)

## Qué hizo la versión 3

La versión 3 se entrenó con dieciocho épocas, en dos tramos de nueve, y con una formulación nueva de los datos de campo. Su exactitud en campo fue 0,708, la más alta que el proyecto había medido hasta entonces. Cualquier lectura apurada habría cerrado ahí.

```text
criterio              v2        v3
F1 en campo           0.498     0.426
F1 en PlantVillage    0.908     0.596
cumple la regla       sí        no
```

La segunda columna arruina la primera impresión. La versión 3 acierta más y clasifica peor: su F1 cayó a 0,426 y su F1 de laboratorio se derrumbó a 0,596. Con esa combinación, la regla escrita antes de entrenar la descartaba sin discusión.

## Exactitud alta, F1 bajo

La brecha entre una métrica y la otra no es un misterio estadístico; tiene una causa concreta en la distribución de las fotos. Septoria concentra cerca de un tercio del conjunto de campo. Un modelo que aprende a responder Septoria o hoja sana con frecuencia acierta mucho y falla justo donde el sistema tiene que ser útil.

Los números del reporte son elocuentes: la versión 3 reconoció cero de veintiséis casos de tizón temprano del tomate y cero de veinte casos de mosaico. Es decir, acertaba en las clases grandes y era ciega en las que motivan el producto. Una exactitud alta con F1 bajo describe exactamente eso: un modelo que apuesta a lo frecuente.

## El listón que se cumplió sin servir

Había además una condición de avance por fases: una versión nueva debía superar a la anterior por más de diez puntos de F1. La versión 3 superó a la versión 1 por más de treinta. Es decir, cumplió el listón de progreso con holgura y se descartó igual, porque el listón que decidía no era el de mejora sino el de suficiencia.

Conviene detenerse en esa distinción porque se repite en cualquier proyecto con entregas parciales. Un umbral de progreso responde «¿voy mejor?»; un umbral de aceptación responde «¿esto sirve?». El primero protege el ánimo del equipo; el segundo protege al usuario. Solo el segundo decide qué se publica, y un proyecto que confunde ambos produce versiones nuevas que no cambian nada.

:::note
Un criterio de aceptación útil tiene tres propiedades: se escribe antes de ver el resultado, combina al menos una métrica de utilidad con una de no regresión, y produce un veredicto binario. Si al aplicarlo siempre se puede agregar una excepción, no es un criterio: es una intención.
:::

## Lo que deja una versión descartada

Se mantuvo la versión 2 como versión en uso. La versión 3 no se borró: quedó como evidencia de un modo de fallar, con sus números y su diagnóstico de colapso por clase mayoritaria.

Ese material tuvo dos usos posteriores. El primero, obvio: no repetir el camino. El segundo, menos evidente: cuando más adelante se evaluó el conjunto de tres modelos, el patrón de colapso por clase frecuente sirvió como prueba de que el promedio de modelos no solo sube el número, sino que cambia la forma del error.

:::warning
Si tu criterio de aceptación incluye una métrica de utilidad pero no una de no regresión, puedes publicar un modelo que mejora en campo y destruye una capacidad que ya tenías. Escribe las dos condiciones y ordénalas por prioridad antes de mirar ningún resultado.
:::

:::autoevaluacion
? ¿Por qué el criterio de aceptación se escribió antes de entrenar?
= Para evitar elegir la versión después de ver los resultados, que permite justificar cualquier número con una excusa. Escrito antes, el criterio produce un veredicto binario que no se puede acomodar. → #un-criterio-escrito-antes-de-entrenar
? ¿Qué error evita el piso de 0,90 en PlantVillage?
= Evita el error inverso al de la versión 1: un modelo que se especializa tanto en fotos de campo que olvida lo aprendido en laboratorio y deja de reconocer enfermedades que solo aparecen ahí. → #las-dos-mitades-de-la-regla
? ¿Cómo puede un modelo acertar más y clasificar peor que otro?
= Porque la exactitud premia las clases frecuentes. La versión 3 aprendió a responder Septoria y hoja sana, y reconoció cero de veintiséis casos de tizón temprano y cero de veinte de mosaico; su F1 cayó aunque su exactitud subiera. → #exactitud-alta-f1-bajo
? ¿Qué diferencia hay entre un umbral de progreso y uno de aceptación?
= El de progreso responde si la versión nueva es mejor que la anterior; el de aceptación responde si la versión nueva sirve. La versión 3 superó el primero por más de treinta puntos y no cumplió el segundo. → #el-liston-que-se-cumplio-sin-servir
:::

:::comision
? Su versión 3 tenía la mejor exactitud de campo del proyecto. ¿Por qué no la usaron?
Porque el criterio que habíamos escrito antes de entrenarla exigía el mejor F1 de campo y mantener el piso de 0,90 en PlantVillage. La versión 3 alcanzó 0,708 de exactitud, pero su F1 fue 0,426 y su F1 de laboratorio cayó a 0,596, así que no cumplía la segunda condición. El motivo del colapso está identificado: Septoria concentra cerca de un tercio del conjunto de campo y el modelo aprendió a apostar por ella y por hoja sana, reconociendo cero casos de tizón temprano y cero de mosaico. Una exactitud alta con F1 bajo es un modelo que acierta donde ya era fácil. Elegir la métrica y el umbral antes de mirar los resultados es lo que nos permitió descartarla sin discusión.
! Explicar el descarte como una decisión de última hora o como un problema del conjunto de prueba.
:::

## Para profundizar

- `cropeye-ia/REPORTE_V2.md`: el informe de la noche de trabajo, con las dos versiones y el veredicto.
- `cropeye-ia/entrenar_campo.py`: el entrenamiento que produjo la versión 3.
- `cropeye-ia/evaluar_campo.py`: el cálculo de exactitud y F1 por clase que reveló el colapso.
