# Método para agregar elementos a la lista.

El siguiente algoritmo se utiliza para agregar elementos al inicio de la lista. Como se puede observar, en el primer segmento del código, se obtiene una instancia de **Node** desde la clase **Collector**.
***

![list_append](https://user-images.githubusercontent.com/42503164/110426332-85d33700-806b-11eb-9848-609ee03c9af8.png)


# Método para imprimir la lista en la consola.
En el método para mostrar la lista en la consola, se tomó como referencia la sintaxis de Python, ya que es sencilla e intuitiva, la lista se muestra contenida en **"[]"** y los elementos están separados por **una coma (,)**.
***

![list_show](https://user-images.githubusercontent.com/42503164/110426410-aac7aa00-806b-11eb-92a0-5adc44fd775a.png)




# Método para eliminar un elemento de la lista.
En el método para borrar elementos, se realiza la búsqueda a partir de la llave ingresada por el usuario,se recorre la lista y se elimina el elemento de la lista. Al eliminar un elemento, se llama a la instancia de Collector con el método - para hacer la respectiva administración de la memoria.
***
![list_delete](https://user-images.githubusercontent.com/42503164/110426453-c03cd400-806b-11eb-97ba-6487765f6ec9.png)

# Clase nodo utilizada para la lista.
Como ya se pudo haber observado, durante la implementación se utilizó **tipos de datos genéricos**, esto permite que la lista tenga la flexibilidad de aceptar cualquier tipo de dato primitivo o personalizado. La implementación de la clase Node fue sencilla y se muestra a continuación.
***

![node](https://user-images.githubusercontent.com/42503164/110426655-190c6c80-806c-11eb-9015-995ab76e4ac8.png)