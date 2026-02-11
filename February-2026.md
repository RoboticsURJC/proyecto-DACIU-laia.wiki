## Etiquetas del dataset
He seguido estudiando los valores de las etiquetas del dataset, ya que no me terminaba de cuadrar la última valoración hecha. Para ello principalmente he creado unas imágenes que destacan los valores extraños en imágenes de prueba para que se pueda observar a ojo a que parte pertenece e intentar encontrar un sentido definitivo a cada una. Estos son algunos de los ejemplos de las imágenes creadas:



(img)



Se pueden observar muchos bordes de imagen resaltados, además de bordes de rocas u otras formaciones etiquetadas. También destacan zonas más claras ya sea por la luz o por protuberancias en el suelo. Aún así los valores 20, 21, 22 no quedan claros en el etiquetado, y al componer un porcentaje tan pequeño de los píxeles es mejor obviarlos que asumir erróneamente.






## Comparación de algoritmos
Previamente el código solo cogía imágenes que tuvieran las cuatro clases para hacer un "balanceo" de ellas antes del aprendizaje. Sin embargo, esto causa que el modelo se entrene con muy pocas imágenes lo que afecta al resultado final del modelo. Por lo tanto, he modificado el algoritmo para que en vez de coger píxeles de imágenes en las que las 4 clases estén presentes, maximice el total de píxeles que puede coger por clase. De esta manera cuando llega al límite de una clase sigue en las siguientes imágenes solo cogiendo de las clases faltantes. De esta forma se permite entrenar con muchas más imágenes mientras se mantiene el balanceado de clases para el aprendizaje.

Una vez ajustado como se cogen los datos, he hecho diversas pruebas con diferentes máximos de píxeles para comparar algoritmos y analizar los resultados. 


![alt](https://github.com/RoboticsURJC/proyecto-DACIU-laia/blob/main/img/comparacion_alg.png)


Viendo estos resultados se ve que Random Forest es el algoritmo con mejores resultados en los 4 casos probados. Esto cuadra con nuestro modelo ya que tanto RF como grandient Boosting (con segundos y terceros mejores resultados) son ambos algoritmos basados en árboles que funcionan bien con un dataset mediano. En el modelo comparamos píxeles y no imágenes completas por lo que trabajar con árboles que dividen recursivamente el espacio y funcionan con umbrales nos da un mejor resultado.  Además, nuestro dataset tienen un ruido notable ya que las imágenes pueden estar afectadas por luz y sombra, viento, polvo, ... RF es robusto contra el ruido, mientras que GB es mucho más sensible, y por ello funciona mejor.

Otro aspecto a resaltar y analizar de los datos es que el algoritmo de Neural Network funciona destacablemente mejor a medida que aumentamos la cantidad de datos usados en el aprendizaje. Esto se debe principalmente a que NN da mejores resultados con datasets grandes. Incluso con menos datos da buenos resultados porque nuestros datos son estructurados.

Finalmente, es notable que el algoritmo de Naive Bayes es el que da peores resultados en todas las pruebas. Esto se puede deber a que Naive Bayes funciona ante la suposición de que todas las características son independientes entre sí. Aunque se trabaja con píxeles independientes, el entorno de un pixel es importante para su contexto por lo que despojarlo de ello va a producir peores resultados.
