Respecto a las funcionalidades implementadas en este trabajo, son:
*  **System cls**

Es un tipo de funcionalidad utilizada para borrar la pantalla.
```
void menu(int *opcion)
{
	system("cls");  //Borrar pantalla

	printf("Bienvenido a EscapeROM\n");

	printf("Selecciona la opcion:\n");

	printf("Nueva partida   1\n");
	printf("Cargar partida  2\n");
	printf("Intrucciones    3\n");
	printf("Salir           4\n");

	fflush(stdin);

	scanf("%i", &*opcion);
}
```

*  **Fflush**

   Este tipo de funcionalidad se utiliza cuando antes deutilizar un _scanf_, queremos limpiar el valor dado previamente en ese _scanf_ para poder 
   introducir otro.
```
 printf("Prueba final:\nNo debe contestar mal mas 3 de las siguientes preguntas para sobrevivir.\n\n");

                            //pregunta 1
                            printf("¿Cual es el edificio mas alto del mundo actualmente?:\n");
                            printf("a - Empire State (EEUU)\n");
                            printf("b - Burj Khalifa (Arabia Saudi)\n");
                            printf("c - Torre Iberdrola (España)\n");

                            scanf(" %c", &rp);

                            if(rp == 'b')
                            {
                                printf("Respuesta correcta!\n\nSiguiente pregunta:\n");
                            }
                            else
                            {
                                printf("Respuesta incorrecta!\n\nSiguiente pregunta:\n");
                                error++;
                            }

                            //pregunta 2
                            fflush(stdin);
                            printf("¿Que comida es tradicional de España?:\n");
                            printf("a - Paella\n");
                            printf("b - Sushi\n");
                            printf("c - Hamburguesa\n");

                            scanf(" %c", &rp);
```

En este ejemplo de nuestro codigo se pude ver como hay preguntas sucesivas, en el primer caso no es neceario su uso ya que el buffer esta bacio, pero en lo siguientes casos se utiliza _flush_ para vaciar el buffer y asi poder utilizar correctamente el _scanf_.
*  **System pause**
   
   Se utiliza en el programa para pausarlo hasta que el usuario pulse una tecla para poder continuar hasta el final.
   Vamos a ver un ejemplo de código con ese sistema:
 ```
printf("WARNING: Para que el juego funcione correctamente se debe crear en tu equipo un fichero / documento de texto llamado NOMBRES_PARTIDAS vacio\n");

    system("PAUSE");            //pausa del programa hasta que el usuario pulsa una tecla para continuar



    do
    {
        menu(&opciones);

        switch(opciones)
```
Tras el** printf**, lo que se va a hacer es pausar el programa y así tras el system ("PAUSE"), el programa continua con normalidad una vez que se de a una tecla para que siga.