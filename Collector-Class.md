# Método para generar un Nodo
Como se puede observar se realiza primero la verificación de si no existe ningún bloque de memoria disponible para reciclar, en dado caso se utiliza el método **malloc()** junto con **Placement new**.

En el caso en que si se disponga de una dirección de memoria se utiliza el **Placement new** para asignar ahí una instancia de nodo y se retorna para que se utilice donde corresponda.
***

![collector_getNode](https://user-images.githubusercontent.com/42503164/110425693-61c32600-806a-11eb-9a29-84d648fcb8e8.png)

# Método para reciclar una instancia de Node
En este  algoritmo se utiliza el método  **free()**  que se usa para liberar un bloque de memoria anteriormente asignado por **malloc() o calloc()**.
Además se revisa que la instancia de la lista de Collector esté correcta para el funcionamiento del código.
***

![collector_recycleNode](https://user-images.githubusercontent.com/42503164/110425711-65ef4380-806a-11eb-9b30-5c7abcb5ab03.png)

# Método para mostrar las direcciones de memoria disponibles para reciclar.
En este algoritmo se recorre la lista utilizando un ciclo **for**, para mostrar en la consola la lista de direcciones de memoria.
***
![collector_show](https://user-images.githubusercontent.com/42503164/110425756-80c1b800-806a-11eb-97d9-2782048e128e.png)
# Almacenamiento de las direcciones de memoria.
Para almacenar las direcciones de memoria se utilizó una lista simplemente enlazada, la cual utiliza el siguiente método para agregar elementos.
***
![sll_append](https://user-images.githubusercontent.com/42503164/110426201-486ea980-806b-11eb-9a3c-2e1898279b66.png)
