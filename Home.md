Lara Poves Martínez

# Curso 2021-2022 sensores y actuadores URJC

Aquí recopilaremos los contenidos aprendidos durante el desarrollo de las prácticas de la asignatura.

## Práctica 1

En esta práctica hemos aprendido a crear y usar objetos pwm para el manejo de leds. Instrucciones aprendidas:

```python
GPIO.setup (pin, GPIO.OUT) # establecer un pin como elemento de salida

pwm = GPIO.PWM (pin, frecuencia) # creación del objeto pwm

pwm.start (ciclo_trabajo) # encender el led estableciendo un ciclo de trabajo (%)

pwm.ChangeFrequency (nueva_frecuencia)

pwm.ChangeDutyCycle (nuevo_ciclo_trabajo)

pwm.stop () # apagar el led
```

## Práctica 2

En esta ocasión, hemos aprendido como manejar un led sin la necesidad de crear un objeto pwm.

```python
GPIO.output(pin, GPIO.HIGH/GPIO.LOW) # enciende/apaga un led
```