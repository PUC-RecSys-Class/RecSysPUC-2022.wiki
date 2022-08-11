Resumen de comentarios sobre Lectura 1 en Perusall
Schafer, J. B., Frankowski, D., Herlocker, J., & Sen, S. (2007). Collaborative filtering recommender systems. In The adaptive web (pp. 291-324). Springer, Berlin, Heidelberg.

1. Inspiración en lo cotidiano
![image](https://user-images.githubusercontent.com/208111/184135592-e3885303-e4f8-4b6b-9960-1ac52cda2744.png)
>> Es interesante como a lo largo de la historia, se suelen transformar las acciones cotidianas, que realizamos sin pensar, en algoritmos por la eficiencia intrínseca que conllevan.

1.1 La matriz de ratings como problema de recomendación
![image](https://user-images.githubusercontent.com/208111/184142154-70a7d8cc-f8bc-4221-bccf-159307cdfb6a.png)
>> Sin embargo la matriz no debería ser mas explicativa?, por ejemplo en mi opinión en el caso presentado existe una gran perdida al no evaluar características de las películas tales como efectos, trama, mensaje, entre otros, que aportan una mayor información del producto y que puede ser de utilidad para la recomendación de otras personas.

2. Vulnerabilidad de CF a bots y otros hacks sociales
![image](https://user-images.githubusercontent.com/208111/184135823-5a50177e-6a4c-4c00-af11-1f8038fa012b.png)
>> Si se quiere que un sistema recomendador basado en CF sea realmente bueno, por ejemplo, no se debería permitir que el director de Sharknado utilice bots (por decir algo) para realizar miles de críticas positivas a su película, consiguiendo así que esta sea recomendada a los usuarios deliberadamente.

3. Ratings Implicitos y explicitos
![image](https://user-images.githubusercontent.com/208111/184136147-f55d1512-ec6f-40e1-ac1e-b13cec7a21ad.png)
>> Encuentro muy acertadas los 2 tipos de métricas existentes, ya que si bien una explícita de calificación directa es lo más lógico, los actos de las personas muchas veces dicen incluso más acerca de los intereses que las mismas calificaciones, ya que estas puedes ser sesgadas (por opininones de gente externa) con mayor facilidad.

4. Distinción de Épocas - Social/Adaptive Web
![image](https://user-images.githubusercontent.com/208111/184136906-be7ffebd-bc0b-49b0-8401-a29fb8903cc5.png)
>> Es importante esta distinción de épocas, porque claramente la cantidad y la relevancia de la información ha cambiado drásticamente, antes se podía leer todos los textos relacionados a algún tema de interés, hoy tendríamos Suerte de no encontrarnos con fake news y similares. 

5. Tareas para Usuarios del Sistemas
![image](https://user-images.githubusercontent.com/208111/184137244-bc7b3cb7-b965-4498-9480-cd6c5bae14b7.png)
>> N/A

6. Funcionalidades del Sistema de Recomendación
![image](https://user-images.githubusercontent.com/208111/184137648-ea49df9e-aedd-4e29-9b35-6de31a7d702f.png)
>> N/A

7. Propiedades de Dominios Apropiadas para Filtrado Colaborativo:
Data Distribution, Underlying meaning, Data Persistance
![image](https://user-images.githubusercontent.com/208111/184137930-460e904d-fb25-4be5-b87b-11a3cf385f9a.png)
>> En resumen, Se puede decir que necesitamos: Una gran cantidad de usuarios que generen datos subjetivos con respecto a una gran cantidad de items los cuales deben mantenerse re levantes a lo largo del tiempo para poder usar algoritmos de CF de manera óptima.Es curioso como hoy endía se puede ver el uso de estos algoritmos en gran parte de redes sociales donde los usuarios Son canto evaluadores como los items que son evaluados. También como se utilizan estos algoritmos de CF para noticias y carros de compra, que son ejemplos de cosas en las que funcionan maI O no está recomendado su uso


7.1 Distribución de los datos y efectos sobre CF
![image](https://user-images.githubusercontent.com/208111/184141708-dad097d6-6460-4b41-8641-55c13e5c8e9c.png)
>> Entonces, esto quiere decir que un CF termina "discriminando" a nuevos items? Usar un sistema así en algún servicio de compra y venta (como mercado libre, por ejemplo), provocaría que a los nuevos usuarios vendedores se les dificulte más vender que a los viejos usuarios?


8. Sobre-especialización, novedad, diversidad
![image](https://user-images.githubusercontent.com/208111/184138459-29d42e9f-4ed1-46be-8342-4b627774700d.png)
>> A pesar de que el texto es bien antiguo creo que este tipo de situaciones siguen más vigentes que nunca. Especialmente con las cajas de resonancia que forman en las redes sociales o los loops de contenido que se repiten en ellas. Por lo general no es problemático, pero cuando entran temas como la política o visiones de mundo, puede tener consecuencias sociales muy fuertes

9. Contexto
![image](https://user-images.githubusercontent.com/208111/184138654-8e7046e8-786c-4ca8-a413-5446d6f2986f.png)
>> Sería interesante poder jugar con una métrica de similaridad que tenga en consideración el contexto. Por ejemplo, a dos usuarios les podrían gustar las mismas películas de terror pero diferir mucho en las comedias. Unos esperaría poder modelar e incorporar esos matices.
 
10. Costo Computacional
![image](https://user-images.githubusercontent.com/208111/184139083-f14c7145-72ca-440f-bb84-d75cb0e17028.png)
>> Una idea que se me viene rápidamente a la cabeza es reducir la dimensionalidad del espacio proyectando los vectores. Para eso se pueden usar algoritmos como PCA que permiten mantener una buena parte de la varianza reduciendo la cantidad de información a almacenar. Esto permite mejor uso de la memoria y cálculos más rápidos.

11. Incentivos para aumentar feedback de usuarios
![image](https://user-images.githubusercontent.com/208111/184139381-f82637b9-a79e-4a32-9e1c-e769a2b8a576.png)
>> Ha transcurrido bastante tiempo desde que este paper/libro fue publicado, por lo que ya han salido varias investigaciones sobre este tema. En el siguiente paper se entrega evidencia empírica sobre las correlaciones incentivo/cantidad de reviews e incentivo/largo de las reviews, entre otras: https://carlsonschool.umn.edu/sites/carlsonschool.umn.edu/files/2018-10/burtch_hong_bapna_griskevicius_2018_1.pdf
Al parecer (a partir de la investigación adjunta), efectivamente ciertos incentivos aumentan la cantidad de reviews.

12. Privacidad y (Ciber)Seguridad
![image](https://user-images.githubusercontent.com/208111/184139684-80928b8d-ead0-493b-8d4a-39c534411cf4.png)
>> Si bien esto para los sistemas recomendadores es bueno, ¿Cómo se válida eticamente esta recolección en masa de información de usuarios? Esto debido a que con el analisis de datos se puede derivar a tener información delicada sobre el grupo de personas. Por ejemplo el caso de la joven que estaba embarazada y Target se dio cuenta antes. (Noticia)
https://www.forbes.com/sites/kashmirhill/2012/02/16/how-target-figured-out-a-teen-girl-was-pregnant-before-her-father-did/?sh=1e87226c6668
