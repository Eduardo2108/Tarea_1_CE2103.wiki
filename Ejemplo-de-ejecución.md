# Método de prueba
Para probar el funcionamiento del código, se realizarán las siguientes instrucciones:

>1. Crear una **instancia de List de tipo int.**
>2. Agregar los valores 1, 2 y 3.
>3. Eliminar el 2.
>4. Agregar el valor 5.
***
# 1- Agregar elementos:
Se puede ver mediante un print en la clase Collector las clases asignadas para **los valores 1, 2 y 3 en respectivo orden:**
***
![mem_allocated](https://user-images.githubusercontent.com/42503164/110564716-f4b79b00-8112-11eb-8557-559e94771116.png)
> #  Estado de la lista y su collector:
>Mediante una llamada al método show de la lista y de su collector, podemos ver que **la lista tiene la forma [3, 2, 1]**, lo cual tiene >sentido ya que los elementos se agregan al inicio, además vemos que el collector retornó **_"No memory blocks available for recycling"_**, >esto gracias a que aún no eliminamos ningún elemento de la lista.
***
![check_one](https://user-images.githubusercontent.com/42503164/110564770-08630180-8113-11eb-8072-2c9fd40dca94.png)

# 2- Eliminar un valor de la lista.
En este caso se procede a eliminar el 2 de la lista, es decir el valor del medio. Luego se hace un llamado nuevamente a el método show de la lista y su collector. Podemos ver que ahora **_está disponible para reciclar la dirección de memoria que pertenecía al 2_**, además **la lista se muestra como [3, 1]**
***
![check_two](https://user-images.githubusercontent.com/42503164/110564872-2cbede00-8113-11eb-9cfd-fb71c0a078dd.png)

# 3- Agregar un valor nuevo a la lista
Para este caso se agrega el valor 5 a la lista, podemos ver que el resultado de realizar la llamada a los métodos _**show()**_, **nos muestra la lista como [5, 3, 1]** y la instancia de collector nos dice que **se recicló el bloque de memoria que vimos que originalmente se le asignó al 2** y se pasó a la lista de reciclaje.
![add_five](https://user-images.githubusercontent.com/42503164/110564914-3ba59080-8113-11eb-8be6-aba5c574be47.png)
