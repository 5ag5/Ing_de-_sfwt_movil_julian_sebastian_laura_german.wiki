## Reuniones del equipo
[Link-reunion-equipo-semana-3](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQACHt9Nz2z3Sq3YcX84KIRsAcQ1_w2NvNaQkDoJI6MVjB4?e=AmBro0&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

[Link-reunion-equipo-semana-4](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQANuxWrW48bSaQ9HHrthWFSAffVgDyFYd7Myz4UlosTHxA?email=jf.dazar1%40uniandes.edu.co&e=oShU9X)


## Estrategia de pruebas
[ESTRATEGIA DE PRUEBAS V0.pdf](https://github.com/user-attachments/files/26882049/ESTRATEGIA.DE.PRUEBAS.V0.pdf)

## Diseño de Arquitectura

### Explicación del diagrama de paquetes
El diagrama de paquetes muestra cómo se organiza internamente la aplicación Android Vinilos. La estructura separa la interfaz de usuario en ui, la lógica de negocio en domain, el acceso a datos en data y la configuración de dependencias en di. Esta división permite mantener una arquitectura MVVM más ordenada, donde cada paquete tiene una responsabilidad clara.
Además, se evidencia que la aplicación puede consumir información desde la API REST mediante remote, almacenar datos localmente mediante local y transformar objetos entre capas usando mappers. Esta organización facilita el mantenimiento, las pruebas y la evolución de las historias HU01 y HU02.

<img width="1843" height="984" alt="image" src="https://github.com/user-attachments/assets/34671177-4e41-4c1e-be22-342859134d3e" />


### Explicación del diagrama de componentes
El diagrama de componentes representa el flujo general de comunicación entre las partes principales de la aplicación. El usuario interactúa con las pantallas Android, estas se apoyan en el ViewModel o casos de uso, y posteriormente se consulta el repositorio para obtener la información de álbumes.
El repositorio actúa como intermediario entre el dominio y las fuentes de datos. Puede obtener información desde la API REST usando Retrofit o desde la base local Room. También se incluye Espresso como componente de pruebas, ya que permite validar el comportamiento de la interfaz y comprobar que las pantallas principales funcionen correctamente.

<img width="443" height="1112" alt="image" src="https://github.com/user-attachments/assets/e69bc90a-a067-44ba-b4c6-9064e654916f" />


### Explicación del diagrama de clases
El diagrama de clases detalla las clases e interfaces principales que participan en las historias de usuario relacionadas con álbumes. La clase Album representa el modelo de dominio usado por la aplicación, mientras que AlbumDto representa los datos recibidos desde la API y AlbumEntity representa los datos almacenados localmente.
También se muestra cómo VinilosApiService, ServiceAdapter, AlbumRepositoryImpl, AlbumMapper y los casos de uso colaboran para obtener, transformar y entregar la información a las pantallas. Esta separación permite que la UI no dependa directamente de Retrofit ni de Room, sino de una capa de dominio más estable y fácil de probar.

<img width="443" height="1112" alt="image" src="https://github.com/user-attachments/assets/f93da6cf-8494-47ef-8031-b1c2b13fdd9b" />




## **Resultados pruebas E2E**
* **HU01 - Consultar catálogo de álbumes**


<img width="900"  src="https://github.com/user-attachments/assets/0dbb656a-3493-4422-9264-d65ae6562954" />

[Ver video](https://drive.google.com/file/d/1kMerzaBtNNMsEyj7QoedlLoLAEtFnRvN/view?usp=sharing)

**Análisis:**

La imagen muestra el reporte generado por Gradle 8.7 tras ejecutar las pruebas de interfaz (E2E) con Espresso para la HU01. Se ejecutaron 4 tests dentro del paquete com.tsdc.vinilos, obteniendo 0 failures, 0 skipped y una duración total de 14.186s, alcanzando un 100% de éxito. Estas pruebas validan que la actividad principal se inicia correctamente, que se muestra el encabezado de la librería al navegar a la sección de álbumes, que el catálogo despliega los títulos esperados y que el filtro de búsqueda funciona adecuadamente. El resultado confirma que el flujo completo de consulta del catálogo de álbumes opera según lo esperado.


* **HU02 - Consultar información detallada de un álbum**

<img width="900" src="https://github.com/user-attachments/assets/ad024b86-af40-4212-9342-8e31e2613187" />

[Ver video](https://drive.google.com/file/d/1Tg8yDr4RhaDXQuXFt-77c2xI-4ihP9VQ/view?usp=sharing)

**Análisis:**

La imagen presenta el reporte de ejecución de la clase `AlbumDetailE2ETest`, perteneciente al paquete `com.tsdc.vinilos`, realizado sobre un emulador Medium Phone (AVD) con Android 14. En total se ejecutaron 4 pruebas, sin fallos ni omisiones (0 failures, 0 skipped), con una duración de 44.274 segundos, alcanzando una tasa de éxito del 100%.

Las pruebas verifican el correcto funcionamiento del flujo de consulta del detalle de un álbum: primero, que al seleccionar el primer elemento del listado se navega adecuadamente a la vista de detalle (`fromAlbumsTab_tapFirstItem_showsAlbumDetail`); segundo, que se despliegan correctamente los metadatos del álbum (`showsAlbumMetadata`); tercero, que se visualizan tanto la descripción como el botón de regreso (`showsDescriptionAndBackButton`); y finalmente, que al utilizar dicho botón se retorna al listado de álbumes (`fromAlbumDetail_tapBack_returnsToAlbumsTab`).

En conjunto, los resultados evidencian que el flujo completo de visualización del detalle de un álbum se ejecuta de manera correcta y consistente, cumpliendo con los criterios funcionales esperados.

## **Retrospectiva de la iteración 1**
[Retrospectiva Sprint 1.pdf](https://github.com/user-attachments/files/27326877/Retrospectiva.Sprint.1.pdf)


