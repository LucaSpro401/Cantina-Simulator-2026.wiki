|**1.2 Integración de materias.............................................................................................3**|
|---|
|1.2.1 Programación Orientada a Objetos.....................................................................3 1.2.2|
|Bases de datos (SQL)......................................................................................... 4 Modelo|
|Relacional y Cardinalidad..........................................................................4 Operaciones|
|sobre la base de datos......................................................................6 Operaciones por|
|tabla............................................................................................ 7 1.2.3 Proyecto|
|Informático........................................................................................... 8 1.2.4 Análisis de|
|Sistemas........................................................................................... 8**1.3 Temas a**|
|**investigar..................................................................................................... 3 2.**|
|**Alcance............................................................................................................................... 9**|
|2.1 Alcance mínimo............................................................................................................9 2.2|
|Alcance deseable.......................................................................................................10**3.**|
|**Descripción de la propuesta........................................................................................... 11**|
|3.1 Mecánicas.................................................................................................................. 12|
|3.1.1 Funcionamiento de Victoria y Derrota............................................................... 14 3.2|
|Controles....................................................................................................................15 3.3|
|Gráficos o bocetos..................................................................................................... 15 3.3.1|
|Portada..............................................................................................................15 3.3.2 Menú|
|principal................................................................................................... 16 3.3.3|
|HUD...................................................................................................................16 3.4 Tácticas|
|de trabajo.....................................................................................................17**4.**|
|**Aportes..............................................................................................................................18 5.**|
|**Inspiración........................................................................................................................ 19**|
|5.1 Cuadro comparativo...................................................................................................19 5.2|
|Videos de referencia.................................................................................................. 20|



# **1. Introducción** 

El proyecto consiste en el desarrollo de un videojuego 2D de gestión y simulación ambientado en la cantina de una escuela. El jugador deberá administrar recursos, atender clientes, resolver situaciones cotidianas y tomar decisiones que afectarán 

2 

el desarrollo de la partida. La propuesta combina elementos de los géneros cozy game, tycoon y simulación económica. 

## **1.1 Objetivo** 

Desarrollar un videojuego 2D para PC que integre los conocimientos adquiridos durante el ciclo lectivo en las materias que pertenecen al proyecto y promueva la investigación autónoma de nuevas herramientas y tecnologías. Vamos a usar la versión **Java 21 LTS** con soporte de largo plazo (LTS, Long Term Support) y la última versión de libGDX: **libGDX 1.14.2** . Como entorno de desarrollo integrado (IDE) utilizaremos **IntelliJ IDEA** de JetBrains. 

Nota: Se escribe “libGDX” según las Guías de Marca oficiales de la organización detrás de esta librería. 

### **1.2 Integración de materias** 

#### **1.2.1 Programación Orientada a Objetos** 

El videojuego será desarrollado en Java utilizando libGDX e IntelliJ IDEA como mencionamos anteriormente, en el encabezado _<u>1.1 Objetivo</u>_ se detallan las versiones. Durante el desarrollo se aplicarán conceptos como clases, herencia, polimorfismo, etc. mediante la implementación de sistemas de gestión, interacción con personajes, economía y eventos dinámicos dentro de un entorno escolar. 

#### **1.2.2 Bases de datos (SQL)** 

El proyecto utilizará una base de datos relacional **SQLite** , la cual se almacenará de forma local dentro en un archivo que se encuentra en el directorio del propio videojuego, con el objetivo de almacenar de forma persistente el progreso de cada partida y las estadísticas del jugador. Al tratarse de una base de datos sin servidor, 

3 

se facilita la portabilidad del juego sin la necesidad de instalaciones previas por parte del usuario. 

La comunicación entre el videojuego desarrollado en Java y la base de datos se realizará mediante **JDBC (Java Database Connectivity)** , la API estándar de Java para acceder a bases de datos relacionales. A través de JDBC, el juego podrá ejecutar consultas SQL para crear, leer, actualizar y eliminar información durante la partida. 

La base de datos estará compuesta, como mínimo, por las siguientes tablas: 

- **Partida:** almacenará el estado actual del juego, incluyendo el identificador de la partida, nombre del jugador, día actual, dinero disponible, nivel de hambre, cantidad de infracciones recibidas y fecha de creación de la partida. 

● **Producto:** contendrá la información de cada producto disponible para la venta, como nombre, precio de compra, precio de venta y categoría. ● **Stock:** registrará la cantidad disponible de cada producto en una determinada partida, relacionando la partida con los productos existentes. ● **Venta:** almacenará cada venta realizada durante la partida, indicando el producto vendido, cantidad, importe total, fecha y partida correspondiente. ● **Estadística:** conservará información histórica como cantidad de clientes atendidos, productos vendidos, ingresos obtenidos, mejor ganancia alcanzada y cantidad de días sobrevividos. 

- **Configuración:** permitirá guardar las preferencias del jugador, como volumen de la música y otras opciones del videojuego. 

#### **Modelo Relacional y Cardinalidad** 

Para garantizar la integridad y el correcto flujo de los datos dentro del juego, se establece el siguiente esquema de relaciones y cardinalidades entre las entidades: 

● **Partida (1) a (N) Stock:** Una partida en curso contiene múltiples registros de stock (un registro por cada producto que el negocio maneja en esa sesión). ● **Partida (1) a (N) Venta:** A lo largo de una misma partida se pueden efectuar múltiples transacciones o ventas individuales a los clientes. 

- **Producto (1) a (N) Stock:** Un mismo producto del catálogo general del juego (ej: el pancho) tendrá un registro de cantidad (stock) independiente en cada partida creada. 

4 ● **Producto (1) a (N) Venta:** Un mismo tipo de producto puede ser despachado muchas veces, generando múltiples filas en el historial de ventas. ● **Partida (1) a (1) Estadística:** Cada partida en curso mantendrá su propio registro histórico individual para medir el desempeño único del jugador en esa sesión (días pasados, clientes atendidos y ganancias logradas en esa partida). 

- **Partida (1) a (1) Configuración:** Cada partida almacena de forma 

persistente los cambios de preferencias que realice el usuario (como el nivel de volumen general), asegurando que se mantengan guardados para la próxima vez que abra el juego. 

#### **Operaciones sobre la base de datos** 

Durante la ejecución del videojuego se realizarán las siguientes operaciones SQL mediante JDBC: 

- **INSERT:** se utilizará al crear una nueva partida, registrar una venta, guardar una nueva configuración del jugador o almacenar estadísticas al finalizar una 

5 

partida. 

- **SELECT:** se emplea para cargar una partida existente, obtener el stock disponible, consultar los productos, recuperar la configuración del juego y mostrar estadísticas o récords del jugador. 

- **UPDATE:** se utilizará para actualizar el estado de la partida a medida que avanza el juego, modificando valores como dinero, hambre, día actual, 

- cantidad de infracciones, stock de productos y estadísticas acumuladas. 

- **DELETE (opcional):** podrá utilizarse para eliminar partidas guardadas por el jugador o reiniciar completamente el progreso almacenado. 

Estas operaciones permitirán mantener sincronizado el estado del videojuego con la base de datos, asegurando la persistencia de la información entre distintas sesiones de juego. 

#### **Operaciones por tabla** 

###### **Tabla INSERT SELECT UPDATE** 

6 

Partida Crear nueva partida hambre, infracciones) Cargar partida Guardar progreso (día, dinero, 

Producto Cargar catálogo Mostrar productos inicial Modificar precio (si 

corresponde) 

Stock Inicializar stock Consultar stock 

Descontar o reponer productos 

Venta Registrar una venta Consultar historial Actualizar mejor ganancia o mejor partida 

Estadística Guardar Mostrar récords estadísticas finales — 

Configuració n Guardar preferencias Cargar preferencias Modificar volumen, opciones, etc. 7 

#### **1.2.3 Proyecto Informático** 

Nos vamos a organizar utilizando **Notion** para todo el diseño del videojuego (Mecánicas, Narrativa, Ambientación, Arte, Música y sonido, Interfaz de usuario, Tema, Estética, etc.) y **Slack** como medio de comunicación. La idea es organizarse integrando herramientas como Notion ahí mismo, en cada canal. Por ejemplo, puede haber un canal específico para el arte donde mandamos imágenes de sprites 

y ahí los elegimos. 

#### **1.2.4 Análisis de Sistemas** 

Se aplicarán técnicas de relevamiento, documentación y planificación para definir los requisitos, el alcance, los casos de uso y las etapas de desarrollo del videojuego. Además, se elaborará un manual de usuario escrito en _markdown_ (para el README de Github) que describirá la instalación del juego, los controles, las mecánicas principales y el funcionamiento de las distintas interfaces, con el fin de facilitar su utilización por parte de cualquier jugador. 

### **1.3 Temas a investigar** 

Estos son los temas que investigaremos: 

- **Lenguaje y Motor de Juego:** El uso de **Java 21** junto con las herramientas 

- que ofrece la librería **libGDX 1.14.2** para crear la ventana del juego, organizar las diferentes pantallas y manejar el funcionamiento general del programa. 

- **Controles e Interfaz:** La programación de controles **point and click** para 

- que el juego detecte los clics del mouse cuando el jugador interactúe con los objetos de la cantina, use los botones de la computadora o gire la cámara. 

- **Sistemas del Juego:** Las fórmulas lógicas necesarias para controlar el paso del tiempo, la llegada de los **clientes** , el control del **stock** , el manejo de la **economía** y el impacto que tendrá la barra de hambre. 

- **Guardado de Partidas:** El uso de **SQLite** y la conexión **JDBC** para crear un archivo local que funcione como base de datos, permitiendo guardar el progreso del jugador y las estadísticas mediante **consultas SQL** para cargarlas la próxima vez que se abra el juego. 

- **Organización del Equipo:** El uso de **Notion** para planificar las tareas y de **Git/GitHub** para trabajar los dos en el mismo código al mismo tiempo de forma ordenada y sin borrar el trabajo del otro. 

- **Recursos Visuales y Sonoros:** La búsqueda y selección de **assets** en internet, verificando sus **licencias** para asegurarnos de que se puedan usar de forma libre y legal en nuestro proyecto. 

## **2. Alcance** 

### **2.1 Alcance mínimo** 

1. **La Partida** deberá empezar ya atendiendo la cantina y habrá que esperar a que lleguen nuevos clientes 

8 

2. **Atender y Charlar** al menos a 2 clientes por día 

3. **Elaborar** UN producto (pancho) y entregarlo al cliente 

4. **Cobrar** el producto en efectivo a través de la computadora 

5. **Trabajar** al menos 2 días (duración del juego) 

6. **Cubrir necesidades básicas** (comer) 

7. **Economía** que se maneja por medio de una computadora. En la misma se puede: **Abastecer stock** 

8. Dentro de la computadora aparte de poder abastecer stock tambien se podra ver la cantidad de infracciones. 

9. **La partida termina** una vez pierdas tus 2 “vidas” las cuales se ven afectadas por medio de advertencias por parte de altos cargos de la escuela 

- 10.El juego tiene como **objetivo** llegar al día 2 y atender a todos los clientes respectivamente. 

11. el jugador tendrá como **interfaz** la comida, el dinero, el dia, la hora y las infracciones 

La partida comenzará con el jugador atendiendo la cantina de la escuela al inicio de la jornada. Durante cada día deberán llegar al menos **dos clientes** , quienes solicitarán un pancho. El jugador deberá preparar el producto, entregarlo al cliente y registrar el cobro en efectivo mediante la computadora de la cantina. Además, durante la partida deberá mantener conversaciones con al menos tres clientes, gestionar el abastecimiento de stock desde la computadora y controlar las necesidades básicas del personaje, como el hambre. 

La interfaz del juego mostrará en todo momento la información relevante de la partida: dinero disponible, nivel de hambre, día actual, cantidad de infracciones y stock disponible. La computadora del juego permitirá abastecer los productos cuando sea necesario. 

La condición de **victoria** consistirá en completar los dos días de juego, atender correctamente a todos los clientes de cada jornada y adquirir las mejores mejoras disponibles para la cantina. La partida finalizará con una **derrota** si el jugador recibe una tercera infracción (advertencias de las autoridades de la escuela), si no dispone del stock necesario para continuar atendiendo clientes o si alguna mecánica implementada (como hambre o economía) impide continuar con normalidad. 

9 

El progreso de la partida se almacenará de forma local en un archivo utilizando la base de datos SQLite. Se guardarán, como mínimo, el identificador de la partida, el día actual, el dinero disponible, el nivel de hambre, las infracciones recibidas, el stock de productos, los productos vendidos, la cantidad de clientes atendidos y las estadísticas generales de la partida, permitiendo reanudar el juego posteriormente. 

### **2.2 Alcance deseable** 

##### 12. **Métodos de pago** : efectivo, **QR y tarjeta** 

13.Elaborar Productos: pancho, **bebidas calientes, sandwiches** 

14. **Eventos desafortunados** : eventos que surjan con el pasar de los días, los cuales se deben resolver para poder seguir haciendo nuestra labor, a veces acoplándose con otras acciones ya sea elaborar un producto o conversar con un cliente 

15. **Clientes** : variados. Profesores y alumnos **inspirados** en personas reales pero también ficticios. 

16. **Música** : que en la misma computadora donde se abastece el stock, exista una pestaña aparte en la cual el jugador podrá poner una canción, la cual se escuchará de fondo, a un volumen bajo. 

17. **Economía** : dentro de la misma computadora donde podemos abastecer el stock, que también se pueda **comprar muebles** 

18. **Operaciones clandestinas** : Venta de productos no autorizados por la institución, con riesgo de sanciones e infracciones. 

19. **Posibilidad de dormir** , mecánica la cual sera indispensable para llenar una barra de sueño que si se agota completamente te hara perder la partida. Además servirá para decidir o no si queres llevar a cabo la venta ilegal de productos 

20. **Centro de Estudiantes** influyendo en tu negocio: solicitan bajar los precios porque si el porcentaje de ganancia es mayor al 30% 

21. **Duración de juego:** 5 días (1 semana) 

**22. Atender** a 4 clientes por día 

La condición de victoria consistirá en completar los 5 días dentro del juego, teniendo que atender a más clientes y más mejoras para la cantina 

## **3. Descripción de la propuesta** 

El videojuego contará con 2 días y el objetivo será llegar al día final con la menor cantidad de infracciones posibles. El jugador comenzará en el mostrador de la 

10 

cantina, donde permanecerá casi toda la partida, exceptuando algunas ocasiones como preparar el producto o los eventos donde podrá girar la cámara para realizar sus tareas. Los clientes empezarán a llegar a medida que pase el tiempo. Cuando llegue un cliente, el jugador tendrá la opción de hablar con él y ahí es cuando nos pedirá su comida. En esta etapa, el jugador tendrá que elaborar el pedido (el pancho), lo cual consta en agarrar una salchicha, colocarla en el agua hirviendo, esperar un tiempo definido, para luego colocarla en el pan y entregárselo al cliente, el cual abonará con efectivo. 

el juego no transcurre en tiempo real, sino que cada día durará 15/20 minutos en la vida real 

tendrá tolerancia para cometer hasta 2 infracciones (2 vidas) las cuales uno las pierde teniendo malos tratos con los altos cargos del colegio. Si cometiste una tercera infracción, perdiste. 

Al bajar la barra de comida el jugador será más propenso a ser errático, y se le dificultará llevar a cabo sus respectivas tareas, por ejemplo, hacer comidas o entablar conversaciones 

Para poder “ganar” el jugador deberá llegar al último día, logrando atender a todos los clientes, satisfaciendo sus necesidades, atendiendolos y entablando conversaciones con los mismos. 

El jugador “perderá” cuando reciba su 3ra infracción. Estas pueden ser puestas si se rompen las normativas impuestas por la institución (incentivar a un alumno a hacer algo indebido, faltarle el respeto a un profesor, ser atrapado distribuyendo productos no autorizados por la institución, etc…) 

### **3.1 Mecánicas** 

- Se implementará un **sistema de diálogos con elecciones** que permite al jugador influir en los acontecimientos. 

- **Resolución de eventos aleatorios:** el jugador se desplaza con un botón al lugar del incidente (sin movimiento). El jugador interactúa con el evento con clicks. 

- **Economía** con balance de ingresos, egresos, stock y compras. ● La 

- **computadora in-game** funcionará como hub central: stock, economía, 

11 

música y compras. 

- Se diseñarán **personajes** de forma aleatoria, estarán inspirados en situaciones escolares ficticias. En caso de incluir referencias a docentes o personas reales de la institución, se solicitará autorización previa y se utilizará un tratamiento respetuoso. 

- **Inmersión progresiva:** la combinación de mecánicas de tycoon, simulación social y gestión de recursos genera una experiencia con alta rejugabilidad y curva de dificultad natural. 

El objetivo del trabajo consiste en desarrollar un videojuego 2D de tipo **cozy game** y **tycoon** , combinado con un simulador de administración económica, construcción y expansión de un negocio: la **cantina del colegio** . 

El jugador interactúa con distintos personajes (alumnos y profesores), quienes presentarán distintos problemas, inquietudes y planteos relacionados a la institución donde el jugador podrá intervenir mediante el diálogo. 

Las decisiones tomadas en estas interacciones tendrán repercusión en los días siguientes. 

Posibles repercusiones: 

- Enojo del cliente 

- Regaño de parte de la institución 

Posibles resultados de las repercusiones: 

- Perder un cliente 

- Perder dinero 

Dentro de la computadora habrá una interfaz muy intuitiva donde 

##### podrás: **● Abastecerse de stock** 

Y deseablemente podrá: 

- Verificar cobros 

- Acceder a la música 

12 

13 

#### **3.1.1 Funcionamiento de Victoria y Derrota** 

El jugador ganará la partida si logra sobrevivir dos días dentro de la escuela y que la cantina logre expandirse y seguir siendo un local funcional mediante la charla y la venta a los clientes. 

Motivos para “perder”: 

1. Quedarte sin infracciones (vidas), debido a sanciones impuestas por altos mandos del colegio, que surgen tras cometer infracciones hacia profesores o alumnos, siempre y cuando involucren al colegio. Ejemplo: Incentivar a un alumno a llevar a cabo algún delito o conducta inapropiada. 

2. Que el jugador agote alguno de los siguientes: 

   - a. dinero 

   - b. stock 

   - c. Barra de comida 

### **3.2 Controles** 

El juego se controlará principalmente con el mouse, mediante botones, menús e interfaces. El teclado se utilizará solo en la computadora del juego para ingresar texto o búsquedas 

El jugador permanecerá fijo en la cantina durante el transcurso de todo el juego, únicamente pudiendo girar la cámara en el caso de así requerirlo. 

##### Mouse: 

Gestiona toda la interfaz, mediante botones y menús: 

- Flechas para girar la cámara. Aparecerán en pantalla al acercar el cursor a alguno de los lados (solo al acercar es _deseable_ ) 

- Botones para seleccionar la comida a elaborar 

- Boton para dormir 

- Botones en la computadora 

##### Teclado: 

- Se utiliza en la computadora para buscar cosas 












generado por la IA, donde se puede apreciar la pantalla principal de la cantina, y una ilustración de la interfaz de usuario. 

### **3.4 Tácticas de trabajo** 

Para el desarrollo del proyecto, se establece un flujo de trabajo dividido en etapas secuenciales y la asignación específica de roles entre los dos integrantes del 

16 

equipo. La gestión y comunicación del proyecto se centralizará a través de Notion para el seguimiento de tareas y Slack para la coordinación interna. 

- Etapas del Desarrollo: 

1. Planificación y Base: Definición del alcance mínimo y creación del proyecto base utilizando Java 17 (LTS) y el framework LibGDX para la gestión del ciclo de vida del juego. 

2. Interfaz y Mecánicas Base: Diseño y creación de la pantalla principal de la cantina junto con la implementación de la interfaz de interacción _point and click_ . 

3. Lógica de Clientes y Servicio: Programación del sistema para la llegada de clientes, la mecánica de preparación del pancho y el proceso de cobro en efectivo. 

4. Gestión Económica: Implementación del sistema de stock y desarrollo de la interfaz de la computadora _in-game_ para el reabastecimiento de muebles. 5. Sistemas de Estado y Reglas: Programación de las variables y penalizaciones asociadas al hambre y las infracciones institucionales. 6. Persistencia de Datos: Integración y conexión de la base de datos MariaDB mediante JDBC para el guardado y carga de partidas y estadísticas. 7. Pulido y Cierre: Incorporación del menú principal, la persistencia de datos (guardar/cargar), el HUD, los bocetos finales, los efectos de sonido, la fase de pruebas y, de remanecer tiempo, la adición del alcance deseable. 

División de Tareas: 

**Theo Gonzalez:** Responsable del diseño y programación de la interfaz gráfica, la pantalla principal de la cantina, el HUD, la integración del arte visual, el sistema de guardado/carga de partidas y la redacción de la documentación técnica. 

**Luca Sprovieri:** Responsable de la lógica de negocio subyacente, incluyendo el comportamiento de los clientes, la gestión de productos, el stock, el motor de la economía, el diseño de la base de datos en MariaDB y su conectividad mediante JDBC. 

## **4. Aportes** 

Este proyecto presenta los siguientes aportes originales: 

17 

- **Ambientación única:** el juego está basado en la escuela real, con la cantina como escenario principal y algunos personajes inspirados en personas de la institución (con autorización). 

- **Sistema de elecciones de diálogo:** el jugador puede influir activamente en ciertos acontecimientos a lo largo de la experiencia. 

● **Mecánicas de emergencia:** eventos como apagar un pequeño incendio o restaurar la luz mediante un generador añaden dinamismo y tensión. ● **Barra de hambre:** indicador de necesidades del personaje. Si baja demasiado, el jugador tendrá dificultades para realizar sus tareas (servir un café, entender a los clientes, etc.). 

- **Sistema económico con consecuencias:** cometer actos no permitidos por la institución y ser descubierto por los directivos resulta en penalizaciones económicas, cuya gravedad varía según la infracción. (simulación ficticia de decisiones) 

El proyecto integra una base de datos relacional para guardar partidas, stock, ventas, estadísticas y configuración, vinculando la simulación económica con contenidos de Bases de Datos. 

## **5. Inspiración** 

### **5.1 Cuadro comparativo** 

18 