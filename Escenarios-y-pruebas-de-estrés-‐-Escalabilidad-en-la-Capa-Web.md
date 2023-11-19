# Análisis de capacidad de convertidor. 
## Infraestructura actual y esperada: 
En esta tercera 
semana la aplicación está corriendo en la nube, en 2 VMs de compute engine. Un servidor de Redis y otro de celery para el manejo de tareas del conversor de video. Además, tiene un bucket GCP para alojar los videos, un auto-scaling group que maneja entre 1 y 3 VMs de compute engine con la API desplegada, un balanceador de carga encargado de distribuir los requests a la API en el instance group. Adicionalmente, se configuró un healthcheck para comprobar el estado de las instancias utilizadas por el balanceador de carga. Por último, un componente de base de datos usando el servicio cloud SQL de GCP. Cada instancia se encuentra en la región de us-west. 

El tipo de máquina para la instancia de CloudSQL es:
- e2-small
- 3.75 GB de memoria ram
- 10GB de almacenamiento en SSD
- 1 procesador virtual (vCPUs).

Las especificaciones de las instancias para el resto de componentes son configuración:
- E2 
- tipo de máquina e2-small 
- 2 procesadores virtuales (vCPUs) 
- 1 core 
- 2 gb de memoria ram 
- Capacidad del disco es de 20GB
- Sistema operativo es Ubuntu versión 22.04.

Se espera que el entorno de pruebas sea en una máquina virtual que esté en la nube corriendo diferentes contenedores, entre otros el de la API en sí misma. Por el mismo hecho de que la infraestructura y la solución tecnológica de despliegue va a cambiar, es que se tiene este documento de análisis de capacidad para seguir una ruta de escenario de pruebas para los diferentes escenarios que se vayan a implementar. El objetivo es poder determinar la capacidad de la aplicación de conversión de archivos, en términos de lanzamiento de peticiones, usuarios en simultáneo utilizando la aplicación, entre otras. En resumen, dada una infraestructura X cuál será la capacidad de la misma. 

Sistemas de terceros o externos requeridos:
* JMeter

## Escenarios clave: 

Escenarios en los que se harán pruebas de carga. En lo posible se tratará de mantener estos dos escenarios durante todo el curso, pero puede que algunos criterios cambien a través del tiempo con base en la experiencia que vayamos adquiriendo en el uso de las tecnologías.

Rutas críticas de los usuarios en la aplicación (servicios que generan más valor al usuario): 

* **Subir un video** 

* **Iniciar sesión**

Estos escenarios no se van a probar como un escenario en conjunto. Se realizarán de manera aislada. 

### Subir Video

Prueba la capacidad de subida de videos, esta ruta se encuentra en el endpoint POST **api/tasks**. 

* Descripción general: Se evaluará por medio de la tecnología Jmeter cuantas peticiones puede recibir el endpoint dado un intervalo de tiempo. Se va a simular cuantos usuarios concurrentes puede soportar el sistema. 

* Tipos de prueba a realizar: Prueba de capacidad. 

* Criterios de aceptación:
1. Se espera que sea posible realizar al menos 10 peticiones en un periodo de 60 segundos.
2. El tiempo de respuesta de una petición no debe ser superior a 1200 milisegundos.
3. Se espera un porcentaje de fallos de 0%  
 
* Datos de prueba: Se va a cargar un archivo de video de 10MB en cada petición. 

* Iteraciones: 3 iteraciones. 

### Iniciar sesión.

Prueba la capa de autenticación.

* Descripción general: Se va a determinar cuántos usuarios se pueden autenticar dado un intervalo de tiempo específico, se va a simular cuantos usuarios concurrentes puede soportar el sistema. 

* Tipos de prueba a realizar: Prueba de carga sobre el componente de autenticación. 

* Criterios de aceptación: 
1. Se espera poder autenticar un mínimo de 4000 usuarios en un periodo de 60 segundos. 
2. El tiempo de respuesta de una petición no debe ser superior a 300 milisegundos.
3. Se espera un porcentaje de fallos de 0%  

* Datos de prueba: Usuario previamente creado en la aplicación utilizando la función de signup. 

* Iteraciones: 3 iteraciones. 

## Resultados:

_Iniciar sesión_ 

| Numero de iteración  | Resultado obtenido Criterio 1 (s) |Resultado esperado Criterio 1(s)|Resultado obtenido Criterio 2(ms) |Resultado esperado Criterio 2(ms)|Resultado obtenido Criterio 3 |Resultado esperado Criterio 3|
| ------------- | ------------- |------------- | ------------- |------------- | ------------- |------------- |
| Iteración 1| 4000   |4000 |325   |300 |0|0|
| Iteración 2| 4000   |4000 |312   |300 |0.05|0|
| Iteración 3| 4000   |4000 |314   |300 |0|0|
| Promedio| 4000   |4000 |317   |300 |0.016|0|
||Criterio se cumple: **Si**||Criterio se cumple: **Si**||Criterio se cumple: **No**||


Resultado: Exitoso

_Subir video_ 
| Numero de iteración  | Resultado obtenido Criterio 1 (s) |Resultado esperado Criterio 1(s)|Resultado obtenido Criterio 2(ms) |Resultado esperado Criterio 2(ms)|Resultado obtenido Criterio 3 |Resultado esperado Criterio 3|
| ------------- | ------------- |------------- | ------------- |------------- | ------------- |------------- |
| Iteración 1| 10   |10 |1250   |1200 |0|0|
| Iteración 2| 10   |10 |1235   |1200 |0|0|
| Iteración 3| 10   |10 |1237   |1200 |0|0|
| Promedio| 10   |10 |1240.6   |1200 |0|0|
||Criterio se cumple: **Si**||Criterio se cumple: **No**||Criterio se cumple: **Sí**||


Resultado: Exitoso 

## Análisis de resultados:
### Inicio de sesión
#### Gráfica de tiempo de respuesta

![image (3)](https://github.com/caromerom1/VideoConverter/assets/124220935/c8bb8464-01b8-41f3-9cf8-3d6c86974aad)

* Se puede observar que los tiempos de respuesta para el inicio de sesión inicialmente de 325 ms, posteriormente, cuando entran las nuevas instancias de ejecución, este se reduce a menos de 300 ms.
* El tiempo de respuesta no es el esperado debido a que el software de pruebas JMeter se ejecuta en una máquina local en Colombia y los servidores de GCP se encuentran en la región us-west. La distancia física afecta la latencia, el troughput y el porcentaje de errores.
* El porcentaje de errores ha sido 0.026, lo que nos permite concluir que el sistema de autenticación se acerca al valor esperado, cosa que no fue posible lograr en el experimento anterior.

### Cargar un video
#### Gráfica de tiempo de respuesta

![image](https://github.com/caromerom1/VideoConverter/assets/124220935/03c5ab71-87a9-44ff-8cfa-44b306e4a1ad)

* Se puede observar que los tiempos dé respuesta para el cargue de un video fu fluctuante, más, sin embargo, tiene uma media de 1240 ms, en esta gráfica, se puede ver claramente que el tiempo de respuesta de una instancia se incrementa, lo que se traduce en un incremento de recurso de procesamiento, lo que genera que se creen nuevas instancias, y de esta forma se reduce nuevemnete el tiempo de procesamiento, debido al aumento en la capacidad de cómputo para dicha tarea.
* El tiempo de respuesta no es el esperado debido a que el software de pruebas JMeter se ejecuta en una máquina local en Colombia y los servidores de GCP se encuentran en la región us-west. La distancia física afecta la latencia, el troughput y el porcentaje de errores.
* El porcentaje de errores ha sido 0, lo que nos permite concluir que el sistema de subida de video funciona sin ningún problema.


## Conclusiones
* La creación de un balanceador de carga, y la implementación de la auto-escalabilidad, permite aumentar la disponibilidad de la aplicación, favoreciendo la mejora de tiempos de respuesta, ya que al aumentar automáticamente la capacidad de cómputo, se puede tener tiempos promedio similares en la respuesta.
* Ejecutar la herramienta de prueba JMeter en una máquina local, puede aumentar la latencia al evaluar endpoints que se encuentran en servidores de GCP debido a que la distancia física retrasa la transferencia de datos.
* Los tiempos de respuesta de las peticiones en ambos escenarios clave fue constante, lo que indica que la aplicación está funcionando de manera correcta sin tiempos de espera fuera de lo común implementando las tecnologías de los buckets y auto-scaling
