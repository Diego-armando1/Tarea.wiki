Este proyecto implementa un método de Integración Numérica utilizando la Regla de Simpson 1/3 (Simple) para obtener una aproximación del valor de integrales definidas en un intervalo $[a, b]$. El código fuente está desarrollado en Scala 3, empleando funciones de orden superior para manejar las expresiones matemáticas.
Esta función contiene el núcleo del método de Simpson 1/3, aplicando la fórmula sobre un único intervalo.
<img width="622" height="118" alt="image" src="https://github.com/user-attachments/assets/ad6bcf45-d4b9-4918-af1a-aff37ee3ec78" />

Tipo de Parámetro f: Se utiliza el tipo Double => Double para que la función pueda recibir cualquier expresión matemática como parámetro.
Variable xMedio: Corresponde al punto medio del intervalo, $\bar{x} = \frac{a+b}{2}$

Función error
Esta función calcula la precisión del método de Simpson comparando el resultado obtenido con el valor esperado.
Fórmula Implementada (Error Absoluto):
El error se calcula como el valor absoluto de la diferencia entre el valor real y la aproximación, garantizando que el resultado sea siempre no negativo.
<img width="538" height="71" alt="image" src="https://github.com/user-attachments/assets/4a9c0e67-84cb-43b3-960a-3d89bab4c232" />

La implementación de la Regla de Simpson 1/3 en Scala 3, utilizando el enfoque de funciones de orden superior (Double => Double), ha demostrado ser un método altamente eficiente y preciso para la aproximación de integrales definidas.