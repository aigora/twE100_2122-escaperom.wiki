En nuestro programa hemos utilizado un total de 6 funciones, las cuales están inicializadas en nuestra _LibreriaFuncionesCodigo.h_, y están desarrolladas en nuestra _LibreriaFuncionesCodigo.c_ donde se encuentra todo el código necesario para completar el juego. Se han elegido las siguientes funciones por que creemos que son las necesarias, que prácticamente cualquier juego necesita; entre ellas, por ejemplo, la función  de menú o la función de las instrucciones, pero también hay más que se explicarán a continuación:

[Dato explicativo: algunas funciones están inicializadas con 'void' ya que no se necesita que la función devuelva ningún tipo de valor al código main de nuestro programa; sin embargo, otras si necesitan que la función retorne un valor en concreto al código main, es por eso que necesitan inicializarse con 'int', como es el caso de las funciones _Comprobar Ficheros_ y _Juego_] 

- **Función de _Menú_:** 

    Es la primera función que se utiliza en todo nuestro programa, y en ella se nos da la opción de elegir entre cuatro posibles opciones, las cuales, tres de ellas están 
construidas también a partir de funciones que se explicarán más adelante.

    La forma escrita de la función en la LibreriaFuncionesCodigo.h es: **void menu (int *opcion)***
    
    
- **Función de _Instrucciones_:**

    Es una de las funciones que se originan tras acceder al menú. En ella, simplemente se realiza la acción de colocarnos un texto explicativo sobre el juego y lo que nos puede llegar a ocurrir a nuestro 'personaje' a lo largo de la historia.

    La forma escrita de la función en la LibreriaFuncionesCodigo.h es: **void instrucciones (int *informacion)***

- **Función de _Nueva Partida_:**

    Es una de las funciones que se originan tras acceder al menú. En ella, le pedirán que escriba el nombre con el que desea guardar la partida y accederá al fichero con los nombres de las partidas y comprobar que no existe dicho nombre, pueden ocurrir tres casos: 

    1. Que se guarde correctamente y posteriormente se inicie el juego.
    2. Que de error porque ya hay una partida creada con dicho nombre y en este caso, debería haber escogido en el menú la opción '_Cargar Partida_'.
    3. Que no encuentre el archivo, donde se recogen los nombre las partidas, que se debería haber creado tras la advertencia inicial.

    La forma escrita de la función en la LibreriaFuncionesCodigo.h es: **void nueva_partida (partida datos[], char nombre_jugador[], int *numero_partidas)***

- **Función de _Cargar Partida_:**

   Es una de las funciones que se originan tras acceder al menú. En ella, le pedirán el nombre con el que guardo su partida, accederá al fichero con los nombres de las partidas y comprobar si existe dicho nombre, pueden ocurrir tres casos: 

    1. Que encuentre la partida con el nombre con el que la guardo y continuar el juego.
    2. Que de error porque no hay ninguna partida guardada con dicho nombre y por tanto, debería haber escogido en la menú la opción '_Nueva Partida_'.
    3. Que no encuentre el archivo, donde se recogen los nombre las partidas, que se debería haber creado tras la advertencia inicial.

     La forma escrita de la función en la LibreriaFuncionesCodigo.h es: **void cargar_partida (partida datos[], char nombre_jugador[], int *numero_partidas)***

- **Función de _Comprobar Ficheros_:**
