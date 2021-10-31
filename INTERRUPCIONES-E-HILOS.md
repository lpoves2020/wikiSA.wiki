
## Práctica 3 

Una **interrupción** es un evento que ocurre de forma asíncrona a la ejecución del programa, es decir, en cualquier momento.

Un ***callback*** es una función especial que puede pasarse como parámetro de otra función, el evento principal.

Debemos colocar el pulsador entre ambas líneas ya que estas no están de unidas. Por lo tanto, el botón nos servirá como elemento de enlace entre ambas.

Al usar un **GPIO como elemento de entrada** no podemos saber que está pasando exactamente, pues su valor oscila entre 0 y 1. Para solucionar este problema podemos poner una resistencia interna vía software ***pull_up_down***, nos permitirá establecer un valor constante de entrada, ya sea 1 *HIGH* ó 0 *LOW*. Enfocándolo al caso del pulsador, si fijamos el valor a *HIGH*, podremos detectar cuando se pulsa el botón si el valor de la entrada cambia a 0.
```python
GPIO.setup(GPIO.IN, pull_up_down=GPIO.PUD_UP)
```

Tendremos que usar ***flags***, variables usadas para evitar los **rebotes** (se lea más de una vez el valor del pin antes de cambiar de estado).

Deberemos establecer una **frecuencia** en nuestras programas para evitar colapsar el procesador, lo haremos mediante la sentencia *sleep()* (módulo *time*). Si esta frecuencia es muy alta estaremos perdiendo información, por ejemplo, no captará pulsaciones seguidas que se hayan hecho rápidamente.

## Práctica 4

Para manejar hilos necesitaremos la librería *threading* y los siguientes conocimientos básicos:

```python
hilo = threading.Thread(target=tarea) # crear un hilo
                                      # tarea es la función a realizar por el hilo
hilo.start() # comienza la ejecución del hilo
hilo.join() # espera a que termine este hilo antes de que el hilo principal siga su curso
```

A veces es necesaria una sincronización de los diferentes hilos, saber como se entrelazan unos con otros, para ello usaremos los testigos o *locks*. Esto nos permite que ciertas zonas de nuestro código sean de uso exclusivo de un *thread*, veámoslo con un ejemplo. Si tanto hilo1 como hilo2 tienen que realizar una misma tarea:
- Sin usar testigos, ambos realizaran dicha tarea al mismo tiempo.
- Usando un testigo que englobe toda la tarea, primero hilo1 realizará la tarea y, una vez haya terminado, hilo2 comenzará a ejecutarla.
```python

testigo = threading.Lock() # crear un testigo
testigo.acquire() # iniciar la zona de exclusión mutua
testigo.release() # finalizar la zona de exclusión mutua
```