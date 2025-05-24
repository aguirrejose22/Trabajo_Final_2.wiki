Universidad Técnica Particular de Loja
Maestría en Inteligencia Artificial Aplicada
Módulo. Herramientas para Inteligencia Artificial
Estudiante: Ing.: José Gabriel Aguirre Andrade Msc.
Docente: PhD. Gonzalez Eras Alexandra Cristina


Trabajo académico final escrito: Genera una aplicación de inteligencia artificial que use librerías de software libre a través de herramientas colaborativas.
Fecha de entrega: 20 de mayo de 2025
Repositorio GitHub: Trabajo Final José Aguirre
Archivos:
•	El dataset inicial que será usado: eventos_paletizador.csv
•	El SQL de la base de datos: paletizador_db.sql
•	El script/notebook que genera la base de datos:. insertar_paletizadores.sql
•	El notebook donde se realizan los pasos descritos en la actividad: analisis_paletizador.ipynb
•	El dataset final usado: dataset_final.csv
________________________________________
1. Introducción
La automatización industrial contemporánea demanda metodologías analíticas robustas que permitan extraer valor estratégico de los volúmenes crecientes de datos operativos. En este contexto, el presente trabajo explora la aplicación de técnicas avanzadas de análisis de datos para optimizar el funcionamiento de paletizadores en entornos embotelladores, máquinas críticas que determinan la eficiencia logística de las líneas de producción mediante la organización automatizada de productos en unidades de carga.
Este estudio implementa un enfoque integrador que combina fuentes estructuradas y no estructuradas, específicamente datos almacenados en formato CSV y en sistemas PostgreSQL. Mediante la correlación de variables técnicas y operativas, se busca identificar factores determinantes en el rendimiento de los equipos y desarrollar métricas predictivas de comportamiento. El análisis examina parámetros clave como duración y frecuencia de eventos, diferencias por modelo y variaciones en la eficiencia según el personal técnico asignado.
Para la ejecución técnica se estableció un entorno híbrido que aprovecha las capacidades analíticas de Google Colab junto con herramientas especializadas como PyCharm y PgAdmin para la gestión de bases de datos relacionales. Esta configuración facilitó un flujo metodológico coherente desde la adquisición inicial de datos hasta la generación de visualizaciones interpretables, maximizando así el potencial informativo inherente a los registros operativos.
2. Objetivo general
Desarrollar una aplicación de inteligencia artificial utilizando librerías de software libre y herramientas colaborativas para el análisis de datos de eventos de paletizadores industriales.
3. Objetivos específicos
•	Implementar un entorno local con PyCharm y PgAdmin para análisis de datos.
•	Configurar un entorno colaborativo con Google Colab y base de datos en Render.
•	Consumir datos desde un archivo CSV y desde una base de datos PostgreSQL usando Pandas.
•	Realizar visualizaciones avanzadas con Matplotlib incluyendo identidad gráfica.
•	Comparar los resultados, ventajas y limitaciones entre ambos entornos.
