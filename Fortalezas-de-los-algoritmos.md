# OSPF(Open Shortest Path First):
Este protocolo utiliza el algoritmo de Dijkstra(tambien conocido como  SPF) para realizar el calculo de la mejor ruta entre dos nodos al minimizar un valor o metrica denomidada "costo", la cual toma en cuenta el ancho de banda de los dispositivos o routers y sus respectivas interfaces para cada enlace de la red.

Es el más adecuado para redes heterogenas grandes, ya que puede recalcular las rutas en muy poco tiempo cuando cambia la topología de la red. El camino óptimo encontrado en una etapa puede modificarse posteriormente si surge una solución mejor. 

Cada enrutador envia periódicamente la red con información de costos para sus nodos adyacentes en forma de una notificación de estado de enlace, esto permite a los enrutadores compilar tablas completas de conexiones de red y calcular la ruta de menor costo entre cualquiera de los dos nodos.

# EIGRP (Enhanced Interior Gateway Routing Protocol):

EIGRP utiliza el algoritmo de actualización por difusión (DUAL) para proporcionar la mejor ruta sin bucles y las mejores rutas de respaldo sin bucles, esto utilizando una metrica basada en valores como el ancho de banda y el retardo de los enlaces.

Este algoritmo además utiliza un mínimo de ancho de banda al implementar actualizaciones parciales e incrementales, por lo tanto, solo cuando se produce un cambio de topología se envía la información de enrutamiento. Esto hace que todos los enrutadores involucrados en un cambio de topología se sincronicen al mismo tiempo, los enrutadores que no se ven afectados por los cambios de topología no están implicados en el nuevo cálculo.

Una característica a destacar es la capacidad de ejecutar múltiples procesos de enrutamiento, se puede usar un solo proceso que ejecute IGRP y EIGRP, o utilizar múltiples procesos que ejecutan ambos, o usar un proceso que ejecute IGRP y otro para ejecutar EIGRP. Esto puede ayudar a personalizar el enrutamiento a un protocolo particular a medida que cambien las necesidades.

 