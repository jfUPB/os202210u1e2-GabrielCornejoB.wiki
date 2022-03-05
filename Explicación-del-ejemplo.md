## Introducción
El ejemplo que se me ocurrió para usar con el patrón OBSERVER fue inspirado un poco en los videojuegos de futbol que existen, en estos podemos decidir que estrategia queremos que use el equipo que estamos usando, las cuales son: Ultra ofensiva, Ofensiva, Equilibrada, Defensiva y Ultra defensiva. En el videojuego a la hora de cambiar la estrategia, cambia la posición en el campo de los jugadores, ese es el comportamiento que busqué simular, a continuación, el como implementé este ejemplo con el patrón.

## Clases utilizadas

El SUBJECT la implementé como la clase `coach.c` (entrenador) y el OBSERVER la implementé como la clase `player.c` (jugador). 

La clase `coach.c` cuenta con una lista de jugadores (los cuales son los que actualmente estaban jugando el partido), los métodos básicos de SUBJECT para agregar, eliminar o notificar a los jugadores de la lista, y además con la lógica para dar ordenes a los jugadores y cambiar la estrategia.

La clase `player.c` contaba con la implementación del método Update() que tiene por ser un OBSERVER y además cuenta con un atributo para definir su rol inicial (si es un Delantero, un Mediocampista o un defensa) y otro atributo para definir en que punto de la cancha se encuentra actualmente (Si se encuentra arriba, o por el medio campo, o si atrás cerca de su portería). El atributo de rol no cambia nunca, pero el atributo de posición va cambiando después de su implementación del update (cuando el entrenador le da una orden). Cuando el jugador entra a la cancha tiene el comportamiento de que entra a la lista del entrenador, ese método está en esta clase.

En este ejemplo, los jugadores que estén en la lista siempre estarán pendientes y escuchando las ordenes del entrenador, solo que si el entrenador da una orden, y el jugador ya la cumplió no realiza ninguna acción, pero si la escucha, ya que en la vida real, todos los jugadores dentro del campo van a escuchar la orden del coach.

## Enums

Para toda la lógica de las posiciones, los roles y las estrategias utilicé enums, los cuales son un tipo de listas que me permiten representar ints por medio de identificadores, utilicé los siguientes:

`enum Estrategias`:
* ULTRA_OFFENSIVE = 0
* OFFENSIVE = 1
* BALANCED = 2
* DEFFENSIVE = 3
* DEFFENSIVE = 4

`enum Roles`:
* STRIKER = 0
* MIDFIELDER = 1
* DEFENDER = 2

`enum Posiciones`:
* UP = 0
* MID = 1
* DOWN = 2

Para que el usuario no pueda ingresar valores por fuera de los definidos, realicé un algoritmo que cuando se ingrese un valor invalido, se notificará y luego se generará una opción correcta pero aleatoria.

## Demostración del programa

En el `main.c` tenemos un ejemplo de como se usaría el programa. Primero creamos las instancias de los jugadores y el entrenador, los vamos agregando a la lista del entrenador, mostramos en que posición está y cambiamos la estrategia constantemente, de esta forma podemos ver el correcto funcionamiento del programa, las ordenes y los cambios de posición. (Mirar `output.txt` para ver el resultado del main). A la izquierda en el output estarán los llamados a los métodos, y a la derecha mostrará un mensaje como de la acción final que ocurre.

[output.txt](https://github.com/jfUPB/os202210u1e2-GabrielCornejoB/files/8191134/output.txt)

## ¿Cómo usar el programa?
Para utilizar el contenido en este repositorio debemos de seguir los siguientes pasos:
1. Clonamos el repositorio localmente
2. Debemos de estar en un sistema Linux o tener un subsistema de Linux en nuestro sistema principal
3. Abrimos la consola Linux, nos dirigimos al directorio `./tests` y ejecutamos el archivo app ingresando en la consola el siguiente comando: `./app`

De esta manera podemos ver el programa que definí en el main, si queremos cambiar el orden, los nombres de las instancias, o si queremos crear nuevas pues tendremos que modificar el archivo `main.c`.

* Si queremos modificar el nombre de alguno de los jugadores o del entrenador, cambiamos el contenido del atributo String en el constructor.
* Si queremos agregar un jugador, creamos una instancia de tipo jugador y ponemos que sea igual a `player_new()` o `coach_new()`, en el caso del jugador debemos primeramente de colocar su nombre y luego su rol (arriba están explicados) y para el entrenador solo debemos colocar su nombre.
* Si queremos poner este jugador a jugar, debemos de llamar el método de enterField() del jugador
* Si queremos realizar más cambios, podemos mirar los archivos `.c` de player o de coach y ver los métodos que tiene cada uno, todos los métodos están documentados explicando cual es su función.
