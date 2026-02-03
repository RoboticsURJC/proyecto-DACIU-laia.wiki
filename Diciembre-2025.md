### Lecturas
[Mars Photo Reveals the Red Planet in “True Color” from Orbit for the First Time—and It’s Not All Red](https://dailygalaxy.com/2025/12/mars-photo-reveals-red-planet-true-color-from-orbit/)
* Mineral diversity of Mars &#8594; ancient volcanic activity , hydrated minerals, recurring dust storms. 
* Basaltic sands, sulfate deposits, iron-rich clays.
* Dark grey and blackish areas &#8594; weathered lava flows and volcanic plains.
* Yellow and pale green &#8594; formed in the presence of water.



### Estudio geográfico
He estado leyendo y estudiando sobre los aspectos a prestar atención/ tener en cuenta en la geografía de una zona, y la información potencial que podría proporcionarnos. Entre lo más destacado está:
* Distancia entre la que se encuentran los cristales/sedimentos que puede tener la roca.
* Forma del conjunto.
* Evidencia de existencia pasada de agua.
* Redondez del sedimento.
* Múltiples ángulos en la flexión transversal &#8594; indicación de que la dirección del viento o el agua que pasaba por esa zona ha cambiado a lo largo del tiempo.
* Detección de rocas provenientes de meteoritos.
* Tamaño del grano.
* Dimensiones (de forma independiente y en contraste con su ambiente).
Además, se debe tener en cuenta al analizar cualquiera de las anteriores cuestiones el ángulo de la luz solar y la variación del nivel de polvo de la zona en el momento de la fotografía.




### Dataset
He estudiado el dataset más a fondo, para comprobar que me sirve para el estudio y algoritmos posteriores. En este estudio se han comprobado la organización de las carpetas dentro del dataset para luego decidir por qué parte empezar. 

La organizción de las carpetas es la siguiente:
1. MSL &#8594; Mars Science Laboratory (Curiosity)
   * mcam (a color)
      * images
      * labels
         * train (img en negro)
   * ncam
      * images
         * edr (blanco y negro)
         * mxy (imágenes en negro)
         * rng-30m (imágenes en negro)
      * labels
         * test
            * min1
            * min2
            * min3
      * train
2. MER &#8594; Mars Exploration Rovers (Spirit and Opportunity) (con prefix 1: op y prefix 2: sp para identificación de cada uno)
   * images (blanco y negro)
      * eff
      * test
   * labels
      * test
         * min1
         * min2
         * min3
         * raw
      * train (con indicadores para indicar cuánto de acuerdo estaban los siferentes investigadores que pusieron las etiquetas)
3. M2020 &#8594; Mars 2020 Rover (Perseverance)
   * images
      * HAFIQ (blanco y negro) &#8594; carpeta creada antes de que se estableciera un sistema de nombramiento de imágenes.
      * mcam (color)
      * ncam (color)
   * labels
      * M2020-GEO
         * mcam
         * ncam
      * NAV (solo incluye datos de la NavCam)


**Especificaciones:**
* mcam se refiere a la MastCam. Eata cámara tiene color, zoom y uns distancia focal variada.
* ncam se refiere a la NavCam. Esta cámara coge un foco más amplio por lo que centra menos en los detalles y más en la zona general. Toma imágenes en blanco y negro. Cámara estéreo.
* Píxeles que se encuentran a distancias de +30m &#8594; masked.
* Labels &#8594; se abren en blanco y negro pero es posible añasdirles color.



### Preguntas proceso y a investigar
* Estudiando las imágenes se ha observado que en muchas aparece alguna parte del róver (ruedas, mástiles, otra cámara), o la sombra del rover (afecta a la colorimetría de los píxeles de esa zona). Se queda como opción añadirlo como una nueva clase que se pueda identificar.
* En las investigaciones del Perseverance se ha indicado en diversos trabajos la posibilidad de que algunas formaciones indiquen biofirmas (a desarrollar).