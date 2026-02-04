## Lecturas
[Deep Learning Based Mars Terrain Classification with Edge Detection for Planetary Rovers](https://ieeexplore.ieee.org/abstract/document/11170510)
* Dataset: NASA’s Mars Science Laboratory (MSL) Curiosity rover y proyecto AI4Mars.
* Utiliza timestamps en días marcianos.
* 10 clases: Large Rock, Ridge, Bedrock, Drill Hole, Ground, Outcrop, Sand, Sky, Trace and Wheels.
* Modelo: COnvolutional Neural Network.
* Comparación de VGG19, MobileNet, DenseNet y InceptionV3.
* Mayor exactitud con DenseNet &#8594; capas densamente conectadas, se mejora la reutilización de características y el flujo de gradientes, reduciendo el riesgo de desaparición de gradientes. 
* Utiliza métodos de detección de bordes (Canny, Sobel, Laplaciana y wavelet).


[Improved Mars Terrain Segmentation in Terms of Style Transfer and Network Architecture](https://link.springer.com/article/10.1007/s42405-023-00702-4#Sec25)
* Dataset: imágenes oficiales de la NASA del Perseverance y el Curiosity.
* Clases: hace una diferenciación entre  thing-class (e.g., big rock, bedrock, rover) y stuff-class (e.g., soil, sand, rock region...). Thing-class se centra en las características del contorno, mientras que el staff-class se centra en pistas contextuales, información de la textura, etc.
* Métodos de clasificación: SA-CCPL, TSPE and EMSM.
* Utilizan dos métricas para análisis de resultados: Dice coefficient (Dice) and Pixel Accuracy (PA).


[Deep Learning based Terrain Classification of Mars Raw Images using UNet and FCN Models](https://ieeexplore.ieee.org/document/10498424)
* Dataset: NASA's open-source AI4MARS space exploration program.
* Métodos: modelo UNet usando una combinación de FCN y Res-Net50.
* Métrica de análisis: utiliza la estadística de ntersection over union (IoU).




[Multi-mission Terrain Classifier for Safe Rover Navigation and Automated Science](https://ieeexplore.ieee.org/document/9843615)
* Dataset: AI4Mars.
* SPOC model.
* Modelos: ResNet-101, Xception65, MobileNetV2, ResNet-101 (ImageNet), Xception65 (ImageNet), MobileNetV2 (ImageNet).




[Mars Rock Samples](https://science.nasa.gov/mission/mars-2020-perseverance/mars-rock-samples/)
* 30 muextras tomadas de Marte por el Perseverance.
* Información sobre fecha terrestre y marciana en la que fue cogida la muestra, ubicación de donde se cogió la muestra, mediddas (altura), tipo de roca.
* 25 de las 30 muestras incluyen un PDF detallanso las características geológicas de la zona donde se recogió la muestra, indicaciones de latitud, longitud y elevación, mapa y fotos de alrededores, e invetigación de los componentes químicos de la muestra entre otros detalles. Además incluye estudio de la colorimetría y la climatología de la zona donde se reocge, y un análisis de las dimensiones de la muestra y la distribución del tamaño de sus granos.


[Photogeologic Map of the Perseverance Rover Field Site in Jezero Crater Constructed by the Mars 2020 Science Team](https://link.springer.com/article/10.1007/s11214-020-00739-x)
* Datos: imágenes con filtros rojos HiRISE del cráter de Jezero.
* Estudio geológico de las partes y características del cráter de Jezero, dividiendo el estudio en la parte fondo del cráter, el margen nterior, el abanico-delta, y el margen y sus alrededores. 


[A deep residual convolutional neural network for mineral classification](https://www.sciencedirect.com/science/article/pii/S027311772201136X?via%3Dihub)
* Dataset: yperspectral image captured by the Airborne Visible Infrared Imaging Spectrometer (AVIRIS) sensor over the Cuprite mining area in Nevada. 
* Método: Convolutional Neural Network.
* NO es un estudio de la geología de MArte específicamente, pero es un buen ejemplo de aplicación de algoritmos CNN para identificar minerales, o tipos geológicos.
* También utiliza Residual blocks, Long Short Term Memory, Dense Neural Network.
* Clasificadores utilizados: mineral-ResNet, mineral-CNN-LSTM, KNN, SVM , LR, DT, RF, XGB, LGBM, GBC, CatBoost, Resnet-50, AlexNet, VGG-16, VGG-19.
* Mejores resultados de mineral-ResNet. Se compara a algoritmos de ML y DL y mantiene mejores resultados.
* Métricas de análisis: producer’s accuracy (PA) and user’s accuracy (UA), overall accuracy (OA), average accuracy (AA), y kappa coefficient (K). 



[Assessing the mineralogy of the watershed and fan deposits of the Jezero crater paleolake system, Mars](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2014JE004782)
* Datos: Context Camera (CTX) and High Resolution Imaging Science Experiment (HiRISE) instruments on board the MRO spacecraft.
* EStudio y análisis de componentes y materiales del cráter de Jezero y un mapa descriptivo.


[The hydrology of the Jezero crater paleolake: Implications for the climate and limnology of the lake system from hydrological modeling](https://www.sciencedirect.com/science/article/pii/S0012821X24001237)
* Compara el ocmportamiento hidrológico del cráter Jezero con otras partes destacadas de Marte como el Meridiani Planum y el cráter Gale.
* Muestra que en el cráter Jezero no habría habido lagos, ya que en comparación es mucho menos profundo.


## Pruebas dataset
He hecho diversas pruebas con el dataset para decidir como se dividirían las imágenes, que algoritmos y métodos van a ser más eficientes con la base de datos seleccionada, y un análisis general.

Me he encontrado con dos problemas principales a la hora de hacer los primeros algoritmos:
1. Entrenamiento con datos que no tienen todas las clases: de las cuatro clases principales para la que los datos de entrenamiento están pensados para identificar al principio solo se me reconocían 2 o 3 clases. Esto se debe principalmente a que el porcentaje de píxeles en la clase sand por ejemplo es mucho mayor que los píxeles que identifican la clase big rock.
   - Salían modelos con gran porcentaje de aciertos pero porque al ser tan grande la diferencia de cantidad de datos entre clase al final el modelo de entrenaba básicamente en identificar si un píxel era sand o no era sand, en vez de hacer una clasificación multiclase. 
   - Soluciones:
      - Se ha aplicado un balanceo de clases, de manera que he establecido un máximo de píxeles que puede coger de cada clase por imagen para que quede más equitativo. De esta manera se fuerza al modelo a aprender todas las clases.
      - A mejorar: aún así el algoritmo solo cogía imágenes que tuvieran píxeles de las cuatro clases (para el balanceo), de forma que hay muchas imágenes útiles que no utiliza. Voy a cambiar el algoritmo para que se haga un balanceo (máximo de píxeles) pero sin que sea necesario que haya las cuatro clases en la imagen seeccionada. De esta forma habrá imágenes en las que solo se cojan píxeles de bog rock ya que hará llegado a su máximo de las otras clases con las imágenes anteriores.
2. Mapeado con etiquetas de valores extraños.
   - EN un principio pensaba que el mapeado estaba hecho con las clases 0, 1, 2, 3. SIn embargo al estudiar los valores de los píxeles se encuentran valores que no son ninguno de estos cuatro: 14, 15, 22, 30... Puede deberse a los diferentes investigadores que mapearon cada imagen. 
   - Soluciones:
      - Se ha hecho tanto un análisis estadístico como una verificación visual para asignar cada etiqueta a una de las clases, de manera que en un primer análisis (pendiente de revisión) quedaría:
         - Suelo: etiquetas 0, 2, 4, 6, 30, 50
         - Roca madre: 1, 10, 11, 20, 21, 22
         - Arena: 13, 14, 15
         - Roca grande: 16
         - Null: 255
         - Por identificar: 3, 5, 12, 40



Además se ha hecho un primer algoritmo identificativo de comparación de algoritmos ML con pocas imágenes, que dejan un orden de resultados:
   1. Random Forest       : 0.7639 (76.39%)
   2. Gradient Boosting   : 0.7531 (75.31%)
   3. KNN                 : 0.7423 (74.23%)
   4. SVM                 : 0.6713 (67.13%)
   5. Logistic Regression : 0.6466 (64.66%)
   6. Neural Network      : 0.6389 (63.89%)
   7. Naive Bayes         : 0.3148 (31.48%)


Sin embargo, se hace un uso de muy pocas imágenes por lo que estos resultados hay que ampliarlos, además de hacer una comparación de variación con diversos run.