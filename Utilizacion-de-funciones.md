En nuestro programa hemos utilizado un total de 6 funciones, las cuales están inicializadas en nuestra _LibreriaFuncionesCodigo.h_, y están desarrolladas en nuestra _LibreriaFuncionesCodigo.c_ donde se encuentra todo el código necesario para completar el juego. Se han elegido las siguientes funciones por que creemos que son las necesarias, que prácticamente cualquier juego necesita; entre ellas, por ejemplo, la función  de menú o la función de las instrucciones, pero también hay más que se explicarán a continuación:

- **Función de _Menú_:** 

    Es la primera función que se utiliza en todo nuestro programa, y en ella se nos da la opción de elegir entre cuatro posibles opciones, las cuales, tres de ellas están 
construidas también a partir de funciones que se explicarán más adelante.

    La forma escrita de la función en la LibreriaFuncionesCodigo.h es: **void menu (int *opcion)***
    
    
- **Función de _Instrucciones_:**

    Es una de las funciones que se originan tras acceder al menú. En ella, simplemente se realiza la acción de colocarnos un texto explicativo sobre el juego y lo que nos puede llegar a ocurrir a nuestro 'personaje' a lo largo de la historia.

    La forma escrita de la función en la LibreriaFuncionesCodigo.h es: **void instrucciones (int *informacion)***

- **Función de _Nueva Partida_:**

    Es una de las funciones que se originan tras acceder al menú. En ella, 
