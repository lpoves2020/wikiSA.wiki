Lara Poves Martínez

# Curso 2021-2022 sensores y actuadores URJC

Aquí recopilaremos los contenidos aprendidos durante el desarrollo de las prácticas de la asignatura.

## Práctica 3 

Una **interrupción** es un evento que ocurre de forma asíncrona a la ejecución del programa, es decir, en cualquier momento.

Un ***callback*** es una función espacial que puede pasarse como parámetro a otra función, el evento principal.

Debemos colocar el pulsador entre ambas líneas. ya que estas no están de unidas. Por lo tanto, el botón nos servirá como elemento de enlace entre ambas.

Al usar un **GPIO como elemento de entrada** no podemos saber que está pasando exactamente, pues su valor oscila entre 0 y 1. Para solucionar este problema, podemos poner una resistencia interna vía software ***pull_up_down***, nos permitirá establecer un valor constante de entrada, ya sea 1 *HIGH* ó 0 *LOW*. Enfocándolo al caso del pulsador, si fijamos el valor a *HIGH*, podremos detectar cuando se pulsa si el valor de la entrada cambia a 0.
```python
GPIO.setup(GPIO.IN, pull_up_down=GPIO.PUD_UP)
```

Tendremos que usar ***flags***, variables usadas para evitar los **rebotes** (se lea más de una vez el valor del pin antes de cambiar de estado).

Deberemos establecer una **frecuencia** en nuestras programas para evitar colapsar el procesador, lo haremos mediante la sentencia *sleep()* (módulo *time*). Si esta frecuencia es muy alta estaremos perdiendo información, por ejemplo, no captará pulsaciones seguidas que se hayan hecho rápidamente.