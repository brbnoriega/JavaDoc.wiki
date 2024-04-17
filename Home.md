**Hola! Esta es mi JavaDoc wiki! **

Comencemos con un poquito de **historia **sobre Java...

James Gosling, Patrick Naughton, Chris Warth, Ed Frank y Mike Sheridan concibieron Java en
Sun Microsystems en 1991. A este lenguaje se le llamó inicialmente “Oak” pero se le renombró “Java”
en 1995. Sorpresivamente, ¡Internet no fue el objetivo original de Java! La motivación principal,
en cambio, fue la necesidad de un lenguaje que fuera independiente de la plataforma y que pudiera
emplearse para crear un software que estuviera incrustado en varios dispositivos electrónicos para
uso del consumidor, como tostadoras, hornos de microondas y controles remotos...

Internet puso a Java en el primer plano de la programación, y Java, a su vez, ha tenido
un profundo efecto en Internet. La razón es muy simple: Java expande el universo de los objetos
que pueden desplazarse libremente por el ciberespacio. 

En una red hay dos categorías muy amplias de objetos que se transmiten entre el servidor y su computadora personal: 
información pasiva y programas dinámicos y activos. Por ejemplo, cuando lee su correo electrónico está viendo datos
pasivos. Aunque descargue un programa, el código de éste sólo contendrá datos pasivos hasta que lo
ejecute. Sin embargo, es posible transmitir a su computadora un segundo tipo de objeto: un programa
dinámico, que se autoejecute. Este tipo de programa constituye un agente activo en la computadora
cliente, pero es iniciado por el servidor. Por ejemplo, el servidor podría proporcionar un programa para
desplegar apropiadamente los datos que está enviando.

Ahora bien hablemos de como resuelve java los temas de seguridad y portabilidad.
La salida de un compilador de Java no es un código ejecutable, sino un código de bytes.
El código de bytes es un conjunto altamente optimizado de instrucciones diseñado para que sea ejecutado
por el sistema de Java en tiempo de ejecución. A dicho sistema se le denomina máquina virtual de Java
(Java Virtual Machina, JVM), es decir, la máquina virtual de Java es un intérprete de código de bytes.
Esto puede resultarle un poco sorprendente. Como sabe, la mayor parte de los lenguajes modernos,
como C++, están diseñados para la compilación, no la interpretación (sobre todo debido a problemas de
desempeño). 

Sin embargo, el hecho de que un programa de Java se ejecute en la JVM ayuda a resolver
los principales problemas relacionados con los programas descargados en Internet. He aquí por qué.
La traducción de un programa de Java en código de bytes facilita la ejecución de un programa
en una gran variedad de entornos. La razón es sencilla: sólo la máquina virtual de Java necesita
implementarse en cada plataforma. Una vez que existe el paquete en tiempo de ejecución para un
sistema dado, cualquier programa de Java puede ejecutarse en él. Recuerde que, a pesar de que los
detalles de la JVM serán diferentes entre plataformas, todas las JVM comprenden el mismo código
de bytes de Java. Si se compilara un programa de Java en código nativo, entonces tendrían que existir
diferentes versiones del mismo programa para cada tipo de CPU conectado a Internet. Claro está que
ésta no es una solución factible. Por lo tanto, la interpretación del código de bytes es la manera más
fácil de crear programas realmente portables.

El hecho de que un programa de Java sea interpretado ayuda también a que sea seguro. Debido a
que la ejecución de todos los programas de Java está bajo el control de la JVM, ésta puede contener
al programa y evitar que genere efectos colaterales fuera del sistema. La seguridad se mejora también
con ciertas restricciones del lenguaje.

Por lo general, cuando se interpreta un programa, éste se ejecuta de manera sustancialmente más lenta
de lo que lo que se ejecutaría si se compilara en código ejecutable. Sin embargo, con Java la diferencia
entre ambos códigos no es muy grande: el uso de un código de bytes permite que el sistema de Java en
tiempo de ejecución ejecute el programa mucho más rápido de lo que se esperaría.
Aunque Java se diseñó para la interpretación, técnicamente nada impide que compile al vuelo el
código de bytes en código nativo. Por tal motivo, Sun empezó proporcionando su tecnología HotSpot
poco después del lanzamiento inicial de Java. HotSpot proporciona un compilador JIT (Just In Time,
justo a tiempo) para el código de bytes. 

Cuando un compilador JIT es parte de la JVM compila, en tiempo real, el código de bytes en código ejecutable, parte por parte, 
de acuerdo con la demanda. Es importante comprender que no es posible compilar todo un programa de Java en código 
ejecutable de una sola vez debido a que Java realiza varias comprobaciones que sólo pueden realizarse en tiempo de
ejecución. En cambio, el JIT compila el código conforme se requiera durante la ejecución. Más aún,
no todas las secuencias del código de bytes están compiladas (sólo aquéllas que se beneficiarán con la
compilación). El código restante simplemente se interpreta. Sin embargo, el método de justo a tiempo
proporciona, de cualquier modo, una importante mejora en el desempeño. Aunque la compilación
dinámica se aplica al código de bytes, las características de portabilidad y seguridad todavía aplicarán,
pues el sistema en tiempo de ejecución (el cual realiza la compilación) estará aún a cargo del entorno de
ejecución.


