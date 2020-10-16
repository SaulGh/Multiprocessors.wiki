Una imagen informaticamente hablando es un arreglo bidimensional de datos, en el cual se guarda el valor numérico de cada pixel, es decir ahi tiene la informacion del valor de rojo, verde, y azul (RGB) que hará que dicho pixel se vea de un color especifico. Como se demuestra en la siguiente imagen:

![](https://github.com/SaulGh/Multiprocessors/blob/main/Pixel.jpg)


Como para cada pixel se tienen tres valores de color, los informaticos que trabajan con imagenes siempre tratan de transformar a escala de grises dicha imagen. Es más fácil trabajar en escala de grises, ya que solo se trabaja con un arreglo bidimensional pero con valores de 0 (numérico para el negro) a 255 (valor numérico para el blanco). Con estos cambios, la imagen toma valores promedio de cada pixel y los cambia a un valor numérico en ese rango de valores.

Hablando de programación, en C puedes hacer una solución de software leyendo los pixeles, como se habia mencionado, y asignando una variable a cada uno de los canales R, G, B como se puede observar en el siguiente fragmento de código:
```C
#include <stdio.h>
#include <stdlib.h>

int main()
{
    FILE *image, *outputImage, *lecturas;
    image = fopen("sample.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("img2_dd.bmp","wb");   //Imagen transformada
    unsigned char r, g, b;                     //Canales de pixeles
    unsigned char xx[54];
    for(int i=0; i<54; i++) {
      xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
```
En esta primera parte del código se obtiene la imagen, preferentemente se pide que sea una imagen .bmp, ya que la información que se maneja en estas imagenes son los datos del encabezado del archivo con los datos de ancho y alto, y posteriormente la informacion ya de cada pixel. El encabezado o cabecera es la parte que se extrae en el primer ciclo for y que se va a copiar posteriormente a la imagen de salida.
```C
    while(!feof(image)){                                        //Grises
       b = fgetc(image);
       g = fgetc(image);
       r = fgetc(image);

       unsigned char pixel = 0.21*r+0.72*g+0.07*b;
       fputc(pixel, outputImage);
       fputc(pixel, outputImage);
       fputc(pixel, outputImage);
    }

    fclose(image);
    fclose(outputImage);
    return 0;
}
```
Y en esta última parte del código ya es la que realiza la conversion de los datos de cada pixel utilizando una formula matemática para generar el valor numérico para el valor de esacala de grises. Las imagenes obtenidas son las siguientes:

![](https://github.com/SaulGh/Multiprocessors/blob/main/sample.bmp)
![](https://github.com/SaulGh/Multiprocessors/blob/main/img2_dd.bmp)

Para el compilador es fácil trabajar arreglos cunado son pocos elemntos, sin embargo cuando se trata de arreglos extensos de informacion es preferible utilizar el direccionamiento de memoria variable, esto tambien ayuda aoptimizar tiempos de procesamiento, sobre todo con imagenes como lo estamos utilizando en estos momentos. Por lo que se decidió hacer el mismo ejercicio de transformación de imagenes a escala de grises pero utilizando la función malloc. El programa queda de la siguiente forma:
```C
#include <stdio.h>
#include <stdlib.h>
int main()
{
    FILE *image, *outputImage, *lecturas;
    
    unsigned char* img = (unsigned char*)malloc(927361*3*sizeof(unsigned char));
    unsigned char* grey = (unsigned char*)malloc(927361*3*sizeof(unsigned char));
    image = fopen("sample.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("img3_dd.bmp","wb");    //Imagen transformada}

    unsigned char r, g, b;               //Pixel
    int j = 0;

    for(int i=0; i<54; i++) fputc(fgetc(image), outputImage);   //Copia cabecera a nueva imagen
    

    while(!feof(image)){
        *(img+j) = fgetc(image);
        j++;
    }
```
Se crean casi las mismas variables, sin embargo como se puede ver se crearon dos punteros que reservan espacio de memoria especifico para el tamaño de la imagen que utilizamos
```C
    for (int i = 54; i < 927361*3; i+=3)
    {
        r = *(img+i);
        g = *(img+i+1);
        b = *(img+i+2);

        unsigned char pixel = 0.21*r+0.72*g+0.07*b;

        *(grey+i) = pixel;
        *(grey+i+1) = pixel;
        *(grey+i+2) = pixel;
    }
```
Posteriormente se asignan a las variables los valores del apuntador obtenido de la imagen origina. Después se hace la operacion matemática para transformar a gris y finalmente se asigna ese valor de gris al puntero de la imagen de salida.
```C
    for (int i = 0; i < 927361*3; i++)
    {
        fputc(*(grey+i), outputImage);
    }
    free(img);
    free(grey);
    printf("Termino\n");
    fclose(image);
    fclose(outputImage);
    return 0;
}
```
Y el resultado obtenido es el siguiente:

![](https://github.com/SaulGh/Multiprocessors/blob/main/img3_dd.bmp)

El uso de la función malloc ayudará en las futuras aplicaciones de programación paralela para el trabajo con imagenes. Todos los codigos, imagenes de prueba e imagenes resultantes se encuentran en la parte de código del repositorio.