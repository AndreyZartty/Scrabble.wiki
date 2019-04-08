# Tareas segun historias de usuario
***
### 1.Yo como jugador quiero una ventana inicial desde la cual decida si unirme a un juego o crearlo para poder jugar.
* Investigación sobre implementación de interfaz gráfica(2 horas)
* Creación de botones “Crear juego” y “Unirse a juego” (2 horas)
* Diseño de la ventana(2 horas)
* Creación de entrada o input en donde introducir el nombre(2 horas)

***
### 2.Yo como jugador quiero poder unirme si es posible a las partidas iniciadas mediante un código para poder iniciar el juego.
* Creación de entrada o input para introducir el código de enlace (2 horas)
* Enviar JSON con nombre de jugador al servidor (3 horas)
* Creación de botón “Unirse”(2 horas)
* Enviar JSON con solicitud para unirse al juego (3 horas)
* Verificar al enviar JSON con solicitud que el juego no esté lleno(5 horas)
* Iniciar el juego cuando se llene el server(2 horas)

***
### 3. Yo como jugador quiero poder crear un juego para que otros jugadores se puedan unir.
* Enviar JSON con solicitud de crear un juego(3 horas)
* Recibir JSON de confirmación del servidor (2 horas) 
* Adición de la lista de fichas y su respectiva cantidad y valor en el servidor para conformar el pool de fichas (5 horas)
* Creación de pantalla de espera(3 horas) 

***
### 4.Yo como jugador quiero poder elegir la cantidad de jugadores de que pueden unirse a mi juego, de 2 a 4, para tener màs opciones de personalización.

* Movimiento del jugador.( 6 horas)
* Colisiones con enemigos, detectar esquivar(8 horas)
* Bloqueo de los límites de la pantalla de juego.( 2 horas)

***
### 5.Yo como jugador quiero que se genere un código el cual pueda compartir para poder jugar con mis amigos.

* Ataque del personaje principal.(4  horas)
* Colisión del ataque con los enemigos.(10 horas)
* Reducción de vida de los enemigos(10 horas)

***
### 6.Yo como jugador quiero que se muestren los nombres de mis amigos así como el mío para que podamos reconocernos entre sí. 

* Definir características para cada enemigo.(8 horas)
* Comunicar esas características con el resto del sistema (4 horas)

***
### 7.Yo como jugador quiero que se otorguen un numero especifico de fichas aleatorias con puntaje establecido a cada jugador para poder empezar el juego.

* Contar la cantidad de oleadas.(2 horas)
* Definir oleada inicial con 100 dragones (6 horas)
* Aumentar la cantidad de dragones en un 20% en cada alineación entrante.(6 horas)

***
### 8.Yo como jugador quiero que se muestre el tablero en donde se colocan las fichas para poder acomodar y formar palabras con las letras.

* Detectar cuando se destruye un enemigo.(8 horas)
* Cambio de alineaciones enemigas conforme se vayan eliminando según lo establecido( 10 horas) 
* Lógica para ejecución del ordenamiento.(6 horas)

***
### 9.Yo como jugador quiero poder arrastrar fichas a la cuadrícula para formar palabras.

* Acomodo de los dragones según su nombre en un árbol B(14 horas)
* Que el árbol B se dibuje en pantalla(14 horas)

***
### 10.Yo como jugador quiero poder presionar el botón “Scrabble” cuando ya coloqué mis fichas para poder validar mis palabras creadas, acabar y pasar de turno.

* Detectar clic encima de cada posible dragón(6 horas)
* Obtención de la información del dragón seleccionado(4 horas)
* Visualización de los datos en una barra lateral(4 horas)

***
### 11.Yo como jugador quiero que se compruebe en un diccionario que las palabras formadas existan para que no se puedan hacer trampas.

* Crear ataque enemigo.(12 horas)
* Definir colisión con el jugador.(10 horas)
* Reducción de resistencia al jugador cuando recibe un ataque.(6 horas)
* Enfatizar la colisión con un color distinto( 2 horas )

***
### 12.Yo como jugador quiero que se envíe un mensaje a un experto en caso de no encontrar la palabra en el diccionario para asegurar la validez de la palabra.

* Conteo de dragones que han cruzado el borde derecho(2 horas)
* Verificación constante de las condiciones de pérdida( 4 horas)
* Animación del fin del juego en la pantalla de juego(4 horas)

***

### 13.Yo como jugador quiero que las palabras confirmadas por el experto se añadan al diccionario para que la situación no se repita.

* Fabricación de un mando con las capacidades de  manejar todas las funciones del juego.(10 horas)
* Conexión serial entre el mando y la computadora.(6 horas)
* Detección de señales en tiempo real durante la ejecución.(2 horas)

***
### 14.Yo como jugador quiero que la partida se acabe cuando a un jugador se quede sin fichas para poder decidir un ganador.

* Congelar la pantalla durante la animación.(4 horas) 
* Mover dragones hacia nuevas posiciones de cada iteración del ordenamiento.(6 horas)
* Finalizar continuando la ejecución.(2 horas)

***
### 15.Yo como jugador quiero que se escoja al jugador con más puntos como ganador para poder terminar el juego.

* Comunicación cliente Servidor.(2 horas)
* Implementación de Rest API.(12 horas)
* Implementación de xml.(8 horas)
* Enviar datos del juego y recibir en tiempo real.(6 horas)

***
### 16.Yo como jugador quiero que se visualicen los puntajes de todos los jugadores para verificar quién va ganando.
* Comunicación cliente Servidor.(2 horas)
* Implementación de Rest API.(12 horas)
* Implementación de xml.(8 horas)
* Enviar datos del juego y recibir en tiempo real.(6 horas)

***
### 17.Yo como jugador quiero una pantalla de juego para poder realizar mis jugadas.
* Comunicación cliente Servidor.(2 horas)
* Implementación de Rest API.(12 horas)
* Implementación de xml.(8 horas)
* Enviar datos del juego y recibir en tiempo real.(6 horas)
***
### 18.Yo como jugador quiero un botón Pasar Turno en caso de no poder realizar ninguna otra jugada.
* Comunicación cliente Servidor.(2 horas)
* Implementación de Rest API.(12 horas)
* Implementación de xml.(8 horas)
* Enviar datos del juego y recibir en tiempo real.(6 horas)
***






















