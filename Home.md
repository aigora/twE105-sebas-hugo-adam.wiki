Welcome to the twE105-sebas-hugo wiki!
## *Explicación general del trabajo
 En este trabajo realizamos un programa que permite facilitar los cálculos de algunos de los temas de la asignatura de Física II, entre algunos de los temas de esta asignatura podemos encontrar Distribuciones discretas y continuas de cargas, Potencial eléctrico, Capacidad , Corriente eléctrica y circuitos.
El trabajo se divide en cinco librerías: main.c, FUNCIONES.c, FUNCIONES.h, Circuitos.c y Circuitos.h. Todas ellas se encuentran en el proyecto Trabajo.dev. En el main es donde se recoge toda la información de las cuatro librerías y se imprime en pantalla. Las librerías "FUNCIONES" recogen todas las funciones de los distintos ejercicios propuestos excepto de circuitos (que están en las librerías "Circuitos") debido a que su funcionamiento era distinto al de las otras.
## * Las funcionalidades de este programa.
 
###  1. Menú:
 Una vez compilado e iniciado el programa, el usuario podrá observar un menú donde tendrá la opción de escoger el tema que desea, también tendrá la opción de cerrar el programa.
  

###  2. Selección de tema:
 Dependiendo del tema seleccionado, el usuario elige el tipo de ejercicio de ese tema que desea realizar.

####   2.1.  Distribución discreta y continua de cargas:
 Si es seleccionada esta opción, va a tener que escoger que tipo de ejercicio quiere realizar, puede escoger entre los ejercicios de Ley de Coulomb, Campo eléctrico, Acción del campo eléctrico sobre cargas , Ley de Gauss o volver al menú principal. Al seleccionar el ejercicio, debe de seguir las instrucciones que le da el programa. Una vez finalizado el ejercicio, el programa le dará la opción al usuario de volver hacer otro ejercicio o volver al menú principal. 

####   2.2.Potencial eléctrico:
 Si es seleccionada esta opción, puede escoger entre Diferencia de potencial o Energía potencial electrostática o volver al menú principal. Al seleccionar el ejercicio, debe de seguir las instrucciones que le da el programa. Una vez finalizado el ejercicio, el programa le dará la opción al usuario de volver hacer otro ejercicio o volver al menú principal. 

####    2.3. Capacidad:
 Si es seleccionada esta opción, el usuario tendrá la opción de escoger entre Capacidad , Almacenamiento de la energía eléctrica o volver al menú de inicio. Al seleccionar el ejercicio, debe de seguir las instrucciones que le da el programa. Una vez finalizado el ejercicio, el programa le dará la opción al usuario de volver hacer otro ejercicio o volver al menú principal.
 
####    2.4. Corriente eléctrica y circuitos:
 Si es seleccionada esta opción, el usuario tendrá la opción de escoger entre Ley de Ohm, Potencia de un circuito eléctrico , Circuitos RC o volver al menú de inicio. Al seleccionar el ejercicio, debe de seguir las instrucciones que le da el programa. Una vez finalizado el ejercicio, el programa le dará la opción al usuario de volver hacer otro ejercicio o volver al menú principal. 

### 3. Cierre:
 Esta opción le permite cerrar el programa al usuario , esta opción solo se encuentra en el menú principal del programa.  

## * Tutorial:
#####     Menú Principal:

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(6).png)

##### 1. Opción de Distribución discreta y continua de cargas: 
 
![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(2).png)

Ejemplo de ejercicio de Ley de Coulomb:

En el debe introducir los siguientes valores: posición de las partículas y el lugar donde desee saber la fuerza, el valor de las tres cargas (Dos cargas que generan la fuerza y una de prueba). 
![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(8).png)

Ejemplo de ejercicio de Campo Eléctrico:

Primero el usuario debe de escoger que desea calcular(Campo o Carga o Fuerza) una vez seleccionado introduce los valores que le indique el ejercicio. A continuación tenemos un ejemplo si la opción escogida fue el campo: 

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(10).png)

Ejemplo de ejercicio de acción del campo eléctrico sobre cargas:

En el debe introducir los siguientes valores: posición de las partículas y el lugar donde actúa el campo, el valor de las dos cargas. 
![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(12).png)

Ejemplo de ejercicio de Ley de Gauss:

Primero el usuario debe de escoger la superficie que genera el campo(Esfera o Conductor de longitud infinita o plano infinito) una vez seleccionado, introduce los valores que le indique el ejercicio. A continuación tenemos un ejemplo si la opción escogida fue el Esfera:

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(14).png)


##### 2. Opción Potencial Electrico:
Al volver al menú inicial se escogió el 2.

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(16).png)


Ejemplo de diferencia de potencial:

En el debe introducir los siguientes valores: posición de las partículas y el lugar donde se calcula el potencial, el valor de las dos cargas.

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(18).png)

Ejemplo de Energía potencial electroestática:

Primero se introducen el número de cargas, luego se indica la posición de cada una de las cargas y el lugar donde se desea calcular la energía, por último se introducen los valores de las cargas.

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(21).png)

##### 3. Opción Capacidad:
Al volver al menú inicial se escogió el 3.

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(23).png)

Ejemplo de Capacidad:

Primero el usuario debe de escoger que desea calcular(Capacidad o Carga o Voltaje) una vez seleccionado introduce los valores que le indique el ejercicio. A continuación tenemos un ejemplo si la opción escogida fue el carga: 

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(25).png)

Ejemplo de Almacenamiento de energía eléctrica:

Primero se introducen el número de cargas, luego se indica la posición de cada una de las cargas y el lugar donde se desea calcular la energía, indicar la capacidad del condensador y el valor de las cargas indicadas.

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(27).png)

##### 4. Opción Capacidad:

Al volver al menú inicial se escogió el 4.

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(29).png)

Ejemplo de resistencia y Ley de Ohm:

Primero el usuario debe de escoger que desea calcular(Resistencia o Intensidad o Voltaje) una vez seleccionado introduce los valores que le indique el ejercicio. A continuación tenemos un ejemplo si la opción escogida fue el resistencia: 

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(31).png)

Ejemplo de Potencia en los circuitos:

Primero el usuario debe de escoger el lugar donde desea conocer su potencia (Resistencia o Conductor o FEM) una vez seleccionado introduce los valores que le indique el ejercicio. A continuación tenemos un ejemplo si la opción escogida fue el resistencia:

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(33).png)

Ejemplo de circuitos RC:

Primero el usuario debe de escoger el tipo de circuito que desea , después debe de colocar el valor del voltaje de la fuente, de las resistencias y de las capacidades dependiendo del circuito.

![](https://github.com/aigora/twE105-sebas-hugo-adam/blob/master/Images/2019-05-17%20(35).png)

## * Funciones utilizadas:
  En este programa se han implementado un gran número de fuciones, de las cuales se explicaran las mas importantes que son:
####  1. Vector unitario y distancias:
 Estas funciones permiten calcular el modulo de la distancia entre dos puntos seleccionados por el usuario. 
```
float vectorunitario1 (punto q1, punto p)
{
	float V1[2], u11, u12;
	int i;
	u11 = p.x-q1.x;
	u12 = p.y-q1.y;
	V1[0]=u11;
	V1[1]=u12;
	for (i=0; i<2; i++){
		printf (" %.2f\n", V1[i]);
	}
}
```
```
float distancia1 (punto q1, punto p)
{
	float r1;
	r1 = sqrt((p.x-q1.x)*(p.x-q1.x)+(p.y-q1.y)*(p.y-q1.y));
	return r1;
}
```

####  2. Vector de almacenamiento y energía :
 Esta función le permite al usuario (en ciertos ejercicios) escoger el numero de cargas que desea. Además nos permiter determinar el valor de la energía que generan estas cargas.
```
  float energia (punto p, punto q[30], int n, float Q[30])
{
	int i;
	float k=9E9, V[30], U[30];
	
	for (i=0; i<n; i++)
	{
		V[i] = (k*Q[i])/(sqrt((p.x-q[i].x)*(p.x-q[i].x)+(p.y-q[i].y)*(p.y-q[i].y)));
	}
	
	for (i=0; i<n; i++)
	{
		U[i] = (Q[i]*V[i])/2;
	}
	
	for (i=0; i<n; i++)
	{
		printf ("Energia potencial producido por la carga q%i sobre el punto: %.2f J.\n", i+1, U[i]);
	}
	
	float sum=0;
	for (i=0; i<n; i++)
	{
		sum += U[i];
	}
	printf ("Energia total: %.2f J.\n", sum);
}
```

####  3. Circuitos:
 Esta formado por tres funciones cada una para cada ejercicio, cada circuito está hecho con matrices de dimensiones 21x65 y dependiendo del circuito resulve un ejercicio diferente. 
Ejemplo de una función (Circuito 3):
``` 
void Intro_circuito3 (char circuito3[R][C])
{
	int i,j;
	float V,R1,R2,C1,I1,It,Q;
	for (i=0; i<R; i++)
	{
		for (j=0; j<C; j++)
		{
			if(i==0 || i==R-1)
			circuito3[i][j]='-';
			
			else if (j==0 || j==31 || j==C-1)
			circuito3[i][j]='|';
			
			else 
			circuito3[i][j]=' ';
		}
	}
```

####  4. "CAMPO":
 Esta función calcula el valor total de campo magnetico producido por cuantas cargas quiera el usuario en un punto seleccionado.
```
float CAMPO (punto q1, punto q2, punto p, float Q1, float Q2)
{
	float E1, E2, E11, E12, E21, E22, k=9E9, u11, u12, u21, u22;
	u11 = p.x-q1.x;
	u12 = p.y-q1.y;
	u21 = p.x-q2.x;
	u22 = p.y-q2.y;
	E11 = (((k*Q1)/(pow(sqrt((p.x-q1.x)*(p.x-q1.x)+(p.y-q1.y)*(p.y-q1.y)),2)))*u11)/(sqrt((p.x-q1.x)*(p.x-q1.x)+(p.y-q1.y)*(p.y-q1.y)));
	E21 = (((k*Q2)/(pow(sqrt((p.x-q2.x)*(p.x-q2.x)+(p.y-q2.y)*(p.y-q2.y)),2)))*u21)/(sqrt((p.x-q2.x)*(p.x-q2.x)+(p.y-q2.y)*(p.y-q2.y)));
	E12 = (((k*Q1)/(pow(sqrt((p.x-q1.x)*(p.x-q1.x)+(p.y-q1.y)*(p.y-q1.y)),2)))*u12)/(sqrt((p.x-q1.x)*(p.x-q1.x)+(p.y-q1.y)*(p.y-q1.y)));
	E22 = (((k*Q2)/(pow(sqrt((p.x-q2.x)*(p.x-q2.x)+(p.y-q2.y)*(p.y-q2.y)),2)))*u22)/(sqrt((p.x-q2.x)*(p.x-q2.x)+(p.y-q2.y)*(p.y-q2.y)));
	E1 = E11+E21;
	printf ("La componente i del campo total es: %.2f\n", E1);
	E2 = E12+E22;
	printf ("La componente j del campo total es: %.2f\n", E2);
	printf ("\nEl CAMPO ELECTRICO TOTAL producido por las dos cargas es:\n");
	printf ("(%.2f i, %.2f j) N/C", E1, E2);
}
```

## * Ficheros:
En este programa solo se utilizó un fichero, el cual es:

####  1. "datostrabojo.txt":
 Este fichero almacena todo el recorrido que realiza el usuario a lo largo del programa.
Ejemplo de fichero:
```
	FILE *f;
	
do{
	system ("cls");
	
	f = fopen("datostrabajo.txt", "w");
	if (f==NULL){
	printf ("No ha podido abrirse el fichero.\n");
	return -1;
	}
```



      
  
