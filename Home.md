# Universidad Tecnica Particular de Loja 

![](https://www.utpl.edu.ec/manual_imagen/images/vertical/UTPL-INSTITUCIONAL-FC.png)

## Programacion a Objetos

Docente: Ingeniero Rene Elizalde  

Alumno: Jandri Giovanni Villavicencio

Fecha: 15/07/2021

Periodo: Abril 2021 – Agosto 2021 

### 1. Consultar a nivel de conceptos y ejemplos el uso de Interfaces en Java

* ¿Qué es una interfaz en java?

Una interfaz en su definición más sencilla se la puede establecer como un conjunto de métodos abstractos y propiedades constantes, además son parcialmente muy similares sintácticamente a una clase abstracta, en esta se pueden especificar uno o más métodos que no posean cuerpo es decir que solo sirven como modelo, diciéndonos así que es lo que debemos hacer pero no como hacerlo. 

Para implementar una interfaz, una clase debe proporcionar un cuerpo (implementación) para el método descrito por la interfaz. Cada clase es libre de determinar sus propios detalles de implementación. Dos clases pueden implementar la misma interfaz de diferentes formas, pero cada clase aún admite el mismo conjunto de métodos. Por lo tanto, el código con conocimientos de interfaz puede usar objetos de cualquier clase porque las interfaces de estos objetos son las mismas.

Una interfaz puede parecer similar a una clase abstracta, pero existen una serie de diferencias entre una interfaz y una clase abstracta:
* Todos los métodos de una interfaz se declaran implícitamente como abstractos y públicos
* Una clase abstracta no puede implementar los métodos declarados como abstractos, una interfaz no puede implementar ningún método (ya que todos son abstractos)
* Una interfaz no declara variables de instancia
* Una clase abstracta pertenece a una jerarquía de clases mientras que una interfaz no pertenece a una jerarquía de clases 

Forma general en la que se se construye una interfaz: 

![](https://i1.wp.com/dcodingames.com/wp-content/uploads/2020/03/clase_interfaz.fw_.png?w=1183&ssl=1)

### Ejemplos: 

La interfaz del siguiente ejemplo contiene 2 atributos constantes  en este caso NUMERO1 y NUMERO2. Se puede diferenciar que un atributo declarado como "final" y otro no, pues bien, aunque no se lo ponga, java nos lo incluye implícitamente, con lo cual, aunque o esté puesto, sigue siendo "final". También se pueden diferenciar 4 métodos. Esta establecido que los métodos de una interfaz deben ser "public" y "abstract", en este ejemplo no constan, ya que, como en el caso de los atributos, java nos pone los métodos "public" y "abstract" implícitamente.

![](http://1.bp.blogspot.com/-Wwrwmqqfn8E/UGxfK-Naf5I/AAAAAAAAAXg/Mn_WTUgmh5o/s400/Interfaces1.jpg)



