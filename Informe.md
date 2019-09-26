# Informe Final

##Integrantes
Natalia Maury
Joaquín Galván
Dante Moreno

## Introducción
Durante esta parte del ciclo, hemos visto diversas estrategias para solucionar problemas de manera eficiente utilizando estrategias como backtracking, fuerza bruta, divide y vencerás. Por ello, para el trabajo parcial se deberá realizar un algoritmo que solucione al problema de recortes o empaquetamiento de la forma más eficiente posible. Debido a que somos un grupo de 3 integrantes, dos integrantes deberán resolver el problema de empaquetamiento y uno de recortes o viceversa.

### Problema
Problema de empaquetamiento:  Consiste en, dada una serie de rectángulos de diferentes tamaños, ordenarlos de tal manera que se deje la mínima merma posible usando todas las figuras dadas.

Problema de recortes:

### Solución
Se transformará el problema de empaquetamiento o recortes en un problema de búsqueda para aplicar las técnicas de backtracking y fuerza bruta para resolverlo. Para ello, se utilizaran estructuras como listas, funciones recursivas, DFS, etc. 

### Objetivos
1. Objetivo General: Implementar un algoritmo que solucione de manera eficiente el problema de recortes o empaquetamiento
 * Objetivos específicos
- Diseñar la interfaz del proyecto
- Implementar los componentes y estructuras del algoritmo
- Calcular la complejidad del algoritmo

### Marco Teórico
Problema de búsqueda: Si un problema se puede definir como un espacio de estados, entonces se puede resolver aplicando las técnicas conocidas como backtraking y fuerza bruta. El espacio de estados está compuesto por tres tipos de estados: el estado inicial, los legales o soluciones posibles, y el estado objetivo que es el estado final. . Para hallar la solución de dichos estados es aplicar las técnicas de búsqueda que son fuerza bruta y backtraking. 

Fuerza Bruta: Esta es una de las técnicas aplicadas para resolver problemas en espacios de búsqueda. Fuerza Bruta prueba todas las opciones posibles para resolver el problema y aquí se mide la fuerza de la computadora. Se recomienda utilizar en problemas de menor escala porque se basa en probar todas las posibles opciones para resolver el problema. Por ello, si se aplica en un problema de una escala mayor, como probará todas las opciones para resolver el problema su compljidad en su peor caso aumentará. 

BackTraking: Es una técnica utilizada para resolver problemas que requieren un espacio de búsqueda. Esta técnica utiliza los legales para verificar si el estado es posible, y en caso sea continua recursivamente para ver si por ese estado se puede llegar al estado objetivo. En caso se llegue a un estado en el que no se llegará a la solución, regresa al estado anterior para probar siguiente estado. Se recomienda utilizar mayormente en problemas de mayor escala porque se basa en la recursividad para resolver el problema. Por ello, si se aplica en un problema de una escala menor o muy pequeña, por la recursividad hará que la complejidad del problema en su peor caso aumente. 

Problema Divide y Vencerás: Si un problema al divdirlo, los sub-problemas son iguales al problema inicial; entonces el problema inicial puede resolverse al resolver los sub-problemas. Para poder realizar esto, los sub-problemas deben ser resueltos de forma recursiva y luego combinarlos para poder resolver el problema inicial planteado.

### Análisis de complejidad
La complejidad algorítmica sirve para ver la eficiencia del algoritmo en diferentes casos. Para el proyecto, se calculará la complejidad algorítmica para el peor caso, conocida como la notación Big O.
- Algoritmo Galván:
- Algoritmo Dante:
- Algoritmo Natalia: O(m*n) //Falta todavia
