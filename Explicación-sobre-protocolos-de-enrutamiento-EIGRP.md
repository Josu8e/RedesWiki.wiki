## IGRP
Interior Gateway Routing Protocol es un protocolo de enrutamiento desarrollado por Cisco, entre sus principales características se encuentra que considera el ancho de banda, el retardo, la carga y la confiabilidad para crear una métrica compuesta. Este enrutamiento envía el brocast de actualización cada 90 segundos y es el antecesor del EIGRP, actualmente IGRP se considera obsoleto.

este enrutamiento se basa en la métrica vector-distancia que se utiliza para el intercambio de información entre routers, con el este algoritmo se decide cual sera la mejor ruta de envío. Los parametros que se toman en cuenta para hacer el enrutamiento solo los siguientes:
* Retraso de envío
* Ancho de banda
* Fiabilidad
* Distancia administrativa

### Fórmula 
> (K1*Ancho de Banda) + (K2*Ancho de Banda)/(256-Distancia) + (K3*Retraso)*(K5/(Fiabilidad + K4)).

## EIGRP 
Es una versión mejorada de IGRP, la mayor diferencia entre su antecesor y esta nueva tecnología es que las propiedades de convergencia y eficacia de operación ha mejorado significativamente. Con el algoritmo difusor de actualización, que es el que utiliza este protocolo permite que los routers involucrados en la topología cambien y se actualicen al mismo tiempo, además no afecta a los otros routers en la topología cuando surgen cambios.

principales componente de este protocolo:
* Recuperación/Detección de vecino
* Protocolo de transporte confiable
* Máquina de estados finitos DUAL
* Módulos dependientes del protocolo






