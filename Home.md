# Workshop #4
## Índice
1. [Introducción](##introducción) 
2. [Sección 1](#sección-1) 
3. [Sección 2](#sección-2) 
4. [Conclusión](#conclusión)
## 1. Introduccion
Los requisitos presentados para el desarrollo del proyecto de un sistema de control mediante sensores para monitorear el nivel de un tanque industrial de fluidos químicos incluyen la necesidad de diseñar un indicador de nivel mediante LEDs.
Principalmente con cinco indicadores, denotados de la siguiente manera:

 - **H1** Nivel de llenado correcto.
 - **H2** Nivel de llenado demasiado bajo.
 - **H3** Nivel de llenado demasiado alto.
 - **H4** Tanque vacío.
 - **H5** Error.
 
En el tanque el cual tenemos que controlar su nivel cuenta con tres sensores denotados de la siguiente manera:
 - **B1** Sensor inferior.
 - **B2** Sensor medio.
 - **B3** Sensor superior.
 ## 2. Diseño
 Con los requerimientos establecidos, proponemos utilizar un PLC que recoja la información de los sensores. Este PLC procesará la información y activará los LEDs correspondientes. Para programar el PLC, emplearemos el lenguaje de programación en escalera (ladder). Antes de proceder con la programación, es esencial diseñar la lógica operativa. Para este propósito, emplearemos la lógica combinacional y nos apoyaremos en la herramienta de diseño electrónica Proteus.
### 2.1. Diseño circuito lógico
Para realizar el circuito logico podemos valernos de la logica combinacional para cada uno de los casos con la tabla de verdad que describe nuestras entradas y salidas, basandonos en el grafico que describe el comportamiento.

![Imagen Requisitos](https://github.com/LuisForeroM/Automatizacion-Workshop-4/blob/main/Imagen_tanques.png)

**Tabla de verdad**
| B1 | B2 | B3 |    H1    |    H2    |    H3    |    H4    |    H5    |
|----|----|----|----------|----------|----------|----------|----------|
| 0  | 0  | 0  |    0     |    0     |    0     |    1     |    0     |
| 0  | 0  | 1  |    0     |    0     |    0     |    0     |    1     |
| 0  | 1  | 0  |    0     |    0     |    0     |    0     |    1     |
| 0  | 1  | 1  |    0     |    0     |    0     |    0     |    1     |
| 1  | 0  | 0  |    0     |    1     |    0     |    0     |    0     |
| 1  | 0  | 1  |    0     |    0     |    0     |    0     |    1     |
| 1  | 1  | 0  |    1     |    0     |    0     |    0     |    0     |
| 1  | 1  | 1  |    0     |    0     |    1     |    0     |    0     | 

Como podemos observar, H1,H2,H3 Y H4 solo son uno en una condicion especifica que depende de los estados de los tres sensores, por lo que podemos encontrar la funcion booleana de cada uno directamente. 

 $$H1 = B1 \cdot B2 \cdot \overline{B3}$$
 
 $$H2 = B1 \cdot \overline{B2} \cdot B3$$
 
 $$H3 = B1 \cdot B2 \cdot B3$$
 
 $$H4= \overline{B1} \cdot \overline{B2} \cdot \overline{B3}$$
 
Para determinar los casos en los que H5 debe ser positivo, consideramos aquellos casos en los que es físicamente imposible. Esto ocurre cuando un sensor de nivel superior está activo (uno) y algún sensor de nivel inferior está inactivo (cero). Utilizando álgebra de Boole, expresamos estas condiciones y las sumamos para determinar los casos totales en los que H5 es igual a uno. En álgebra de Boole, la suma de estas expresiones se representa con un OR lógico, y la multiplicación con un AND lógico.
$$H5=(\overline{B1}\cdot \overline{B2} \cdot B3) +(\overline{B1}\cdot B2 \cdot \overline{B3})+ (\overline{B1}\cdot B2 \cdot B3)+ (B1 \cdot \overline{B2} \cdot B3) $$
$$H5=(\overline{B1}\cdot \overline{B2} )B3 +(\overline{B1}\cdot B2 \cdot) \overline{B3}+ (\overline{B1}\cdot B2 ) B3+ (B1 \cdot \overline{B2} )B3$$
$$H5= (\overline{B1} \cdot B2)(\overline{B3} +B3) + (\overline{B2} \cdot B3)(\overline{B1}+B1)$$
$$H5=(\overline{B1}\cdot B2)+(\overline{B2}\cdot B3)$$

Con las expresiones booleanas de cada una de las salidas, por medio de Proteus, podemos obtener el siguiente circuito lógico:

![](https://github.com/LuisForeroM/Automatizacion-Workshop-4/blob/main/Workshop%234.SVG)

## Diseño diagramas de escalera

Para el desarrollo de los diagramas de escalera, comenzamos con codesys, haciendo
