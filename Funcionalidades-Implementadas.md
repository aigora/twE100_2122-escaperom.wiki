Respecto a las funcionalidades implementadas en este trabajo, son:
*  System cls

   Este tipo de funcionalidad lo hemos utilizado en el código para poder
*  Fflush
*  System pause
   
   Se utiliza en el programa para pausarlo hasta que el usuario pulse una tecla para poder continuar hasta el final.
   Vamos a ver un ejemplo de código con ese sistema:
 ```
printf("WARNING: Para que el juego funcione correctamente se debe crear en tu equipo un fichero / documento de texto llamado NOMBRES_PARTIDAS vacio\n");

    system("PAUSE");            //pausa del programa hasta que el usuario pulsa una tecla para continuar



    do
    {
        menu(&opciones);

        switch(opciones)
´´´
  
 

Tras el printf, lo que se va a hacer es pausar el programa y así tras el system ("PAUSE"), el programa continua con normalidad una vez que se de a una tecla para que siga.