# Diagrama CDU
![Diagrama CDU](https://user-images.githubusercontent.com/91192166/143681315-b5ff6878-9335-4005-a1f6-1f2646788442.jpg)

# Priorización casos de Uso:

_Nótese que a efectos prácticos solo el CDU 1 tendría prioridad alta y el resto tendrían un nivel de prioridad menos que el que se muestra_

## Prioridad Alta:
* CDU 1
* CDU 3

Hemos decidido dar mayor prioridad a los CDU 1 y 3 debido a que constituyen lo más importante a nuestro parecer: actualizar la BBDD para registrar los síntomas del paciente, recetas y demás, y reflejar el estado de salud de las personas (enferma, sano, en cuarentena…). Cabe indicar que en la iteración una se realizará el agente que será usado en las iteraciones siguientes.

## Prioridad Media:
* CDU 4
* CDU 5
* CDU 6

En este nivel de prioridad se hayan los CDU de avisar del estado a los enfermos en cuarentena, acceder a la información de las personas y registrar las provisiones, estos CDU son los siguientes ya que una vez tenemos creada la BBDD, las funcionalidades para actualizarla ya podemos avisar a los enfermos en cuarentena y su red de contagios (CDU 4), avisar a la ciudadanía con vulnerabilidad alta (CDU 5) y registrar las provisiones de aprovisionamiento (CDU 6) todo ello antes de registrar las campañas realizadas.

## Prioridad baja:
* CDU 2
* CDU 7

En este nivel implementamos las dos funcionalidades restantes ya una vez registrado el aprovisionamiento podemos evaluar los costes y crear las campañas (CDU 2) y por último realizar las estadísticas (CDU 7) realizadas todas las clases y funcionalidades de mayor prioridad.

## Iteraciones
Cada uno de los CDU equivale a una iteración, más una iteración cero de inicio y una iteración final de transición:
* Iteración 1 --> CDU1
* Iteración 2 --> CDU3
* Iteración 3 --> CDU4
* Iteración 4 --> CDU5
* Iteración 5 --> CDU6
* Iteración 6 --> CDU2
* Iteración 7 --> CDU7