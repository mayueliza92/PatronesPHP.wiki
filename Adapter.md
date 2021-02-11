NIVEL DE APLICACIÓN: Objetos y clase<br>
DEFINICION: El objetivo del patrón Adapter es convertir la interfaz de una clase existente en la interfaz esperada por los clientes también existentes de modo que puedan trabajar de manera conjunta. Se trata de conferir a una clase existente una nueva interfaz para responder a las necesidades de los clientes.<br>
DONDE UTILIZARLO:- Para integrar en el sistema un objeto cuya interfaz no se corresponde con la interfaz requerida en el interior de este sistema. Para proveer interfaces múltiples a un objeto en su etapa de diseño.<br>
BENEFICIOS: - El patrón adapter ajusta la interfaz de uno de los dos componentes o clases para adaptarlo al otro, de modo que podamos usar los dos componentes sin tener que recurrir a la horrible solución de modificar el código interno de uno de ellos (nada como tener que mantener para siempre el código de un componente que tú no has escrito).<br>
INCONVENIENTES.-   El patrón adapter no deja de ser una mera capa que oculta un mal diseño inicial, por lo que si todos los componentes los hemos diseñado nosotros no sería lógico tener que recurrir a él.<br>
MODELADO:<br>
 ![](https://github.com/mayueliza92/PatronesPHP/blob/main/Estructurales/Adapter/imagen/modelo.png) <br> 
CÓDIGO 
Creación de nuestro adaptador<br>
 ![](https://github.com/mayueliza92/PatronesPHP/blob/main/Estructurales/Adapter/imagen/codigo1.png) <br> 
Creación de clase concreta implementando Documentos<br>
![](https://github.com/mayueliza92/PatronesPHP/blob/main/Estructurales/Adapter/imagen/codigo2.png) <br> 