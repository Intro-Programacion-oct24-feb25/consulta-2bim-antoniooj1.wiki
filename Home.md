### Recursividad
Recursion es concepto de programación que significa que una función se llama a sí misma. Las funciones recursivas se pueden utilizar para resolver ciertas tareas de manera elegante.

Cada vez que una función se llama a sí misma ocurre un paso de recursión. La base de la recursividad se da cuando los argumentos de la función hacen que la tarea sea tan básica que la función no realiza más llamadas.

Una estructura de datos es una estructura de datos que se puede definir utilizándose a sí misma.
Por ejemplo, la lista enlazada se puede definir como una estructura de datos que consiste en un objeto que hace referencia a una lista (o nulo).
Cuándo usar la recursividad
Si bien la recursividad puede sustituir bucles, en el ámbito laboral no es muy utilizada debido al alto consumo de memoria y el riesgo de errores críticos. Sin embargo, es útil en algoritmos de búsqueda y ordenación.

## Ejemplo: Factorial de un número
Método iterativo: Usa un bucle para multiplicar los números sucesivos.
Método recursivo: Se llama a sí mismo hasta llegar al caso base (n = 0).
Pila de Recursión
La memoria se divide en cuatro segmentos: código, datos, montículo y pila. Al llamar a una función, se almacenan en la pila sus variables locales y parámetros. En funciones recursivas, cada nueva llamada genera una nueva entrada en la pila, hasta que la recursión finaliza y se liberan los datos en orden inverso.

Este mecanismo permite la ejecución de la recursión, pero un mal control puede causar desbordamiento de pila y fallos en el programa.
### Bibliografia:
JavaScript.info. (s.f.). Recursión y pila. -----https://es.javascript.info/recursion#:~:text=Recursion%20es%20concepto%20de%20programaci%C3%B3n,ocurre%20un%20paso%20de%20recursi%C3%B3n.

Netmentor. (s.f.). Recursividad en programación. https://www.netmentor.es/entrada/Recursividad-programacion
