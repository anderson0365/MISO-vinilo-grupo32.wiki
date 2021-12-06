Documentacion de Sprint 2
# Consideraciones a tener en cuenta sobre Sprint
El unico integrante del grupo que trabajo en este Sprint fue Anderson Cáceres Padilla. Se agrego al código la HU03.
# Burndown Chart Sprint 1
![image](https://user-images.githubusercontent.com/78182559/141707378-0b1de08e-df28-48f6-bb61-883241aca3f6.png)

Debido a que solo se logro completar  satisfactoriamente una HU de 3 PHU en el Sprint 1, la nueva velocidad neta del Sprint será de 3 PHU.
# APK de Sprint 2
El APK de la primera versión (VinilosAPP_v2.apk) de la aplicacion lo podrá encontrar en la ruta https://github.com/anderson0365/MISO-vinilo-grupo32/tree/main/APK/Version2
# Arquitectura (Actualizada)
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
# Micro optimizaciones
Las siguientes optimizaciones fueron sugerencias arrojadas por Android Lint y aplicadas en el desarrollo de la aplicación:
## Performance
El Android Lint mencionaba algunas sugerencias de performance que no podían ser acatadas debio al impacto que tenia su cambio. En general, solo se eliminaron recursos no utilizados.
### Recursos no utilizados
La siguiente imagen muestra los recursos eliminados de la aplicacion
![1-Performance-Unused resources](https://user-images.githubusercontent.com/78182559/142784720-9c32a528-cb67-4303-84e5-2974ccec6ce0.png)
### Otras micro optimizaciones implementadas en la aplicacion
***Optimización de Seguridad (Android Manifest)***
![2-Security-android backup content](https://user-images.githubusercontent.com/78182559/142784786-67981c98-5358-4bba-820a-a8644e5941b0.png)
***Metodo no nesesario***
![3-Security-metodo inesesario](https://user-images.githubusercontent.com/78182559/142784818-6bdf5477-b4ba-465f-8927-14b2f941c8c7.png)
***Propiedad no nesesaria***
![4-Security-porpiedad inesesaria](https://user-images.githubusercontent.com/78182559/142784889-a16f33d4-f050-4800-b45c-bf3456abc78c.png)
***Clase no utilizada***
![5 - Clase no usada](https://user-images.githubusercontent.com/78182559/142784899-b4e0223c-3ec6-49b0-88ca-555daecfb400.png)

Tambien se eliminaron algunos imports no utilizados por las clases.

# Perfilamientos
Los siguientes perfilamientos fueron hechos previos a la aplicacion de las micro optimizaciones
* Simulador Nexus API 19 : https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/EWTxt0V3SFBElw_vJ2JKH1sBfyQcIcOyTk07OXI-p_hC9w?e=KQgsCF
* Simulador Pixel API 22 : https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/EZwuUfaehYlMmhDFWOmkjqYBgGVMDRS9l188J99-ZO4WKg?e=lvdobd
* Simulador Pixel 3a XL API 30: https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/EfQxTuaGx1FIvId--6MliUQBCNd2XfhvVpG2DpTYt1cmlA?e=AXSD9j
### Conclusiones de perfilamiento

En cuanto al consumo de CPU, se puede visualizar, que los picos de consumo son los normales. Solo se efectúan cuando hay una interacción del usuario con las actividades y los frames, lo cual genera que se carguen nuevas actividades o datos en la aplicación. SE puede apreciar también que estos picos dependen del tipo de dispositivo simulador.
En cuanto al consumo de Memoria RAM, se ve una grafica bastante estable. El consumo no es muy elevado (normalmente se encuentra por debajo de los 60 MB) y además no se detecta perdida de memoria o picos esporádicos muy altos. El consumo usualmente se eleva cuando hay transiciones entre actividades, lo cual es normal en las aplicaciones.
En cuanto al consume de  red, este en general es bastante bajo, y se logra visualizar como la programación de la cache en memoria RAM ayuda a que no se repitan múltiples consultas a la red mientras la a aplicación se encuentre en ejecución y allá consultado recientemente los mismos datos.

### Perfilamiento posterior a micro optimizaciones
Los cambios sobre la aplicacion relamente no fueron muy apreciables en cuanto al rendimiento, por lo que no se logra visualizar en las metricas de Android Studio un cambio apreciable en el comportamiento en genral de la CPU, Memoria RAM y Red.

# Pruebas
El documento correspondiente a la estrategia de prueba usada lo podrá encontrar aca: https://uniandes-my.sharepoint.com/:w:/g/personal/al_caceres_uniandes_edu_co/EXti0RgJjA5BrR7tKjSto9gBTZk4Zu0av6QCTdl1-Swbjg?e=USBj3s
## Pruebas manuales
Link: https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/EfqUvdJL_QtHts4s89r-7DEB8YUUU06wVThoFIyCcNiFLw?e=NQWIH6
## Pruebas de reconocimiento aleatorias
Link: https://uniandes-my.sharepoint.com/:v:/g/personal/al_caceres_uniandes_edu_co/Ef5wimm4B1JGjIzX63pisl0BI3JGbvilCoP0Ob3ZAMOpSg?e=qGZn4D
## Pruebas de reconocimiento sistemáticas con Robot:
### Grafo generado de exploracion sistemática
![Robot-Exploracion Sistemática](https://user-images.githubusercontent.com/78182559/142786854-fdfb8bbc-2887-472f-8fff-3bb9137704b8.png)
### Grafico de rendimiento arrojado
![Robot-Rendimiento](https://user-images.githubusercontent.com/78182559/142786907-6e3557fc-b980-4702-8db7-9db939d20c4f.png)
### Recomendaciones de Accesibilidad
![Robot-Accesibilidad](https://user-images.githubusercontent.com/78182559/142786946-b4c22298-48d1-4195-99aa-7ed59079c4d0.png)
## Pruebas e2e con Espresso
Las pruebas correspondientes a lo desarrollado en este sprint lo encontrará en la ultima version del codigo, las cuales podra ejecutar en Android Studio.
## Conclusiones de estrategia de pruebas aplicada 
Las pruebas tenían como objetivo validar que el funcionamiento esperado de la aplicación fuera acorde a lo propuesto y que los flujos entre las actividades fueran los correctos, lo cual se logró satisfactoriamente. No se generó reporte de incidencia alguna.
# Reuniones
## Reunion de semana 1
### Participantes
* Anderson Cáceres Padilla
### Temas tratados
* Faltantes de entrega de sprint 1.
* Posibles comentarios de los tutores respecto  a la entrega.
* Inquietudes sobre el contenido de la semana.
### Compromisos
* Estudiar y resolver inquietudes relacionadas con el contenido de la semana.
* Atender los comentarios de los tutores una vez publiquen la nota y su respectiva retroalimentacion.
## Reunion de semana 2
### Participantes
* Anderson Cáceres Padilla
### Temas tratados
* Atencion a comentarios de tutores
* Inquietudes respecto a la entrega del sprint
* Faltantes en entrega de Sprint 2
* Desarrollo de HU03
### Compromisos
* Terminar faltantes de Sprint 2 antes de la fecha límite.
# Retrospectiva
![image](https://user-images.githubusercontent.com/78182559/143790346-600ec96d-9d96-457e-9b47-246143f3d501.png)
