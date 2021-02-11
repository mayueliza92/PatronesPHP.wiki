## Descripción de 6 patrones de diseño
### DE CREACIÓN O CONSTRUCCIÓN
> Los patrones de construcción tienen como objetivo organizar la creación de objetos. Son un total de cinco: Abstract Factory, Builder, Factory Method, Prototype y Singleton, los cuales dos de ellos se analizarán.<br> 
### **Factory Method (Método de fabricación)** <br> 
NIVEL DE APLICACIÓN: Clase <br> 
DEFINICION: Define una interfaz para crear un objeto, pero deja que sea las subclases quienes decidan que clase instanciar. Permite que una clase delegue en sus subclases la creación de objetos. El objetivo del patrón Factory Method es proveer un método abstracto de creación de un objeto delegando en las subclases concretas su creación efectiva. <br> 
DONDE UTILIZARLO:- Cuando una clase no pueda prever la clase de objetos que debe crear.
-Cuando una clase quiere que sean sus subclases quienes especifiquen los objetos que ésta crea.
-cuando las clases delegan la responsabilidad en una de entre varias clases auxiliares, y queremos localizar qué subclase de auxiliar concreta es en la que se delega <br> 
BENEFICIOS: * Elimina la necesidad de instanciar de forma explícita los objetos que se van a utilizar.
* Es fácilmente extensible ya que la arquitectura queda abierta a desarrollos horizontales con nuevas clases que extiendan a la factoría y a la familia de productos. Respondiendo de esta manera al principio SOLID de Open/Close. <br> 
INCONVENIENTES.-  Los clientes pueden tener que heredar de la clase Creador simplemente para crear un determinado objeto ProductoConcreto. La herencia está bien cuando el cliente tiene que heredar de todos modos de la clase Creador, pero si no es así estaría introduciendo una nueva vía de futuros cambios.<br> 
MODELADO:<br>
``
 
CÓDIGO:
Se crea la interfaz 
 
Crea las clase concreta implementando la interfaz se creó
 
 
Cree una fábrica para generar un objeto de clase concreta basado en información dada. 
 

Singleton 
NIVEL DE APLICACIÓN: Objetos
DEFINICION: Utilizaremos el patrón Singleton cuando por alguna razón necesitemos que exista sólo una instancia (un objeto) de una determinada Clase. Este patrón involucra una sola clase que es responsable de crear un objeto mientras se asegura de que solo se cree un objeto. Esta clase proporciona una forma de acceder a su único objeto al que se puede acceder directamente sin necesidad de crear una instancia del objeto de la clase.
DONDE UTILIZARLO:- Cuando deba haber exactamente una instancia de una clase, y ésta debe ser accesible a los clientes desde un punto de acceso conocido

BENEFICIOS: - El uso del patrón Singleton ofrece a su vez la posibilidad de dejar de utilizar variables globales.
-Garantizar que una clase tenga una única instancia.y Proporcionar un punto de acceso global a dicha instancia.
INCONVENIENTES.-   El patrón Singleton puede enmascarar un mal diseño, por ejemplo, cuando los componentes del programa saben demasiado los unos sobre los otros.
MODELADO:
 
CÓDIGO
Crea una clase Singleton con su método estático .
 
## ESTRUCTURALES
Adapter
NIVEL DE APLICACIÓN: Objetos y clase
DEFINICION: El objetivo del patrón Adapter es convertir la interfaz de una clase existente en la interfaz esperada por los clientes también existentes de modo que puedan trabajar de manera conjunta. Se trata de conferir a una clase existente una nueva interfaz para responder a las necesidades de los clientes.
DONDE UTILIZARLO:- Para integrar en el sistema un objeto cuya interfaz no se corresponde con la interfaz requerida en el interior de este sistema. Para proveer interfaces múltiples a un objeto en su etapa de diseño.
BENEFICIOS: - El patrón adapter ajusta la interfaz de uno de los dos componentes o clases para adaptarlo al otro, de modo que podamos usar los dos componentes sin tener que recurrir a la horrible solución de modificar el código interno de uno de ellos (nada como tener que mantener para siempre el código de un componente que tú no has escrito)..
INCONVENIENTES.-   El patrón adapter no deja de ser una mera capa que oculta un mal diseño inicial, por lo que si todos los componentes los hemos diseñado nosotros no sería lógico tener que recurrir a él.
MODELADO:
 
CÓDIGO 
Creación de nuestro adaptador
 
Creación de clase concreta implementando Documentos
 
BRIDGE
NIVEL DE APLICACIÓN: Objeto
DEFINICION:  es un patrón de diseño estructural que te permite dividir una clase grande, o un grupo de clases estrechamente relacionadas, en dos jerarquías separadas (abstracción e implementación) que pueden desarrollarse independientemente la una de la otra..
DONDE UTILIZARLO: Utiliza el patrón Bridge cuando quieras dividir y organizar una clase monolítica que tenga muchas variantes de una sola funcionalidad (por ejemplo, si la clase puede trabajar con diversos servidores de bases de datos).
BENEFICIOS: - Elimina la necesidad de instanciar de forma explícita los objetos que se van a       utilizar
-	Principio de abierto/cerrado. Puedes introducir nuevas abstracciones e implementaciones independientes entre.
INCONVENIENTES  Conforme más crece una clase, más difícil resulta entender cómo funciona y más tiempo se tarda en realizar un cambio. Cambiar una de las variaciones de funcionalidad puede exigir realizar muchos cambios a toda la clase, lo que a menudo provoca que se cometan errores o no se aborden algunos de los efectos colaterales críticos..
MODELADO:
 
## COMPORTAMIENTO
Command
NIVEL DE APLICACIÓN: Objeto
DEFINICION: El patrón de comando es un patrón de diseño basado en datos y se incluye en la categoría de patrón de comportamiento. Una solicitud se envuelve debajo de un objeto como comando y se pasa al objeto invocador. El objeto invocador busca el objeto apropiado que puede manejar este comando y pasa el comando al objeto correspondiente que ejecuta el comando.
•	Cliente
•	Invocador
•	Comando (Interfaz)
•	Receptor
.DONDE UTILIZARLO: Cuando hay más de un objeto que puede manejar una petición y el manejador no se conoce sino que debería determinarse automáticamente. Cuando se quiere enviar una petición a un objeto entre varios sin especificar explícitamente el receptor. 
BENEFICIOS: - Bajo acoplamiento del código especialmente si estamos trabajando con Symfony ya que los comandos recibirán las clases a utilizar mediante inversión de dependencias, consiguiendo que realizar cambios sea una tarea prácticamente inmediata.
Reutilización, gracias a que nuestros comandos podremos emplearlos en cualquier parte del código.
INCONVENIENTES  La pega más habitual que podemos encontrarnos al implementar este patrón es que el número de clases de nuestro proyecto se verá incrementada, especialmente si la información a los comandos las pasamos mediante clases DTO’s lo cual hará necesaria una adecuada organización de los archivos para no volvernos locos..
MODELADO:
 
Strategy
NIVEL DE APLICACIÓN: Objeto
DEFINICION: Es un patrón de diseño de comportamiento que te permite definir una familia de algoritmos, colocar cada uno de ellos en una clase separada y hacer sus objetos intercambiables.
.DONDE UTILIZARLO: Utiliza el patrón Strategy cuando quieras utiliza distintas variantes de un algoritmo dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de ejecución. Utiliza el patrón Strategy cuando tengas muchas clases similares que sólo se diferencien en la forma en que ejecutan cierto comportamiento. 
BENEFICIOS: - Puedes intercambiar algoritmos usados dentro de un objeto durante el tiempo de ejecución..
 Puedes aislar los detalles de implementación de un algoritmo del código que lo utiliza.
INCONVENIENTES   Si sólo tienes un par de algoritmos que raramente cambian, no hay una razón real para complicar el programa en exceso con nuevas clases e interfaces que vengan con el patrón. Los clientes deben conocer las diferencias entre estrategias para poder seleccionar la adecuada.
MODELADO
 
CÓDIGO
 
