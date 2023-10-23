# Análisis de capacidad de convertidor. 
## Infraestructura actual y esperada: 
En esta primera semana la aplicación está corriendo en un entorno local, la aplicación esta dockerisada por lo tanto todas las instalaciones y software necesario esta virtualizado. Podemos decir en principio que la infraestructura en términos de recursos computacionales, CPU, Memorias, Discos y Red son los que la maquina local provee. Sin embargo, se espera que a lo largo de las semanas esta infraestructura vaya cambiando y se pase a una solución en la nube. 

Se espera que el entorno de pruebas sea en una máquina virtual que este en la nube corriendo diferentes contenedores, entre otros el de la API en sí misma. Por el mismo hecho de que la infraestructura y la solución tecnológica de despliegue va a cambiar es que se tiene este documento de análisis de capacidad, para seguir una ruta de Escenario de pruebas para los diferentes escenarios que se vayan a implementar. El objetivo es poder determinar la capacidad de la aplicación de conversión de archivos, en términos de lanzamiento de peticiones, usuarios en simultaneo utilizando la aplicación entre otras. En resumen, dada una estructura X cual será la capacidad de la misma. 

# Escenarios clave: 
Escenarios en los que se harán pruebas de carga. 

Rutas críticas de los usuarios en la aplicación (servicios que generan más valor al usuario): 

* Subir una tarea 
* Proceso de conversión 

Estos escenarios no se van a testear como un escenario en conjunto, ambos se testearán de manera aislada. 

** Subir Tarea: **

Testea la capa web de la aplicación la API en sí, esta ruta se encuentra en el endpoint **api/tasks**. 

Para aislarse el testeo de esta ruta se deshabilita el proceso de conversión. 

** Proceso de conversión: **

Testea la capa de procesamiento de información. Pará aislar el testeo se van a dejar los procesos en la cola que utiliza el proceso de conversión y se va a trabajar a partir de ese punto. 