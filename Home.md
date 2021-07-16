# Universidad Tecnica Particular de Loja 

![](https://www.utpl.edu.ec/manual_imagen/images/vertical/UTPL-INSTITUCIONAL-FC.png)

## Programacion a Objetos

Docente: Ingeniero Rene Elizalde  

Alumno: Jandri Giovanni Villavicencio

Fecha: 15/07/2021

Periodo: Abril 2021 – Agosto 2021 

### 1. Consultar a nivel de conceptos y ejemplos el uso de Interfaces en Java

***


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

### 2. Consultar a nivel de conceptos y ejemplos la implementación del principio de Interface segregation

***

* ¿Qué es el principio de Interface segregation?

El principio de segregación de la interfaz Por su traducción del ingles fue propuesto por primera vez por Robert C. Martin quien dijo algo más que curioso y de lo cual parte su definición "Los clientes no deben ser obligados a depender de interfaces que no utilizan". Entonces a partir de lo anteriormente dicho se puede definir como la priorización de la creación de múltiples interfaces específicas en lugar de una sola interfaz genérica. Debido a su aplicación, es más fácil mantener la arquitectura de desacoplamiento y más fácil de refactorizar y modificar.

Para comprender este principio, es clave comprender la función de la interfaz en el diseño orientado a objetos. La interfaz proporciona una capa de abstracción para ayudarnos a desacoplar los módulos. De esta forma, la interfaz define el comportamiento que nuestro código espera comunicar con otros módulos a través de un conjunto de métodos y propiedades.

### Ejemplo

En la siguiente problemática a analizar se observa que en el diagrama, hay varios clientes que emplean las operaciones de la clase OPS, por ejemplo suponemos que «Client1» solo utiliza «op1», «Client2» solo utiliza «op2» y «Client3» solo utiliza «op3».

Pero en este caso «Client1» dependerá involuntariamente de op2 y op3, aunque no los utilice realmente. Cada vez que se realice un cambio en OPS será necesario volver a compilar los tres clientes aunque no haya cambiado ninguno de los elementos a los que hace referencia, es decir prácticamente esta obligado a usarlos aunque no los necesite.

![](http://tech.tribalyte.eu/wp-content/uploads/2018/11/image1.png)

En código para la interfaz y para el Client1 se vería de la siguiente forma:

`public interface IOperationsService {
    boolean op1();
    string op2();
    void op3();
}
 
public class Client1 implements IOperationsService {
 
    @Override 
    public boolean op1(){
         //code
    }
 
    @Override
    public string op2(){
         throw new UnsupportedOperationException();
        }
 
    @Override
    public void op3(){
         throw new UnsupportedOperationException();
    }
}`

Para resolver este problema lo que se hace es separar las operaciones en varias interfaces, de este modo «Client1» solo dependerá de «C1Ops» y «op1», por lo que un cambio en «OPS» que no implique al «Client1» no afectará a su implementación y compilación.

La nueva interfaz quedara de la siguiente manera: 

`public interface IOperation1Service {
    boolean op1();
}
 
public interface IOperation2Service {
    string op2();
}
 
public interface IOperation3Service {
    void op3();
}`

Y el cliente solo va a implementar la interfaz que necesita: 

`public class Client1 implements IOperation1Service {    
    @Override 
    public boolean op1(){
         //code
    }
}`

### Bibliografía 

***

colaboradores de Wikipedia. (2020, 13 mayo). Interfaz (Java). Wikipedia, la enciclopedia libre. https://es.wikipedia.org/wiki/Interfaz_(Java)

Walton, A. (2020, 7 mayo). Interfaces en Java con Ejemplos. Java desde Cero. https://javadesdecero.es/intermedio/interfaces-ejemplos/

Garro, A. (2019, 18 mayo). Interfaces | Java. JAVA. https://www.arkaitzgarro.com/java/capitulo-18.html

Nieva, G. (2020, 24 marzo). Interfaces en Java. dCodinGames. https://dcodingames.com/interfaces-en-java/

Abellán, B. (s. f.). Interfaces. BlogsPot. Recuperado 16 de julio de 2021, de http://picarcodigo.blogspot.com/2012/10/interfaces.html

PRINCIPIOS S.O.L.I.D. - INTERFACE SEGREGATION. (2020, 20 noviembre). Tribalyte Technologies. https://tech.tribalyte.eu/blog-principios-solid-interface-segregation





