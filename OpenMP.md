Es una interfaz de programación de aplicaciones, es decir API, para la programación multiproceso de memoria compartida en múltiples plataformas. Las librerias que se pueden utilizar en lenguajes de programacion son C, C++ y Fortran.
Los codigos que se estarán presentando en este wiki se desarrollaron en C, por lo que primero se hará un pequeño tutorial sobre como se intsala OpenMP para C en Ubuntu 18.04.
La primera cosa por hacer es instalar el compilador de C gcc, el cual se instala con las siguientes instrucciones:
```ubunut
$ sudo apt update
$ sudo apt install build-essential
$ sudo apt-get install manpages-dev
```
Y para saber si se instaló correctamente escribe la siguiente linea de comando:
```ubunut
gcc --version
```
Después de eso ahora si se instala la libreria de OpenMP, lo cual se hace con la siguiente instuccion:
```ubunut
$ sudo apt-get install libomp-dev
```
Ahora para saber si la libreria se instaló correctamente se abre un archivo de con terminacion .c, ejemplo "hello.c", y copia el siguiente codigo de prueba (el codigo también se puede encontrar y descargar en la parte de códigos del repositorio):
```C
#include<stdio.h>
#include "omp.h"
#define NUM_THREADS 10

int main()
{
	omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
  {
  int ID =omp_get_thread_num();
  printf("Procesadores(%d)\n",ID);
  printf("Multiples(%d)\n",ID);
  printf("en accion(%d)\n",ID);
  }
}
```
Ahora, para compilar y correr este progama se necesitan las siguientes instrucciones:
```ubuntu
$ gcc -fopenmp hello.c
$ ./a.out
```
El resultado obtenido ser algo como lo siguiente:
![](https://github.com/SaulGh/Multiprocessors/blob/main/screenshot1.png)

Felicidades ya puedes empezar a programar usando OpenMP