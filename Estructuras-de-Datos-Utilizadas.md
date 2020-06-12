# Estructuras de Datos Utilizadas
## Listas Enlazadas 

En el proyecto las listas enlazadas se encargan de guardar los Visual Studio Pointer referenciados. Estas se pueden encontrar dentro del Garbage Collector , ya que como se mencionó, tanto para los Puntero, como para los id que se le asignan a cada puntero.

Las listas guardan objetos del tipo "Puntero" que es la clase padre del Visual Studio Pointer. En la lista son ingresados y se mantienen ahí mientras estén referenciados, de otra manera son extraídos y eliminados.

## Visual Studio Pointer
Esta estructura se encarga de almacenar y apuntar a los datos asignados. Es una estructura de tipo genérico que puede almacenar cualquier tipo de dato.

Está compuesta de referencias, el dato al que se apunta, y un id. Su instancia y asignación es mediante el comando 

`VSPtr<tipo> ptr = New()` =======> comando que asigna y reserva memoria para el dato que se desea apuntar.

Posee los operadores *,&,=, que funcionan de la siguiente forma:

* *: se encarga usa para asignar el valor al puntero, por ejemplo `*ptr = dato`
* &: se encarga de retornar el dato al que se apunta, por ejemplo `&ptr`
* =: verifica que el dato que está después sea del mismo tipo del puntero y lo guarda, en caso de ser un puntero, se toma su contenido y lo guarda en el dentro del puntero y copia su id.

## Garbage Collector 
Esta estructura se encarga de la administración de los VSPtr, donde está constantemente verificando que estén referenciados y sino los elimina. Posee una lista con los punteros activos. 

También se encarga de enviar la información a un servidor y a la extensión.

## Hash

