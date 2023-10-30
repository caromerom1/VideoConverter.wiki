# Análisis de capacidad de convertidor. 
## Infraestructura actual y esperada: 
En esta primera semana la aplicación está corriendo en un entorno local, la aplicación esta dockerizada por lo tanto todas las instalaciones y software necesario esta virtualizado. Puede decirse en principio que la infraestructura en términos de recursos computacionales, CPU, Memorias, Discos y Red son los que la maquina local provee. Sin embargo, se espera que a lo largo de las semanas esta infraestructura vaya cambiando y se pase a una solución en la nube. 

Se espera que el entorno de pruebas sea en una máquina virtual que esté en la nube corriendo diferentes contenedores, entre otros el de la API en sí misma. Por el mismo hecho de que la infraestructura y la solución tecnológica de despliegue va a cambiar, es que se tiene este documento de análisis de capacidad para seguir una ruta de escenario de pruebas para los diferentes escenarios que se vayan a implementar. El objetivo es poder determinar la capacidad de la aplicación de conversión de archivos, en términos de lanzamiento de peticiones, usuarios en simultáneo utilizando la aplicación entre otras. En resumen, dada una infraestructura X cual será la capacidad de la misma. 

## Escenarios clave: 

Escenarios en los que se harán pruebas de carga. En lo posible se tratara de mantener estos dos escenarios durante todo el curso, pero puede que algunos criterios cambien a través del tiempo en base a la experiencia que vayamos adquiriendo en el uso de las tecnologias.

Rutas críticas de los usuarios en la aplicación (servicios que generan más valor al usuario): 

* **Subir una video** 

* **Proceso de conversión de video**

Estos escenarios no se van a testear como un escenario en conjunto, ambos se testearán de manera aislada. 

### Subir Video

Testea la capa web de la aplicación la API en sí, esta ruta se encuentra en el endpoint POST **api/tasks**. 

Para aislarse el testeo de esta ruta se deshabilita el proceso de conversión. 

* Objetivo: Validar el número de peticiones web que se pueden realizar a este endpoint en 1 segundo. 

* Descripción general: Se evaluará por medio de la tecnología Jmeter cuantas peticiones puede recibir el endpoint dado un intervalo de tiempo. Se va a simular cuantos usuarios concurrentes puede soportar el sistema. 

* Tipos de prueba a realizar: Prueba de capacidad. 

* Criterios de aceptación:
1. Se espera que sea posible realizar al menos 100 peticiones por segundo.
2. El tiempo de respuesta de una petición no debe ser superior a 300 milisegundos.  
 
* Datos de prueba: Se va a cargar un archivo de video de 50mb en cada petición. 

* Iteraciones: 4 iteraciones. 

* Configuración del sistema: Variable a través de las semanas. 

### Proceso de conversión

Testea la capa de procesamiento de información. Pará aislar el testeo se van a dejar los procesos en la cola que utiliza el proceso de conversión y se va a trabajar a partir de ese punto. 

* Objetivo: Determinar cuántos archivos pueden convertirse en el intervalo de 1 minuto. 

* Descripción general: Se va a determinar cuántos archivos se pueden procesar dado un intervalo de tiempo específico, por medio de un script que tome las mediciones de tiempo y cuente de los procesos que fueron encolados y cuántos se convirtieron exitosamente. El script debe retornar como salida un delta de conversión de archivos. En este escenario también se tiene que medir el estado y los recursos utilizados por la maquina al momento de procesar los archivos. 

* Tipos de prueba a realizar: Prueba de carga sobre el componente de conversión. 

* Criterios de aceptación: 
1. Se espera poder convertir un mínimo de 7 archivos por minuto. 
2. Se espera que el tiempo de conversión de un archivo no sea superior a 20 segundos. 
3. Se espera que no se utilice más del 70% de la capacidad del procesador al momento de ejecutar este proceso.

* Datos de prueba: Videos precargados en la carpeta de entrada y los procesos encolados, se van a utilizar 20 archivos de video, de 10mb a 50mb cada uno. 

* Iteraciones: 4 iteraciones. 

* Configuración del sistema: Variable a través de las semanas. 

## Formato de resultados 

**Descripcion de la infraestructura utilizada al momento de realizar las pruebas**
* La descripción de la arquitectura del sistema (a nivel de aplicación y a nivel de infraestructura).
* Detalles específicos de la infraestructura (Ejemplo: CPU, Memoria, Almacenamiento).
* Detalles específicos del software (Ejemplo: Sistema Operativo, versiones del software de soporte).
* Sistemas de terceros o externos requeridos (Ejemplo: la conexión con un sistema de correo electrónico en la nube).

_Escenario a probar_ 
| Numero de iteración  | Resultado obtenido Criterio 1 |Resultado esperado Criterio 1|...|Resultado obtenido Criterio n |Resultado esperado Criterio n|
| ------------- | ------------- |------------- | ------------- | ------------- |------------- |
| Iteración 1| 10   |20 |...|10   |20 |
| Iteración n| ...   |20 |...|10   |20 |
|Resultado| promedio resultados criterio 1|20|...| promedio resultados criterio n   |20 |
||Criterio se cumple Si/No|||Criterio se cumple Si/No||

_Resultado Exitoso/No exitoso_

## Herramientas para la prueba: 

* Jmeter: Permite simular un gran número de usuarios virtuales que envían solicitudes al servidor para evaluar cómo maneja la aplicación la carga. 
* Scripts de python personalizados para medir el rendimiento de la capa batch de la aplicacion.
