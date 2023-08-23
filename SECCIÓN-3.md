Sistema Numérico Binario:
El sistema numérico binario es un sistema de numeración que utiliza solo dos símbolos, generalmente representados como 0 y 1. A diferencia del sistema decimal, que utiliza diez símbolos (0 al 9), el sistema binario se utiliza en electrónica y computación debido a la facilidad con la que se pueden representar estados de encendido/apagado, verdadero/falso o cualquier tipo de opción dicotómica. Las operaciones aritméticas en el sistema binario son relativamente simples, ya que se basan en sumas de potencias de 2.

Sistema Numérico Decimal:
El sistema numérico decimal es el sistema de numeración más comúnmente utilizado en el mundo cotidiano. Está basado en diez símbolos diferentes, del 0 al 9. Cada posición en un número decimal representa una potencia de diez, lo que facilita las operaciones aritméticas cotidianas.

Conversión Binario a Decimal:
La conversión de un número binario a decimal implica sumar las potencias de dos correspondientes a los dígitos binarios multiplicados por 2 elevado a la posición del dígito. Por ejemplo, para el número binario "1010":

c

1 * 2^3 + 0 * 2^2 + 1 * 2^1 + 0 * 2^0 = 8 + 0 + 2 + 0 = 10 (decimal)
Conversión Decimal a Binario:
Para convertir un número decimal a binario, se divide el número decimal entre 2 sucesivamente y se toman los residuos en orden inverso. Por ejemplo, 
13 / 2 = 6 residuo 1
6 / 2 = 3 residuo 0
3 / 2 = 1 residuo 1
1 / 2 = 0 residuo 1
Luego, se toman los residuos en orden inverso: 1101 (binario).

Palabra en el CPU:
En el contexto de un CPU (Unidad Central de Procesamiento), una "palabra" se refiere a la cantidad de bits que la CPU puede manejar a la vez en sus operaciones internas. En otras palabras, es el tamaño de los datos con los que el CPU trabaja en una sola operación. El tamaño de la palabra varía entre arquitecturas de CPU y puede ser 8 bits, 16 bits, 32 bits, 64 bits, etc. Una palabra de 8 bits puede representar 2^8 (256) valores distintos, mientras que una de 32 bits puede representar 2^32 (aproximadamente 4 mil millones) valores distintos. El tamaño de la palabra tiene un impacto en la capacidad de procesamiento y la cantidad de memoria que el CPU puede abordar eficientemente.