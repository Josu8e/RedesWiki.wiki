# OSPF(Open Shortest Path First):
Este protocolo utiliza el algoritmo de Dijkstra(tambien conocido como  SPF) para realizar el calculo de la mejor ruta entre dos nodos al minimizar un valor o metrica denomidada "costo", la cual toma en cuenta el ancho de banda de los dispositivos o routers y sus respectivas interfaces para cada enlace de la red.

Es el más adecuado para redes heterogenas grandes, ya que puede recalcular las rutas en muy poco tiempo cuando cambia la topología de la red. El camino óptimo encontrado en una etapa puede modificarse posteriormente si surge una solución mejor. 

Cada enrutador envia periódicamente la red con información de costos para sus nodos adyacentes en forma de una notificación de estado de enlace, esto permite a los enrutadores compilar tablas completas de conexiones de red y calcular la ruta de menor costo entre cualquiera de los dos nodos.