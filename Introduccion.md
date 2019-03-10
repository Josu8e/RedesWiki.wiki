# Enrutamientos OSPF y IGP
## Autores
* Josue Esquivel
* Jose Herrera
* Julio Montano
* Kevin López Ubau 

## Ejemplos de implementación

Ejemplo para **EIGRP**, para la implementación de la configuración del algoritmo EIGRP se utilizaría en redes en las que por ejemplo se tienen dispositivos únicamente de marca Cisco, además también se utiliza en casos en los que no se espera gran escalabilidad de la red, no se tiene un consultor experto en redes ya que el algoritmo EIGRP es relativamente mucho más fácil de configurar comparado con el OSPF, otro de los aspectos es que el EIGRP no requiere mucha capacidad de procesamiento, por lo que viene bien cuando se tiene un presupuesto limitado.

Ejemplo para **OSPF**, en este caso un ejemplo sería en el que se poseen dispositivos de hardware de diferentes proveedores o de uno solo, si se espera gran escalabilidad en la red, y también en donde se espera jerarquía de áreas en la red, además en donde se tiene un buen presupuesto para el equipo ya que el OSPF es un algoritmo que realiza operaciones que requieren gran capacidad de procesamiento. Si se utiliza MLPS como tecnología WAN es mejor OSPF ya que este tiene soporte con CSPF.  


