La aplicación se encuentra corriendo bajo el framework Django en ambiente local, por lo anterior se corre el siguiente comando.

Python manage.py runserver

Y obtenemos el resultado que la aplicación se ejecuta  sin errores.

 
Figura 23. Correr aplicación en ambiente local.

Se carga la pantalla principal donde lo primero que se visualiza son los filtros definidos en los requerimientos de país y años.

7.3.1 Filtros

 
Figura 24. Filtros por defecto de la aplicación

Se da la posibilidad de elegir un país, donde al escribir sobre la caja de texto se filtran automáticamente los países que coinciden con el texto escrito.

 
Figura 25. Filtro selección de país.

A continuación el usuario cuenta con la posibilidad de seleccionar un año o varios de la lista, esta opción no esta disponible en los sitios web de la pagina de https://oec.world/en/v o http://atlas.cid.harvard.edu/ por lo que no es posible visualizar el comportamiento de importaciones o exportaciones lo largo del tiempo de un determinado país.


 
Figura 26. Filtro selección de años.


7.3.2 Procesamiento Asíncrono con la API

Con los filtros seleccionados el usuario por medio del botón consultar da la orden al sistema de procesar las visualizaciones las cuales se generan en un proceso Asíncrono de JavaScript donde se hace la consulta a cada uno de los servicios del API definida en Python y esta nos retorna los resultados en estructuras JSON.  

Posteriormente con la librería ChartJS se construyen las siguientes visualizaciones las cuales fueron definidas en los requerimientos funcionales del aplicativo.

En nuestra prueba se eligió el país Colombia pues este corresponde a nuestro país objeto de estudio y se seleccionaron todos los años desde 1962 hasta 2016.

7.3.3 Visualización de líneas de Importaciones vs Exportaciones

Este grafico es el primero que se procesa el cual permite visualizar el comportamiento histórico de importaciones y exportaciones a través de los años del país seleccionado. 

 
Figura 27. Gráfico de líneas Exportaciones vs Importaciones


Para el caso de Colombia podemos evidenciar que ambas variables se comportaron de forma muy similar hacia la misma tendencia sin embargo par los últimos dos años 2015 y 2016 las importaciones superaron las exportaciones lo cual afecta negativamente la balanza comercial.

7.3.4 Visualización de países hacía donde mas se exporta

El segundo grafico procesado corresponde a la visualización con el top 20 de los productos hacia donde mas se ha exportado en los años seleccionados.

 
Figura 28. Top 20 de países  hacia donde mas se exporta

Con esta visualización podemos evidenciar con claridad cuales son los principales países clientes que compran los productos de Colombia, donde claramente se evidencia que Estados Unidos es un aliado clave en las relaciones comerciales. 

El grafico de barras se eligió porque permite fácilmente evidenciar comparaciones, adicionalmente al ordenar la información de mayor a menor facilita al usuario la identificación del orden de importancia de esas relaciones y del porque muchas veces las decisiones internas se ven afectadas por las políticas de otros países.



7.3.5 Visualización de países desde donde mas se importa

La siguiente visualización también se implemento por medio de un diagrama de barras horizontal, el motivo es facilitar al usuario la identificación del orden de los países desde donde mas se importan bienes hacia Colombia.

 
Figura 29. Top 20 de países desde donde mas se importa 


Esta visualización nos permite identificar los países aliados desde donde mas se importan productos apareciendo Estados Unidos y China en el primero y segundo lugar, lo cual es normal dado que como se tratan de potencias estos proveen productos que no es posible producir en Colombia.


7.3.6 Visualización de productos que mas se exportaron

La siguiente visualización se construyó con un grafico de barras vertical, el motivo de este diseño se baso en que se requiere comparar los productos mas representativos e identificarlos en orden de importancia, en cuanto a la orientación se eligió de esta forma toda vez que las descripciones de algunos productos son muy extensas y de esta forma se pueden leer con mayor claridad.


 
Figura 30. Top 20 de los productos mas exportados


Como se observa en la visualización Colombia ha exportado principalmente petróleo y sus derivados, adicionalmente llama la atención que sus exportaciones se caracterizan por ser materias primas lo que puede evidenciar poco desarrollo en la industria manufacturera.



7.3.7 Visualización de productos que mas se importaron

Se hizo uso de diagrama de barras vertical para identificar los productos importados desde el mayor hasta el menor hasta la posición 20.



Figura 31. Top 20 de los productos mas importados


Analizando los resultados observamos que la mayoría de los productos son productos manufacturados como vehículos y maquinaria, esto nos permite evidenciar una de las debilidades de Colombia en el sector manufacturero donde como vimos en la visualización de países desde donde mas se importa es necesario acudir a las grandes potencias para cubrir esa demanda interna.

7.3.8 Visualización diagrama de dispersión 

El grafico de dispersión implementado buscaba identificar relación entre las variables de desempleo y valores de exportación esto con el fin de conocer si existe un patrón por medio del cual nos indique que  las exportaciones están relacionadas con la tasa de desempleo.

 
Figura 32. Visualización dispersión tasa de desempleo vs exportaciones

Como se puede observar con nuestro ejemplo para Colombia no se evidencia un patrón que nos indique que la tasa de desempleo puede ser explicada por las exportaciones.

7.3.9 Test de correlación

Uno de los requerimientos del aplicativo consistió en aplicar una prueba de correlación entre las variables de desempleo anual y los valores de exportación. Dentro del API desarrollada se creo esta función que es ejecutada del lado de servidor con Python haciendo uso de la librería sciPy y al final del procesamiento se retorna el resultado de la prueba en formato Json donde capturamos el dato con JavaScript y lo imprimimos como código HTML dentro de la pagina web en la parte inferior del grafico de dispersión.  Para nuestro caso de estudio que es Colombia el resultado fue de 0.38 el cual se puede interpretar que no existe una fuerza de correlación entre ambas variables de estudio.
