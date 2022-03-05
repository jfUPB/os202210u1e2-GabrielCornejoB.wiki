El objetivo de usar este patrón de diseño es para poder tener dos tipos de elementos, y uno de estos elementos pueda "suscribirse" al otro para estar pendiente si este otro cambia de alguna manera en específico, este patrón consta de dos clases: **OBSERVER** y **SUBJECT**, las cuales son interfaces y que utilizaremos para implementar nuestra verdadera solución.

SUBJECT es la clase a la que se van a suscribir, esta cuenta con una lista de suscriptores y varios métodos para Agregar, Eliminar o Notificar a sus  suscriptores. Y además cuenta con su propia lógica, la cual podrá activar uno de los métodos previamente mencionados (generalmente el de notificar).

OBSERVER es la clase que se va a suscribir a SUBJECT, esta cuenta con un método Update() el cual se activará y realizará una acción cuando el SUBJECT le notifique.

Un sujeto y un observador pueden existir sin depender el uno del otro, pero si quieren interactuar entre si, el observador debe suscribirse al sujeto, ese es el punto del patrón, siempre y cuando el observador esté suscrito, podrá recibir actualizaciones y realizar cambios, pero si llega un momento en el que ya no lo necesite, puede desuscribirse del sujeto.

Un flujo de un programa usando este patrón de diseño puede ser el siguiente:
1. Se crean las instancias de los objetos de tipo OBSERVER y SUBJECT
2. Los OBSERVERS se suscribirán a SUBJECT por medio del método Suscribir() del SUBJECT
3. El SUBJECT cuando cambie de estado, notificará a los OBSERVERS suscritos a él con su método Notificar()
4. Los OBSERVERS recibirán la notificación y usarán el método Update() que podría variar para cada tipo de SUBJECT dependiendo de su lógica


