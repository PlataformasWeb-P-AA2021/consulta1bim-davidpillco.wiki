# Gestores NoSQL – Neo4j
## Introducción: Revisión histórica de Neo4j
Base de datos NoSQL orientada a grafos. Almacena la información utilizando estructuras en grafo formadas por nodos y aristas.
<p align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/images/intro.PNG" alt="drawing" width="500"/>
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
    - Las instancias secundarias se comunican con la principal para obtener actualizaciones de los datos (flechas azules en la imagen).
    - Las lecturas se pueden hacer sobre cualquier instancia, garantizando la accesibilidad (disponibilidad).
<p align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/images/arquitectura.PNG" alt="drawing" width="300">
</p>

* En caso de que la instancia principal deje de estar operativa, el resto de instancias votan para determinar cuál va a ser, de entre ellas, la nueva instancia principal.

    - En caso de que se prevean empates, pueden crearse instancias de desempate de
votos (arbitrer). Esta instancia no contiene réplicas de los datos.

### Arquitectura: Casual Cluster
* En la arquitectura Casual Cluster existen dos tipos de componentes:

    - Core Servers: su principal cometido es el de salvaguardar los datos, siguiendo el protocolo Raft (_https://raft.github.io/_). De esta forma, la escritura de datos recibida por parte de una aplicación cliente se propaga desde un Core Server al resto, y se considera exitosa si, al menos, la mitad más uno de los Core Servers la ha efectuado con éxito.
    - Read replicas: el cometido de estas réplicas es el de escalar la carga de trabajo de las operaciones de lectura. Contienen réplicas de los datos almacenados en los Core Servers, y pueden recibir peticiones de lectura por parte de los clientes. Cada determinado tiempo (usualmente, milisegundos), lanzan una petición asíncrona a un Core Server para recibir una copia actual de los datos.
<p align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/images/casual_cluster.PNG" alt="drawing" width="300">
</p>

* Casual Consistency: la arquitectura garantiza que un cliente que haya efectuado determinadas operaciones de escritura, al realizar una operación de lectura este mismo cliente vea siempre los datos que el mismo ha escrito.
     - Al ejecutar una transacción, el cliente solicita una marca (bookmark)
que luego podrá “presentar” como parámetro en subsecuentes
transacciones.
     - Utilizando ese bookmark, el clúster puede garantizar que el cliente
sólo efectuará lecturas sobre servidores que hayan procesado la
transacción del cliente que generó ese bookmark.

## Modelo de datos

* Neo4j es una base de datos orientada a grafos que se compone de dos elementos fundamentales:
     - **Nodos**, que representan entidades con un concepto de identidad único. Por ejemplo, pueden representar personas en la base de datos.
     - **Relaciones**, que representan conexiones o interacciones entre los diferentes nodos. Por ejemplo, una relación puede representar una conexión de amistad entre dos personas representadas como nodos.
* La siguiente imagen muestra un ejemplo* de base de datos en Neo4j:
<p align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/images/modelo_datos.PNG" alt="drawing" width="500"/>
</p>

## Criterios de diseño

* El proceso de modelado consiste en crear una estructura gráfica que exprese las preguntas que queremos hacer de nuestro dominio, por ello se debe:
1. Identificar las preguntas del dominio.
2. Identificar las entidades y las relaciones que aparecen en estas preguntas.
3. Traducirlas en expresiones Cypher.

### En general,

* Los nombres comunes se convierten en etiquetas: "usuario" y “libro”.
* Los verbos se convierten en nombres de relación: “leido“. Estas pueden contener propiedades que indiquen la intensidad de la relación.
* Un nombre propio se refiere a una instancia (nodo) y sus características se definirán como propiedades.
* Los nombres comunes que se pueden generalizar (personas incluye usuarios, administradores y supervisores) se les asignará una etiqueta.

## Lenguaje de consulta y manipulación de datos: Cypher

Cypher es el lenguaje desarrollado por Neo4j para la creación de bases de datos así como para realizar operaciones de inserción, modificado, borrado y consulta de los datos.
* Es un lenguaje declarativo, inspirado en SQL.
* Orientado a la descripción de patrones en grafos.
### Tipos de datos

* **Básicos** 
     - **Booleano:** puede tomar como valores verdadero o falso.
     - **Integer:** entero de 64 bits (equivalente al tipo long en Java).
     - **Float:** coma flotante de 64 bits (equivalente al tipo double en Java).
     - **String:** valor de tipo texto.
     - **List:** lista de elementos ordenados (equivalente al tipo list en Java).
     - **Map:** mapa de pares clave/valor (equivalente al tipo map en Java).
* **De estructura:**
     - **Node:** almacena un nodo del grafo con sus propiedades.
     - **Relationship:** almacena una relación del grafo con sus propiedades.
     - **Path:** almacena una ruta en el grafo.

## Cypher: crear relaciones con CREATE y MATCH

La operación CREATE permite también crear relaciones entre nodos. Las diferentes operaciones CREATE han de ejecutarse juntas para poder acceder a las variables temporales que apuntan a los diferentes nodos creados:
<p align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/images/relaciones.PNG" alt="drawing" width="500"/>
</p>

### Cypher: consultas con el operador MATCH

* El operador MATCH permite hacer consultas con condiciones sobre los datos de los nodos y sus relaciones.
* La siguiente consulta devolvería todos los nodos etiquetados como “persona”:
<p align="center">
<img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/images/match.PNG" alt="drawing" width="500"/>
</p>


### Cypher: el operador SET

* El operador SET puede utilizarse para añadir nuevas propiedades a un nodo.
* En la siguiente instrucción, se añadiría la propiedad apellido1 al nodo con etiqueta persona y cuyo valor en la propiedad nombre sea Laro. Si la
propiedad ya existe en el nodo.

### Cypher M.Zorrilla – D.García : el operador REMOVE
* El operador REMOVE puede usarse, al igual que el operador SET, para eliminar propiedades.
* También puede usarse para eliminar etiquetas de un nodo.
### Cypher: el operador DELETE
* El operador DELETE puede usarse para eliminar nodos
* ¡Ojo!. Para eliminar un nodo, es necesario eliminar antes sus relaciones. Éstas pueden eliminarse también con el operador DELETE.
* Pueden eliminarse en una sola operación un nodo y sus relaciones usando DETACH.

### Cypher: **constraints**
Cypher permite definir constraints:
* **De unicidad**: los valores de una propiedad o de un conjunto de ellas no pueden repetirse en nodos
que compartan una etiqueta.
* **De existencia:** obliga a que la propiedad exista en todos los nodos con la misma etiqueta.
* **De clave (Node Key):** obliga a que una propiedad o un conjunto de estas existan y sean únicas.

# Conclusiones

* Los gestores como los que se han tratado son muy importante de conocerlos y manejarlos ya que por medio de estos se puede representar datos que están conectados, de una manera directa la cual es leíble y fácil de entender ya que además implementa consultas referidas a la estructura en grafos por el uso de algoritmos basado en grafos. Es por ellos que incluso hasta las emplean grandes empresas que se mencionó anteriormente.

* A pesar de su manera de manejarse estos gestores no están muy bien posicionados, por lo tanto, este modelo de datos no está estandarizado y ahí es donde se presenta la dificultad la presentar el cambio a otro gestor. Y conjuntamente con la ausencia de herramientas para ETL, modelado, etc.

# Bibliografía
* Zorrilla, M., & García, D. (2017). Gestores NoSQL – Neo4j. Obtenido de https://github.com/PlataformasWeb-P-AA2021/consulta1bim-davidpillco/blob/main/REA/NoSQL_Tema2_Neo4j.pdf
