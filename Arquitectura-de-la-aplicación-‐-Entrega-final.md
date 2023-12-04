## Vista funcional

En esta vista se puede ver a alto nivel las características principales del VideoConverter, en la cual se evidencian las funciones principales de este. Adicionalmente, se puede evidenciar la conexión y la comunicación entre los componentes de esta aplicación.

![Functional View](https://github.com/caromerom1/VideoConverter/assets/123770672/2870d9db-39c2-4199-b541-90fde4c17831)

## Vista de despliegue

En esta vista podemos validar la distribución de la aplicación, para el caso puntual de VideoConverter, esta se va a distribuir en contenedores de cloud run, una instancia de base de datos de Cloud SQL de postgres y buckets de GCP. En esta vista se puede evidenciar la topología de los contenedores implementados, facilitando el despliegue e implementación.

![Deploy view](https://github.com/caromerom1/VideoConverter/assets/123770672/c362fe98-ccf4-4f01-a748-7349205f9833)

## Vista de información

A continuación se muestra a alto nivel el manejo de la información y la data de la aplicación, en esta se puede evidenciar que la aplicación hace uso de una base de datos CloudSQLPostgres, en la cual se almacena toda la información relacionada con los usuarios, los videos y las conversiones realizadas.  Adicionalmente, se presenta un bucket de GCP, en el cual se almacenan los videos que se suben y convierten. Por último, se presentan dos imágenes de cloud run las cuales se encargan de crear y eliminar entre 0 y 3 instancias de la API y la nueva API para conversión de videos.

![Information View](https://github.com/caromerom1/VideoConverter/assets/123770672/856fd13c-ebb3-4499-bfd8-8dc3f9df3f6d)

## Vista de concurrencia
En esta vista de concurrencia podemos evaluar la coordinación y ejecución simultánea de las tareas del VideoConverter. A su vez, esto facilita la escalabilidad a la hora de implementar esta aplicación en la nube.

![Concurrency view](https://github.com/caromerom1/VideoConverter/assets/123770672/88be10a5-75b7-48b4-9a74-b543b22ac8c5)
