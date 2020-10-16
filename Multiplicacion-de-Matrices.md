Una vez ya teniendo los conocimientos básicos de OpenMP se pueden utilizar en diferentes aplicaciones, como lo es la multiplicación de matrices. Es un buen uso de programación paralela, ya que como se sabe, la multiplicación de matrices es una operación extensiva, ya que se necesita sumar las multipliaciones de datos por lineas y columnas, como se puede ver en la siguiente imagen de ejemplo:

![](https://github.com/SaulGh/Multiprocessors/blob/main/multipl.gif)

Por lo que en una multiplicación, llamemosle ordenada, los tiempos de procesamiento se hacen mas lentos ya que los procesos se hacen en orden. Para mejorar el tiempo de procesamiento de los loops que se utilizan para calcular las sumas de los resultados se pueden utilizar dos algoritmos de optimizacion de ciclos, conocidos como "Unrolled" y "Unrolled and Jammed". Estos algoritmos son mayormente utilizados con arreglos bidimensionales que permite reducir de forma efectiva la ejecución de un ciclo. Basicuamente, optimizan cada iteración del ciclo para que se genere el valor del contador actual y un valor siguiente.

Primero, la forma de hacer una multiplicación de matrices en c es de la siguiente forma:
```C
#include <stdlib.h>
#include <stdio.h>
#include <omp.h>

int main(){
    FILE *fptr0;
    fptr0=fopen("matrix_u.txt","w");
    int n = 40;
    int matrix[n-1][n-1];
    float matrix2[n-1][n-1];
    int i,j,k;
    float t1, t2, tf;
    t1 = omp_get_wtime();
    
    for (i = 0; i < n; i++){
        for (j = 0; j < n; j++){
            matrix[i][j] = 1.0;
        }
    }
```
Primero se definen los nombres de las variables, el tamaño de las matrices y el valor dentro de cada elemento de la matriz.
```C
    for (i = 0; i < n; i++){
        for (j = 0; j < n; j++){
            matrix2[i][j]=0;
            for (k = 0; k < n; k++){
               matrix2[i][j]+=(matrix[i][k]*matrix[k][j]);
            }
         }
    }
```
Despues se hace la multimplicación de matrices, en este caso se multiplica la matriz por si misma haciendo la suma de la multimplicacion de los elementos de las filas y las columnas.
```C
    for (i = 0; i < n; i++)
    {
        for (j = 0; j < n; j++)
        {
            fprintf(fptr0, "%f ",matrix2[i][j]);
        }
        fprintf(fptr0, "\n");
    }
    t2 = omp_get_wtime();
    tf = t2 - t1;
    printf("Tiempo: (%f) segundos \n", tf);
    fclose(fptr0);
    return 0;
}
```
Y finalmente se imprimen los datos dentro de un archivo de texto que se definio al principio. El tiempo que se tarde en realizar la multiplicación de matrices depende del hardware de la computadora en donde se esté realizando, sin embargo con una matriz de 40x40 en mi caso tardo:
```
Tiempo: (0.004883) segundos
```
Para el caso de Unrolled y Unrolled and Jammed la parte de definicion e inicializacion de variable es la misma, lo que las diferencía es la forma de multiplicar las matrices. Para el método de Unrolled el programa quedaria de la siguiente forma:
```C
    for (i = 0; i < n; i++){
        for (j = 0; j < n; j+=2){
            matrix2[i][j]=0;
            for (k = 0; k < n; k++){
                matrix2[i][j]=(matrix[i][k]*matrix[k][j])+matrix2[i][j];
            }
        }
        for (j = 0; j < n; j+=2){
            matrix2[i][j+1]=0;
            for (k = 0; k < n; k++){
                matrix2[i][j+1]=(matrix[i][k]*matrix[k][j+1])+matrix2[i][j+1];
            }
        }
    }
```
Ya que utiliza dos ciclos for para realizar la operación. Uno en el que se multiplica el valor actual de la columna, y otro ciclo que toma el valor de la misma fila pero la columna siguiente. Después de eso se suman dos al contador de columnas para que no se empalmen o sobreescriban los valores. Y para este método el tiempo fue:
```
Tiempo: (0.004883) segundos
```
Por otro lado está el Unrolled and Jammed, el cual utiliza los mismos ciclos de columans y de filas, pero va sumando dos a las columnas. La diferencia con el método anterior es que solo utiliza un ciclo for para las columnas, pero dos instrucciones para realizar la optimizacion de iteraciones. El código quedaria de la siguiente forma:
```C
    for (i = 0; i < n; i++){
        for (j = 0; j < n; j+=2){
            matrix2[i][j]=0;
            matrix2[i][j+1]=0;
            for (k = 0; k < n; k++){
                matrix2[i][j]=matrix[i][k]*matrix[k][j]+matrix2[i][j];
                matrix2[i][j+1]=matrix[i][k]*matrix[k][j+1]+matrix2[i][j+1];
            }
        }
    }
```
Y con las mimsas condiciones el tiempo obtenido fue:
```
Tiempo: (0.003906) segundos
```
Con esto nos podemos dar cuenta que al ser procesos tan pequeños los tiempos de procesamiento no cambian tanto, pero se puede ver que el método Unrolled and Jammed en algunos casos puede optimizar los tiempos de ejecución. Sin embargo, no siempre este tipo de métodos de optimización son útiles para nuestra aplicación. Asi que se deben de probar ambos metodos y ver cual se adapta mejor a las necesiadades del programador. Todos los códigos se encuentran en el área de códigos del repositorio.