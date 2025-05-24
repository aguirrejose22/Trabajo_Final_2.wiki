
4.3 Descripción de los pasos realizados en el proyecto
El proyecto se ha desarrollado siguiendo una metodología estructurada de análisis de datos:
4.3.1 Configuración del entorno y conexión a fuentes de datos
1.	Instalación y carga de bibliotecas: Se importaron las bibliotecas necesarias (Pandas, SQLAlchemy, Matplotlib) para la manipulación de datos y visualización.
2.	Conexión a la base de datos PostgreSQL: Se estableció una conexión a la base de datos alojada en Render utilizando SQLAlchemy, especificando los parámetros de conexión (usuario, contraseña, host, puerto y nombre de la base de datos).
3.	Carga de datos: Se extrajeron los datos técnicos de los paletizadores mediante una consulta SQL, y se cargó el archivo CSV con los eventos registrados.
4.3.2 Preparación y limpieza de datos
1.	Homogeneización de tipos de datos: Se aseguró que el campo machine_id tuviera el mismo tipo de datos (string) en ambos datasets para facilitar la unión.
2.	Fusión de datasets: Se combinaron ambos conjuntos de datos mediante una operación de merge por el campo machine_id, utilizando un left join para mantener todos los eventos.
3.	Eliminación de datos incompletos: Se filtraron las filas con valores nulos en el campo 'model', asegurando que todos los registros analizados tuvieran la información técnica completa.
4.3.3 Análisis y generación de visualizaciones
1.	Definición de paleta de colores: Se estableció una paleta de colores utilizando el esquema tab10 de Matplotlib para mantener una estética consistente en todas las visualizaciones.
2.	Creación de funciones auxiliares: Se implementaron funciones para estandarizar la creación de gráficos y la incorporación de elementos visuales como logos y textos institucionales.
3.	Cálculo de métricas: Se realizaron agrupaciones y cálculos estadísticos para obtener información relevante sobre el rendimiento de las máquinas y los operarios.
4.	Generación de visualizaciones: Se crearon gráficos específicos para representar diferentes aspectos del análisis.
