### Capitulo 2 Direccionamiento de memoria

Este capitulo trata sobre temas de direccionamiento. afortunadamente, un sistema operativo no esta obligado a realizar un seguimiento de la memoria física por si solo; los microprocesadores actuales incluyen varios circuitos de hardware para hacer que la gestión de memoria sea más eficiente y robusta para que los errores de programación no puedan causar accesos inadecuados a la memoria fuera del programa.

Como en el resto de este libro, ofrecemos detalles en este capitulo sobre cómo los microprocesadores 80x86 direccionan los chips de memoria y como linux usa los circuitos de direcciones disponibles. esperamos que descubra, que cuando conozca los detalles de implementación la plataforma más popular de linux, comprenderá mejor la teoría general de la paginación y cómo investigar la implementación en otras plataformas.

este es el primero de tres capítulos relacionados con la gestión de memoria; El capitulo 8 analiza cómo el kernel se asigna la memoria principal así mismo, mientras que el capitulo 9 considera como se asignan las direcciones lineales a los procesos.

#### Direcciones de memoria
Los programadores se refieren casualmente a una dirección de memoria como la forma de acceder al contenido de una celda
de memoria.Pero cuando se trata con microprocesadores 80x86, tenemos que distinguir tres tipos de direcciones:
- Dirección lógica:
Incluidas en la instrucciones del lenguaje maquina para especificar la dirección de un operando o de una instrucción.
Este tipo de dirección incorpora la conocida arquitectura segmentada de 80x86 que obliga a los programadores de MS-DOS y Windows a dividir sus programas en segmentos. Cada dirección logica consta de un segmento (segment) y un desplazamiento (offset) que denota la distancia desde el segmento inical hasta la dirección real.

- Dirección lineal(tambien conocido como dirección virtual ):



