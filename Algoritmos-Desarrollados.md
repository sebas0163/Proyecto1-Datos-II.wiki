# Descripción de los Algoritmos Utilizados

A continuación se describe los algoritmos más importantes en la implementación del proyecto

## Verificación de Punteros 
En el Garbage collector se encuentra una método que se encarga de mantener en él únicamente los punteros activos. Para este método lo que procede es a revisar todos los punteros de la lista constantemente, y consultar si están apuntando a alguna posición de memoria, de no ser así, este lo elimina y lo saca de la lista.

## Visualización de los datos
Este algoritmo se desarrolla específicamente en la extensión de VSC, donde mediante el uso de una WebView se crea el Heap Visualizer, el algoritmo establece una comunicación como c++ mediante la sobreescritura de datos en un txt y la comunicación de un web service del webView al Javascript. Finalmente también permite el envío de los datos de configuración del servidor a c++.

## Algoritmo de hash
Se utiliza el agoritmo de hash MD5 el cual pasa la contraseña ingresada por el usuario por el hash y luego es enviada donde es comparada con la contraseña del servidor y en caso de ser correcta permite la conexion.

## Archivos JSON
Para guardar los datos al llegar al server estos son almacenados en una variable de tipo json gracias a una libreria, luego se lee el archivo json donde se almacenan los datos y se actualiza con los datos enviados.