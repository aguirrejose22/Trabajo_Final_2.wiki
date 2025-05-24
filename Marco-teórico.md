4. Marco teórico
4.1 Librerías utilizadas
4.1.1 Pandas
Pandas es una biblioteca de Python especializada en el análisis y manipulación de datos. Proporciona estructuras de datos flexibles como DataFrames que permiten operaciones eficientes sobre conjuntos de datos tabulares. En este proyecto, Pandas se utiliza para:
•	Leer datos desde diferentes fuentes (CSV y PostgreSQL)
•	Fusionar conjuntos de datos mediante operaciones de join
•	Filtrar y transformar los datos para su análisis
•	Realizar agrupaciones y cálculos estadísticos
4.1.2 SQLAlchemy
SQLAlchemy es un ORM (Object-Relational Mapping) para Python que facilita la interacción con bases de datos relacionales. Proporciona una interfaz programática para realizar operaciones de base de datos sin necesidad de escribir SQL directamente. En este proyecto se utiliza para:
•	Establecer la conexión con la base de datos PostgreSQL alojada en Render
•	Ejecutar consultas SQL y recuperar datos en formato Pandas DataFrame
4.1.3 Matplotlib
Matplotlib es una biblioteca de visualización en Python, que permite crear gráficos estáticos, interactivos y animados. Es altamente personalizable y ofrece múltiples tipos de visualizaciones. En este proyecto se utiliza para:
•	Generar gráficos de barras para visualizar métricas relacionadas con los paletizadores
•	Personalizar la apariencia de los gráficos con colores, etiquetas y títulos
•	Incorporar elementos adicionales como logos y textos informativos
•	Ajustar aspectos de formato como el tamaño y la orientación de las etiquetas
4.1.4 PostgreSQL
PostgreSQL es un sistema de gestión de bases de datos relacional de código abierto, conocido por su robustez, escalabilidad y cumplimiento con los estándares SQL. Para este proyecto:
•	Se utiliza como repositorio para almacenar la información técnica de los paletizadores
•	Se despliega en la plataforma Render para acceso remoto
•	Se administra mediante PgAdmin para facilitar la gestión visual de la base de datos
4.1.5 Google Colab
Google Colab es un entorno de notebook basado en la nube que permite escribir y ejecutar código Python sin necesidad de configuración local. Proporciona acceso gratuito a recursos computacionales incluyendo GPUs. En este proyecto:
•	Sirve como plataforma principal para el desarrollo del código
•	Facilita la documentación del proceso mediante la combinación de código y texto explicativo
•	Permite la ejecución en la nube sin dependencias de hardware local
4.2 Descripción del dataset usado
El análisis se basa en la integración de dos conjuntos de datos complementarios:
4.2.1 Dataset de eventos de paletizador (CSV)
El archivo eventos_paletizador.csv contiene registros de eventos operativos de los paletizadores en la planta embotelladora. Cada registro incluye:
•	machine_id: Identificador único de la máquina paletizadora
•	evento: Tipo de evento registrado (mantenimiento, avería, parada programada, etc.)
•	tiempo_segundos: Duración del evento en segundos
•	operario: Identificador o nombre del operario que registró el evento
•	fecha: Fecha y hora en que ocurrió el evento
Este dataset proporciona información temporal sobre el funcionamiento de las máquinas, lo que permite analizar patrones de eventos y eficiencia operativa.
4.2.2 Dataset de información técnica (PostgreSQL)
Almacenado en una base de datos PostgreSQL alojada en Render, este conjunto contiene las especificaciones técnicas de cada paletizador:
•	machine_id: Identificador único que sirve como clave para relacionar con el dataset de eventos
•	model: Modelo específico del paletizador
•	manufacturer: Fabricante de la máquina
•	year: Año de fabricación
•	capacity: Capacidad operativa (unidades/hora)
•	location: Ubicación dentro de la planta
Esta información técnica permite contextualizar los eventos operativos y analizar el rendimiento según las características de cada máquina.
La integración de ambos datasets se realiza mediante una operación de join utilizando el campo común machine_id, lo que permite un análisis integral que combina eventos operativos con características técnicas.
