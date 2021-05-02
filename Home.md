# Gestores NoSQL – Neo4j
## Introducción: Revisión histórica de Neo4j
Base de datos NoSQL orientada a grafos. Almacena la información utilizando estructuras en grafo formadas por nodos y aristas.
<p align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/images/intro.PNG" alt="drawing" width="500" aling ="center"/>
</p>

## Introducción: ¿Quién y para qué se usa Neo4j?

Diferentes empresas internacionales utilizan Neo4j con diferentes objetivos:
*Ebay: para la logística de los servicios de entrega (planificación de
itinerarios).
* Airbnb: portal interno para que los empleados de la empresa puedan
explorar los datos de clientes y reservas.
* IBM: análisis de impacto o recomendaciones en tiempo real en base a
los datos.
* Otros usuarios: Microsoft, UBS, Walmart, NASA, etc.

## Arquitectura
En la versión actual, existen dos posibles arquitecturas, diferentes e independientes, para desplegar una base de datos basada en Neo4j:
1.  High Available Cluster: Es la arquitectura que ofrece desde sus
inicios Neo4j, que trata de garantizar al máximo la accesibilidad a
los datos aunque varios nodos caigan.
2.  Casual Cluster: introducida por primera vez en la versión 3.1 de
Neo4j, su principal objetivo es dotar de una mayor escalabilidad a la
base de datos y una mayor eficiencia de las operaciones de lectura
mediante la deslocalización de los nodos, que pueden estar
distribuidos en diferentes espacios geográficos.

### Arquitectura: High Available Cluster
* En arquitectura High Available Cluster,
un clúster está compuesto de una
instancia principal (máster) y cero o
más instancias secundarias (slave).
    - Todas las instancias, tanto la principal como las
secundarias, tienen una copia completa de toda
la base de datos creada con Neo4j.
    - Todas las instancias se comunican
constantemente con el resto para coordinarse y
conocer su estado (flechas verdes en la imagen).
<p align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/images/intro.PNG" alt="drawing" width="500" aling ="center"/>
</p>

