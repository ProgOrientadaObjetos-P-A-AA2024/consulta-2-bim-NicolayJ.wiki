# HERENCIA Y POLIMORFISMO EN PYTHON 

**Por:** Diego Nicolay Jiménez Carrión
***
## HERENCIA
La herencia es un proceso mediante el cual se puede crear una clase hija que hereda de una clase padre, compartiendo sus métodos y atributos. Además de ello, una clase hija puede sobrescribir los métodos o atributos, o incluso definir unos nuevos.


Para hacer esto, especifique el nombre de la clase padre en paréntesis después del nombre de la clase hija. La clase hija hereda todos los atributos y métodos de la clase padre, y también puede tener atributos y métodos propios. Por ejemplo:

![image](https://github.com/user-attachments/assets/0426f40d-8973-48ea-a431-89094944aa9f)

**¿Una clase puede heredar de varias clases?**


Sí, en Python, es posible tener una clase que herede de varias clases simultáneamente, lo que se conoce como herencia múltiple. La sintaxis para crear una clase con herencia múltiple consiste en especificar varios nombres de clases en los paréntesis después del nombre de la clase hija. La clase hija hereda atributos y métodos de todas las clases padre. Por ejemplo:


![image](https://github.com/user-attachments/assets/18a02bc9-4216-4ca7-9700-5fdfe4f06db9)

En este ejemplo, la clase Hija hereda atributos y métodos tanto de la clase Padre1 como de la clase Padre2.

**Ventajas de la Herencia**

1. Reutilización de Código:

_La herencia permite reutilizar el código existente. Si ya tienes una clase con funcionalidades deseadas, puedes crear una nueva clase que herede de ella y aprovechar sus métodos y atributos sin necesidad de reescribir el código._

2. Extensibilidad:

_Es fácil extender la funcionalidad de clases existentes. Puedes añadir nuevos métodos y atributos a una clase hija, o sobrescribir los métodos heredados para ajustarlos a nuevas necesidades._

3. Mantenimiento Simplificado:

_Al tener una estructura de clases bien organizada y reutilizable, el mantenimiento del código se vuelve más sencillo. Las modificaciones y mejoras en las clases padre se reflejan automáticamente en las clases hijas._

4. Estructura y Organización:

_La herencia permite organizar el código de manera jerárquica y lógica. Esto facilita la comprensión del código y su estructura, especialmente en proyectos grandes._


***

## POLIMORFISMO

El polimorfismo es uno de los pilares básicos en la [programación orientada a objetos](https://ellibrodepython.com/programacion-orientada-a-objetos-python), por lo que para entenderlo es importante tener las bases de la POO y la [herencia](https://ellibrodepython.com/herencia-en-python) bien asentadas.

El término polimorfismo tiene origen en las palabras poly (muchos) y morfo (formas), y aplicado a la programación hace referencia a que los objetos pueden tomar diferentes formas. ¿Pero qué significa esto?

Pues bien, significa que objetos de diferentes clases pueden ser accedidos utilizando el mismo interfaz, mostrando un comportamiento distinto (tomando diferentes formas) según cómo sean accedidos.

En lenguajes de programación como Python, que tiene tipado dinámico, el polimorfismo va muy relacionado con el [duck typing](https://ellibrodepython.com/duck-typing-python).

Sin embargo, para entender bien este concepto, es conveniente explicarlo desde el punto de vista de un lenguaje de programación con tipado estático como Java.

### Polimorfismo en Java

Vamos a comenzar definiendo una clase `Animal`.

![image](https://github.com/user-attachments/assets/2c5a9c1d-8fcb-4481-a7c2-34a980b0b028)


Y dos clases `Perro` y `Gato` que heredan de la anterior.

![image](https://github.com/user-attachments/assets/4cb40376-2ba4-4107-b82a-c62418bb2e41)

El polimorfismo es precisamente lo que nos permite hacer lo siguiente:

![image](https://github.com/user-attachments/assets/de6dc64c-7f28-4b2c-bf02-5ba12536370d)

El siguiente código es también correcto. Tenemos un array de `Animal` donde cada elemento toma la forma de `Perro` o de `Gato`.

![image](https://github.com/user-attachments/assets/63ba90fe-121c-48ea-b1d0-f9573a0726c2)

**AHORA EN PYTHON!!**

Podemos recrear el ejemplo de Java de la siguiente manera. Supongamos que tenemos un clase `Animal` con un método `hablar()`.

![image](https://github.com/user-attachments/assets/3f6e3f78-8b28-4b18-be5d-e86440499211)

Por otro lado tenemos otras dos clases, `Perro`, `Gato` que heredan de la anterior. Además, implementan el método `hablar()` de una forma distinta.

![image](https://github.com/user-attachments/assets/9aa76b44-f479-447e-93f1-ec657bebe54d)

A continuación creamos un objeto de cada clase y llamamos al método `hablar()`. Podemos observar que cada animal se comporta de manera distinta al usar `hablar()`.

![image](https://github.com/user-attachments/assets/bcd98582-06c0-4778-a2ce-90c4abc2b944)

En el caso anterior, la variable `animal` ha ido “tomando las formas” de `Perro` y `Gato`. Sin embargo, nótese que al tener tipado dinámico este ejemplo hubiera funcionado igual sin que existiera herencia entre `Perro` y `Gato`


***
### BIBLIOGRAFIA
https://ellibrodepython.com/herencia-en-python

https://atareao.es/pyldora/la-herencia-en-python/

https://ellibrodepython.com/polimorfismo-en-programacion