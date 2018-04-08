# Paradigmas de Programacion
![Imagen UTPL](https://www.utpl.edu.ec/riutpl/wp-content/uploads/2017/03/logo-utpl-color-2.png)

Es una coleccion de patrones conceptuales que moldean la forma de razonar sobre problemas, de formular soluciones y de estructurar programas.
Los paradigmas fundamentales estan asociados a determinados modelos de computo, tambien se asocian a un estilo de prograacion adecuado los cuales a menudo suelen implementar de forma parcial varios paradigmas.

##Tipos de Paradigmas de Programacion

### Programacion Imperativa
En este paradigma un programa es una secuencia finita de instrucciones, que se ejecutan una tras otra.
Los datos utilizados se almacenan en la memoria principal y se referencian utilizando variables.

Ejemplo:
lee (x)  lee(y)   resultado= escribir x+y
*lenguajes que utilizan este paradigma:Pascal,Ada,Coboly Fortran*

###Programacion Funcional

En este paradigma todas las sentencias son funciones en el sentido matemático del término. Un programa es una función que se define por composición de funciones más simples.

El computador evaluara las funciones:
predecesor(x)=x-1, si x>0 sucesor(x)=x+1 suma(x,0)=x
suma(x, y)=sucesor(suma(x, predecesor(y)))
*Lenguajes que utilizan este paradigma: LISP*

###Programacion Logica

En este paradigma un programa consiste en declarar una serie de hechos los cuales son elementos conocidos, relación de objetos concretos y  las reglas que consisten en una relación general entre objetos que cumplen unas propiedades y luego preguntar por un resultado.

Ejemplo:
Mujer(Marta) Mujer(Laura)
Padres(Rosa, Carlos, Pilar) Padres(Marta, Carlos, Pilar) 
Hermanas(X, Y):- mujer(X), mujer(Y), padres(X, P, M), padres(Y, P, M)
*lenguajes que utilizan este paradigma: Prolog*

###Programacion orientada a objetos

Un lenguaje de programación orientado a objetos puede ser tanto imperativo como funcional o lógico. 
Lo que la caracteriza es la forma de manejar la información que está basada en tres conceptos:

* Clase: Tipo de dato con unas determinadas propiedades y una determinada funcionalidad (ejemplo: clase ‘persona’).
* Objeto:Entidad de una determinada clase con un determinado estado (ejemplo: ‘Pedro’, ‘Sonia’, ...).
* Herencia:Propiedad por la que es posible construir nuevas clases a partir de clases ya existentes (ejemplo: la clase ‘persona’ podría construirse a partir de la clase ‘ser vivo’).
*lenguajes que utilizan este paradigma: Java, C++.

## Bibliografia *APA*

avier, J., & Sala, R. (n.d.). INTRODUCCIÓN A LA PROGRAMACIÓN. TEORÍA Y PRÁCTICA. Retrieved from https://s3.amazonaws.com/academia.edu.documents/38609102/introduccion_a_la_programacion_teoria_y_practica.pdf?AWSAccessKeyId=AKIAIWOWYYGZ2Y53UL3A&Expires=1523234800&Signature=zaRx%2FIz677P8Nb%2FwrJYRT61a3RM%3D&response-content-disposition=inline%3B filename%3DIntroduccion_a_la_Programacion._Teoria_y.pdf
Cesar Vaca Rodriguez. (2011). Paradigmas de Programacion, 69. Retrieved from https://www.infor.uva.es/~cvaca/asigs/docpar/intro.pdf














