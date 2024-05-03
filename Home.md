Welcome to the Ajedrez_2 wiki!
Para poder comenzar a trabar en NetBeans se decidió hacer un ajedrez como proyecto, para esto se comenzo por descargar la versión más reciente NetBeans, despues se planteó la idea de como se podría realizar el proyecto:
Primero que nada se realizo un diagrama de bloques para describir cada elemento definido describiendo sus componentes, requerimientos y funcionalidades para el usuario.
![Diagrama de bloques](https://github.com/LDGAFer/Ajedrez_2/assets/90427903/4ac7b58e-7935-4332-877c-89366cbc9e8b)

Estos componentes forman lo que vendría a ser la arquitectura del Ajedrez, las cuales son:

Requerimientos:
-	IDE: Apache NetBeans IDE 16
-	Servidor: Computadora portátil
-	Repositorio código: GitHub

Log in:
a)	Logrear
-	Nombre de usuario
-	Contraseña
-	Recuperación de contraseña (microservicio)
-	Registro inicial (microservicio)

b)	Mensajes de (microservicio):
“Usuario/Contraseña No existe”
“Registro de usuario exitoso”
“Contraseña invalida, reintente”

Imágenes

Reglas:
c)	Formato del nombre usuario/contraseña

                                    *Caracteres
                                     Alfanuméricos o alfabéticos  ------->   Avatares
                                    *Cuantas posiciones
-	Validación de Nombre/Contraseña (microservicio)
-	ABC Avatar (microservicio)

Menú
-	Elementos de la pantalla
-	Imágenes

a)	Tabla
-	Opciones
-	Nivel
-	Tiempo
-	ID usuario

b)	Métodos para conexiones a Base de datos (BD)
-	BD
-	Motor BD

Interfaz Gráfica
-	ID partida

a)	Partida
-	ID_usuario1 color
-	ID_usuario2 color
-	Contador de Movimientos
-	Resultado de la partida
-	MOV1
-	MOV2
-	MOVh
-	Contador, Tiempo, Usuario 1
-	Contador, Tiempo, Usuario 2
-	Piezas perdidas
-	Piezas recuperadas

b)	Requerimientos 
Librerías
-	Validar movimientos
-	Realizar Tablero

Fin de la partida
-	Pantalla de victoria/derrota
-	Salir
-	Repetir

Base de datos (BD):
a)	Tablas
-	Columnas / renglones

b)	Usuarios
-	Nombre usuario
-	Contraseña  ID usuario
-	2ª CTA Email (opcional)
-	Edad
-	Lugar de Residencia
-	Fecha de registro
-	Fecha de cada partida
-	Contador de partidas
-	Cantidad de victorias
-	Cantidad de perdidas
-	Cantidad de empates
-	Color favorito

c)	Imágenes ---> Nombre imagen
                        Formato
                        Resolución
                        Fechas de creación
                        Versión

d)	Avatares
-	ID usuario

•	Log in
El juego contará con una sección de registro, donde el usuario tendrá que registrarse con su correo y contraseña, para así tener permiso para jugar.
-	Nombre de usuario: el usuario tendrá que registrarse con su apodo dentro del juego.
-	Contraseña: el usuario tendrá que entrar con su contraseña, que el mismo se asigno
-	Recuperación de contraseña (microservicio): En caso de que el usuario se le haya olvidado su contraseña.
-	Registro inicial (microservicio): Se registrará el día en que el jugador se registró para poder jugar
-	Mensajes de (microservicio): El juego lanzara un mensaje dependiendo si el jugador pudo ingresar bien sus datos o no
-	Imágenes: Servirán para formar parte del fondo o para ejemplificar algunos elementos (tanto en esta parte como en las siguientes)

•	Menú
Una vez que el usuario sea ingresado, el juego lo mandara a una pantalla de menú con varias opciones para que así sea emparejado con otro jugador.
-	Elementos de la pantalla: Se conformaría con imágenes y opciones que el jugador puede elegir.
-	Imágenes: Un elemento que conformara el fondo y para ejemplificar las opciones
Tabla
-	Opciones: El usuario tiene opciones para elegir las reglas como el color de piezas, el nivel o el tiempo.
-	Nivel: El jugador decidirá si quiere que la partida sea fácil o difícil.
-	Tiempo: El jugador decidirá que tanto quiere que dure la partida.
-	ID usuario: Es el registro del usuario
Métodos para conexiones a Base de datos (BD)
-	BD:  Es la base de datos donde irán todos lo materiales para conformar el juego
-	Motor BD: Sera donde estará la base de datos.


•	Interfaz gráfica:
Una vez que el jugador se encuentre con otro jugador, el juego llevara a ambos a una pantalla donde se mostrara la escena del juego donde se encuentran el tablero y las piezas
-	ID partida: Sera la información por cada partida que se realizó, a su vez se seleccionara las reglas que el jugador elija.
Partida
-	ID_usuario1 color: Se mostrará información sobre el jugador 1.
-	ID_usuario2 color: Se mostrará información sobre el jugador 2.
-	Contador de Movimientos: Cuenta sobre cuantos movimientos se realizó en una partida.
-	Resultado de la partida: Se mostrará cuantas partidas gano o perdió el jugador.
-	Contador, Tiempo, Usuario 1: Reglas que el jugador 1 selecciono para que se emparejado
-	Contador, Tiempo, Usuario 2: Reglas que el jugador 2 selecciono para que se emparejado
-	Piezas perdidas: Son las piezas que perdió el jugador ante su oponente 
-	Piezas recuperadas: Cuando un peón del jugador llegue hasta el otro lado del tablero podrá recuperara una pieza en caso de que haya perdido alguna
-	Validar movimientos: Cada movimiento que se realice en un apartida será verificado si es legal.

•	Fin de la partida:
Dependiendo del resultado de la partida, el juego le mostrara al jugador una pantalla de victoria o de derrota, donde el jugador tiene la opción de volver a jugar o salir.
-	Pantalla de victoria/derrota: Pantalla que le mostrara al jugador su resultado de la partida
-	Salir: Una opción por si el jugador decide de dejar de jugar y volver a la pantalla de menú
-	Repetir: Otra opción por si el jugador quiere volver a jugar otra partida.

Base de datos (BD):
Tablas
-	Columnas / renglones: Es la manera en como esta conformado el tablero para así colocar cada pieza
Usuarios
-	Nombre usuario: Sera el apodo que llevara el jugador dentro del juego.
-	Contraseña: Prácticamente es la contraseña para su cuenta del juego.
-	2ª CTA Email (opcional): Para poder registrarse en el juego, se debe ingresar su correo electrónico, pero en caso de que tenga 2 puede ingresar la otra para confirmar si es el mismo usuario.
-	Edad: La edad que tiene el usuario para así ser emparejado con otros jugadores de su mismo nivel
-	Lugar de Residencia: Lugar en donde vive el jugador para así ser emparejado más rápido.
-	Fecha de registro: Fecha en la que se registró su cuenta dentro del juego.
-	Fecha de cada partida: Registro de cuando se llevó a cabo una partida.
-	Contador de partidas: Registro de cuantas partidas se llevó a cabo.
-	Cantidad de victorias: Registro de cuantas victorias se llevó a cabo.
-	Cantidad de perdidas: Registro de cuantas derrotas se llevó a cabo.
-	Cantidad de empates: Registro de cuantos empates se llevó a cabo.
-	Color favorito
-	Imágenes: Servirán para representar de manera gráfica todo el juego
-	Avatares: Sera la representación gráfica del jugador.
-	ID usuario: Es el identificador del usuario dentro del juego.

Con todo esto tomado en cuenta, se creo un repositorio para poder subir los codigos del ajedrez:
![image](https://github.com/LDGAFer/Ajedrez_2/assets/90427903/eb37b6ee-0e98-4650-a789-4a1008258c46)
![image](https://github.com/LDGAFer/Ajedrez_2/assets/90427903/554ddd1a-583d-41dc-bc39-c30476016d58)
![image](https://github.com/LDGAFer/Ajedrez_2/assets/90427903/9ff91fbb-57b0-4925-8019-b0ded3c0b1c1)

Se hicieron algunas epicas para que de esta manera pueda ayudar a planificar el proyecto de manera más efectiva al dividir el proyecto en partes:

Log in
El juego contará con una sección de registro, donde el usuario tendrá que registrarse con su correo y contraseña, para así tener permiso para jugar.
Nombre de usuario: el usuario tendrá que registrarse con su apodo dentro del juego.
Contraseña: el usuario tendrá que entrar con su contraseña, que el mismo se asigno
Recuperación de contraseña (microservicio): En caso de que el usuario se le haya olvidado su contraseña.
Registro inicial (microservicio): Se registrará el día en que el jugador se registró para poder jugar
Mensajes de (microservicio): El juego lanzara un mensaje dependiendo si el jugador pudo ingresar bien sus datos o no
Imágenes: Servirán para formar parte del fondo o para ejemplificar algunos elementos (tanto en esta parte como en las siguientes)
 
Menú
Una vez que el usuario sea ingresado, el juego lo mandara a una pantalla de menú con varias opciones para que así sea emparejado con otro jugador.
Elementos de la pantalla: Se conformaría con imágenes y opciones que el jugador puede elegir.
Imágenes: Un elemento que conformara el fondo y para ejemplificar las opciones
Tabla
Opciones: El usuario tiene opciones para elegir las reglas como el color de piezas, el nivel o el tiempo.
Nivel: El jugador decidirá si quiere que la partida sea fácil o difícil.
Tiempo: El jugador decidirá que tanto quiere que dure la partida.	3
ID usuario: Es el registro del usuario
Métodos para conexiones a Base de datos (BD)
BD:  Es la base de datos donde irán todos lo materiales para conformar el juego
Motor BD: Sera donde estará la base de datos.
 
 
Interfaz gráfica
Una vez que el jugador se encuentre con otro jugador, el juego llevara a ambos a una pantalla donde se mostrara la escena del juego donde se encuentran el tablero y las piezas
ID partida: Sera la información por cada partida que se realizó, a su vez se seleccionara las reglas que el jugador elija.
Partida
ID_usuario1 color: Se mostrará información sobre el jugador 1.
ID_usuario2 color: Se mostrará información sobre el jugador 2.
Contador de Movimientos: Cuenta sobre cuantos movimientos se realizó en una partida.
Resultado de la partida: Se mostrará cuantas partidas gano o perdió el jugador.
Contador, Tiempo, Usuario 1: Reglas que el jugador 1 selecciono para que se emparejado
Contador, Tiempo, Usuario 2: Reglas que el jugador 2 selecciono para que se emparejado
Piezas perdidas: Son las piezas que perdió el jugador ante su oponente 
Piezas recuperadas: Cuando un peón del jugador llegue hasta el otro lado del tablero podrá recuperara una pieza en caso de que haya perdido alguna
Validar movimientos: Cada movimiento que se realice en un apartida será verificado si es legal.
 
Fin de la Partida
Dependiendo del resultado de la partida, el juego le mostrara al jugador una pantalla de victoria o de derrota, donde el jugador tiene la opción de volver a jugar o salir.
Pantalla de victoria/derrota: Pantalla que le mostrara al jugador su resultado de la partida
Salir: Una opción por si el jugador decide de dejar de jugar y volver a la pantalla de menú
Repetir: Otra opción por si el jugador quiere volver a jugar otra partida.

También se creó un Diagrama Gantt para llevar a cabo el desarrollo del proyecto a travez de periodos:
![image](https://github.com/LDGAFer/Ajedrez_2/assets/90427903/d3fc57cb-16ae-4212-a9b4-c2cc1ad76e9f)

A su vez se creó una cuenta de Zube para poder organizar cada parte del proyecto dependiendo de la importancia de desarrollo que este conlleve.
![image](https://github.com/LDGAFer/Ajedrez_2/assets/90427903/73f9806f-d32e-48b1-b464-6a7ef7b0a93e)

Por ultimo se creó un diagrama de bloques para así contar con una solución al momento de crear y formar el código del proyecto:
![image](https://github.com/LDGAFer/Ajedrez_2/assets/90427903/6fe9cdb4-cbdb-4718-93b8-53eb7fa54d15)
![image](https://github.com/LDGAFer/Ajedrez_2/assets/90427903/d0ec5871-04c9-4799-93d9-f31eb7d27407)
