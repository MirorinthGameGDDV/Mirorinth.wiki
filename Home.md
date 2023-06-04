Bienvenido a Mirrorinth! El laberinto de espejos.

**I.Introducción:**
Este es un minijuego basado en un laberinto de espejos en el que hay que usar un principio de supervivencia para lograr salir a salvo.

**II.Descripción del diseño del juego:**

El diseño del juego ha sido básico, he utilizado colisiones para que el personaje se choque con las paredes i los espejos, he utilizado colliders para detectar cuando el personaje choca con 2 objetos distintos para realizar dos acciones diferentes, con la primera hacemos desaparecer un "espejo ilusorio" que nos evitaba llegar a la salida, mientras que con el segundo lo he utilizado para salir de la cueva i finalizar la partida.

**III.Descripcio de las partes más relevantes de la implementación:**

_MENU:_
-El logo contiene diferentes mecánicas muy distintivas y con mucho sentido como puede ser el "opacity" para hacer al personaje translucido y "parte" del título, ahí hay una pista de como avanzar el juego, donde se ve como la vela y su luz iluminan parte del título, demostrando que es una forma de encontrar el espejo falso i salir de la cueva (Basado en que el humo en una cueva tiene a desplazarse hacia las salidas, una forma básica para poder salir de una cueva y encontrar el camino de la salida).

-El botón de "borrar ranking" está puesto para poder eliminar los registros guardados i comprobar que los guarda correctamente en caso de necesitarlo.

_PARTIDA:_
-He utilizado "colliders" para detectar las paredes i "overlap" para la inteacción con objetos como la vela o la salida.

-He añadido rotaciones al personaje para que fuese más realista el movimiento.

-Utilizo un cronometro en el cual cada 25 segundos el jugador "se pierde" y es devuelto a la entrada.

-Utilizo localStorage para guardar los datos entre partidas en caso de necesitarlo i una tabla para los rankings, con nombre i tiempo como valores.

-El código esta comentado al detalle, casi todas las funciones o acciones están explicadas en su totalidad.

**IV.Conclusiones i problemas encontrados:**

El mayor problema que he tenido ha sido con el ranking, cuando acaba la partida i salia el ranking, me mostrada siempre 10 registros (el mismo repetido) i ha sido complicado averiguar cual era el problema, al final he descubierto que al "salir" de la cueva, el personaje se quedaba encima de la zona de "overlap" i eso hacia que se ejecutaran las funciones de "endgame()" y otras en forma de bucle, repitiendo así la escritura en el ranking y demás funciones por detrás, simplemente he colocado el personaje en otro punto del mapa justo antes e cerrar la partida para quitarlo del overlap.

Tambien he tenido problemas con los timer, el más fuerte es el segundo timer que utilizo para reiniciar la posicion del jugador pasados 25 segundos, si guardamos la partida, sale al menu pero ese timer no se para, en el resto esta todo contemplado.

**V.Manual de usuario:**

El personaje se mueve con las flechas Up, Down, Right y Left.

Si pulsas la tecla "P" el juego se pausa, así como su timer, si vuelves a pulsar la tecla "P" el juego se reanuda donde lo ejaste.

Si pulsamos "guardar partida" mientras estamos jugando, el juego guarda la partida para poder cargarla i seguir donde estábamos cuando queramos (El juego solo guarda 1 partida a la vez, si empiezas i vuelves a guardar, sobrescribes la existente).

El nombre de usuario es por si bates un record, registrarlo junto al tiempo que tardaste.

Borrar ranking es un boton provisional para comprobar que los rankings se guardan correctamente.
