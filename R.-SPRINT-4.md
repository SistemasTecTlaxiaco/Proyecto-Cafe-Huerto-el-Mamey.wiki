## PRACTICA CASOS DE PRUEBA

### Prueba ciclomática

Definitivamente, la estructura de control que sigue la ejecución de un programa influye en la complejidad del mismo, es lógico saber que entre más decisiones tenga que evaluar la lógica para saber qué camino seguir, ésta se vuelve más difícil de analizar o entender.

### Número Ciclomático

Esta metodología propuesta por McCabe mide la complejidad de un programa tomando como referencia su grafo de control, la métrica de este método está basado en el número ciclomático V(G) que se define para un grafo dado, suponiendo que se tiene un grafo que corresponde al flujo de control de un programa, con e arcos, n nodos y c componentes conectados (normalmente, c es 1). La complejidad ciclomática de ese programa vendrá dada por la siguiente fórmula: 

* 𝑉(𝐺) = 𝑒 − 𝑛 + 2 ∗ 𝑝

El número ciclomático es el número mínimo de caminos necesario para construir cualquier otro camino presente en el grafo mediante combinaciones, entendiendo como camino una sucesión de nodos que puede recorrerse siguiendo arcos (o conexiones entre nodos) presentes en el grafo. Por ejemplo, en el grafo dirigido de la ilustración 2 donde e = 14, n = 11 se tiene una complejidad ciclomática de 6, es decir, V(G) = 14 – 12 + 2 * 1


![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/Sprint%203.png)

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/Grafo.png)
