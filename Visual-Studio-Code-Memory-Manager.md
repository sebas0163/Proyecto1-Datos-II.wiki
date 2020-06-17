El Visual Studio Code Memory Manager es una extensión creada para Visual Studio Code que permite un manejo eficiente y eficaz de la memoria. Al ejecutarse la extensión, se crea un main para que el usuario pueda usar sus puntero, también trae la biblioteca dinámica que permite esta ejecución. 

Entre sus principales funciones está:

### Visual Studio Pointer
Esta característica permite al usuario hacer uso de punteros propios de la extensión para un mejor manejo de la memoria. Estos puntero permiten almacenar, comparar, obtener y eliminar los datos de este.

### Garabage Collector
El es el encargado de guardar los datos de cada puntero. Verifica constantemente que los punteros estén referenciados, en caso de que no sea así libera memoria.

### Heap Visualizer 

Esta característica permite saber mediante una interfaz gráfica que punteros están activos en memoria. Esta característica muestra la id, la dirección de memoria, el dato y el tipo de este.

### Conexión con el servidor 
La interfaz gráfica permite al usuario establecer una conexión con un servidor que guardará todos los datos de los punteros activos.
 