# _Para ingresar datos por teclado en Python:_

* _Utiliza la función **input()** para solicitar la entrada del usuario._
* _Almacena la entrada en una variable, tratándola siempre como una cadena._
* _Puedes utilizar la entrada almacenada en tu programa, teniendo en cuenta que es una cadena._

# _Ejemplo:_

> ### nombre = input("Ingrese su nombre: ")

> ### print("Hola, " + nombre + "!")

_Hay que recordar que debemos convertir la entrada a otros tipos (como entero o flotante) según sea necesario._

_Para convertir la entrada del usuario a otros tipos, como entero o flotante, puedes usar las funciones int() o float()._

# _Aquí hay ejemplos:_

> ### _edad_str = input("Ingrese su edad: ")_

> ### _edad = int(edad_str)_

_En este ejemplo, edad_str es la entrada del usuario almacenada como una cadena, y int(edad_str) convierte esa cadena a un valor entero._

# _Para convertir a flotante:_

> ### _altura_str = input("Ingrese su altura en metros: ")_

> ### _altura = float(altura_str)_

_Aquí, altura_str es la entrada del usuario como cadena, y float(altura_str) la convierte a un valor de punto flotante._

_Es importante tener en cuenta que estas conversiones pueden generar errores si la entrada del usuario no es compatible con el tipo al que estás intentando convertir. Por ejemplo, si el usuario ingresa "abc" cuando se espera un número, se producirá un error de tipo. Puedes manejar esto usando estructuras de control como try y except para gestionar posibles errores._

