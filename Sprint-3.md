# Consideraciones a tener en cuenta sobre el desarrollo de la aplicación por el grupo 32
Dado a que solo queda un integrante del equipo, las actividades del tablero kamban se han reestructurado para que solo muestre las actividades que se desarrollaran durante este Sprint y las actividades desarrolladas por Anderson Cáceres en los Sprint anteriores. El trabajo restante solo se desarrollará con las historias de usuario culminadas hasta el sprint 2.
# Burndown Chart Sprint 2
![image](https://user-images.githubusercontent.com/78182559/143790120-857ce083-0f0d-493c-9608-3168583af3fa.png)

Durante el Sprint 2 se desarollo la HU03, la cual tenia 2 PHU, por lo que la velocidad se mantiene en 2 PHU.
# Arquitectura (actualizada)
## Diagrama de Clases
![Diagrama Clases](https://user-images.githubusercontent.com/78182559/144789230-d43d1a6d-e395-4569-8bd4-b4ebf2acfadc.png)
## Diagrama de Contexto
![ArquitecturaApp-Diagrama Contexto](https://user-images.githubusercontent.com/78182559/142505713-7f6ce400-b3ed-415d-9b70-246a4e8533b4.png)
## Diagrama de Componentes
![ArquitecturaApp-Diagrama Componentes](https://user-images.githubusercontent.com/78182559/142505712-db55d1f2-342e-40d8-a136-f1ef5712b707.png)
## Diagrama de Despligue
![ArquitecturaApp-Diagrama de Despliegue](https://user-images.githubusercontent.com/78182559/142505706-cbf6cdf4-6735-44cb-9fec-2b358d820f45.png)
## Diagrama de Paquetes
![ArquitecturaApp-Diagrama de Paquetes](https://user-images.githubusercontent.com/78182559/142505708-40f71ac3-d1fe-478a-88c7-84188902fbfe.png)
## Modelo de GUI
![ArquitecturaApp-Modelo de GUI](https://user-images.githubusercontent.com/78182559/142505709-02ee22d9-7401-4e60-8799-0af0c1e3bedd.png)
# Perfilamiento de aplicación
Link de video: https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/EcTVDHnruAJFnZgycDti00QBRYUVP88_nni-zaoOvidnBQ?e=rDc1kw

En resumen, el comportamiento de la aplicación es bastante normal, en cuanto a consumo de RAM, CPU, Red y Energía. La RAM se mantiene bastante constante, y solo sufre de leves incrementos cuando la interacción del usuario abre una nueva actividad. De forma similar, la CPU y el consumo de energía sufren picos leves cuando el usuario interactúa con la aplicación, y picos más pronunciados cuando se pasa de una actividad a otra. En cuanto a la Red, se logra visualizar que solo sufre picos cuando se consultan datos que la aplicación no posee, debido a la presencia del Cachin.
# Micro-optimizaciones
Realmente, la implementación en micro-optizaciones en este Sprint fueron muy pocas. Esto de debe a que durante el desarrollo de las nuevas mejoras se tuvieron en cuenta las mejoras de rendimiento que see habían aplicado en el ejercicio del Sprint anterior. Solo hubo una mejora notoria, en cuanto a la actividad “DetailAlbumView”. Se cambio la implementación del método findViewById() por el objeto “ActivityAlbumDetailBinding”, para mejorar el rendimiento de la aplicación al momento de referenciar gran parte de los elementos del layout.
![image](https://user-images.githubusercontent.com/78182559/144777249-ab70dc63-c7db-4df5-986d-96afcceeabee.png)
# Buenas practicas de Accesibilidad
En las pruebas de accesibilidad de la aplicación, se podrá validar como se implementaron las buenas prácticas de accesibilidad. Detalles como los cambios de colores, descripciones de imágenes, y tamaños de botones, fueron colocados a prueba por aplicaciones de Android que permiten validar esto.
# Buenas practicas para evitar ANRs
## Corrutinas
La aplicación emplea corrutinas en los adaptadores de servicio que consulta en API REST. Esto hace que estas operaciones de consulta de datos sean asincrónicas, permitiendo al hilo principal dedicarse a otras tareas mientras llegan los datos.
![image](https://user-images.githubusercontent.com/78182559/144778185-3cc9b058-0f8c-4b51-95cc-59ece3651cd9.png)
## Caching de datos
Se aprovecha el hecho de que los datos en el backend no varían con mucha frecuencia. Se emplea una LruCache para almacenar las consultas a los álbumes más recientes, de tal forma de que si vuelven a ser a consultados por el usuario activo en la aplicación, se extraigan de la cache, incrementando el tiempo de respuesta de la aplicación.
![image](https://user-images.githubusercontent.com/78182559/144778955-2fe73986-6d2b-46ba-be13-9ea225ca86c2.png)

El caching para lamacenar informacion de las imagenes descargadas, tambien se configura en la librería de Glide, lo cual reduce los tiempos de carga de la aplicación para la misma imagen, en caso de requerirse nuevamente.
![image](https://user-images.githubusercontent.com/78182559/144779415-b228a77a-e857-4237-a2c2-2cc3ffaf43e1.png)

# Buenas practicas para consumo de memoria
Se conidera que emplear la LruCache para lamacenar los 3 últimos albumes consultados, como se menciona en el apartado anterior, como una buena practica que favorece al ahorro de memoria. Es una cantidad bastante pequeña de albumes en memoria y si el usuario consulta nuevos albumes, se eliminaran de la caché automáticamente los mas antiguos, evitnado la perdida desbordad de memoria.

También es una buena práctica para el consumo de memoria el empleo de ciclos que no son costoso en los métodos usados en el adaptador de servicio. Fíjese como se utilizan ciclos sencillos, con control de iteración mediante variables simples de tipo entero, y no se emplean ciclos con iteradores a base de objetos que suelen consumir más recursos
![image](https://user-images.githubusercontent.com/78182559/144780167-ed4e1c27-4e54-4dc6-936b-4f30714352ee.png)
# Pruebas
Documento de estrategia de pruebas: https://uniandes-my.sharepoint.com/:w:/g/personal/al_caceres_uniandes_edu_co/EWCp-5BVU-9Ah92XoUuXgL8B01aaLB9ZkUqR1uB1nWL_1A?e=1M2V87
## Prueba manual - Accessibility Scanner
Link de video: https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/Ee664dfWGUpAq8clLXSHjHgBvHobLVzGtzzGGBz6JBlLng?e=J8AOwR
## Prueba manual - TalkBack
Link de video: https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/EU4jwo3XkElLjZTlr4pRedkBXV7BpilwTdtt86grovDV0Q?e=1FfmIt

Como se podra notar en el video, la aplicacion leía incorrectamente los tiempos de las caciones. Esto se modificó y la nueva version de la aplicacion despliega estos valores de tiempo en un formato que no causa este problema.

## Prueba manual - Internacionalización
Link de video: https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/Ec9Wg4JuKyFPmQyu8__u-UkBDyh1wWAKoa836j0j2IIzYg?e=uUWwHc

## Prueba manual - Rendimiento

Para validar el rendimiento de la aplicación, en cuanto a los recursos que esta consume sobre un dispositivo móvil, se ha empleado el profiler de Android Studio. Podrá acceder al video con el detalle de esta información en la sección de perfilamiento de esta misma página de la wiki. Se puede apreciar que, para ambas historias de usuario desarrollada, la aplicación no presenta fugas de memoria, y solo se presentan picos de CPU normales, en las iteraciones que presenta el usuario con la pantalla, y en los cambios entre las actividades. El comportamiento de la red también es bastante normal.

## Exploración Aleatoria - Android Monkeys
Link de video: https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/EUUn93PuyphAuYNM-FwLNG8Bdc2TDN9XOWlwetToBhQi2g?e=yX9zN7
## Exploración Sistemática - Android Robo
![Prueba Robo](https://user-images.githubusercontent.com/78182559/144771176-9ada5d36-083c-44ae-b127-d9b61e7a9243.png)

Para esta prueba se puede visualizar como el test no pudo ingresar al detalle del album. Se podría considerar que la heuristica implementada en el algortimo de exploracion no fue muy asertada para la aplicacion.

## Pruebas e2e con Espresso
Las pruebas con Espresso encuentra en el codigo fuente de la aplicacion. Para ejecutarlas, se deberá descargar el proyecto y correrlas en Android.
## Conclusiones de estrategia de pruebas

En general, la mayor parte de esta estrategia de pruebas se basaba en favorecer al criterio de accesibilidad de la aplicación. Gran parte de los cambios presentados por la aplicación en este Sprint fueron para favorecer la accesibilidad. Si se comparan la aplicación del Sprint 2 con esta, se podrá notar como se cambiaron algunos de los colores en los botones y títulos para mejorar el contrate, y también se puede apreciar como se incrementaron el tamaño de algunos botones para mejorar su selección al momento de navegar a través de la aplicación. Las pruebas aleatorias y sistemáticas de exploración, junto con las pruebas e2e, ayudaron en la validación de que las funcionalidades de la aplicación se mantuvieran acorde a lo planteado inicialmente. En general, se considera que las pruebas fueron un éxito. 

# Reuniones
## Reunion de semana 1
### Participantes
* Anderson Cáceres Padilla
### Temas tratados
* Reestructuración de tablero Kamban.
* Inquietudes respecto a la accesibilidad en aplicaciones móbiles.
### Compromisos
* Estudiar y resolver inquietudes relacionadas con el contenido de la semana.
* Atender los comentarios de los tutores una vez publiquen la nota y su respectiva retroalimentacion.
## Reunion de semana 2
### Participantes
* Anderson Cáceres Padilla
### Temas Tratados
* Atencion a comentarios de retroalimentación.
* Mejoras de accesibilidad e internacionalización de la aplicación.
### Compormisos
* Culminar pendientes de aplicación.
