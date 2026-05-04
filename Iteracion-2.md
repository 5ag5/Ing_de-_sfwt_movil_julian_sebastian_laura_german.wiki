


## Reuniones del equipo
[Link-reunion-equipo-semana-5](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQCtuJSiWEkeTYOeZZkDiVA4AfMP9qH-IpGwEyt4MHYOgoc)

Link-reunion-equipo-semana-6


## Estrategia de pruebas
[ESTRATEGIA.DE.PRUEBAS.V1 - IT2.pdf](https://github.com/user-attachments/files/27326917/ESTRATEGIA.DE.PRUEBAS.V1.-.IT2.pdf)

## Diseño de Arquitectura

### Explicación del diagrama de paquetes
El diagrama de paquetes muestra cómo se organiza internamente la aplicación Android Vinilos. La estructura separa la interfaz de usuario en ui, la lógica de negocio en domain, el acceso a datos en data y la configuración de dependencias en di. Esta división permite mantener una arquitectura MVVM más ordenada, donde cada paquete tiene una responsabilidad clara.
Además, se evidencia que la aplicación puede consumir información desde la API REST mediante remote, almacenar datos localmente mediante local y transformar objetos entre capas usando mappers. Esta organización facilita el mantenimiento, las pruebas y la evolución de las historias HU01 a la HU05.

<img width="1035" height="709" alt="image" src="https://github.com/user-attachments/assets/528682c6-7e3c-48a9-a384-4222827a0c60" />


### Explicación del diagrama de componentes
El diagrama de componentes representa el flujo general de comunicación entre las partes principales de la aplicación. El usuario interactúa con las pantallas Android, estas se apoyan en el ViewModel o casos de uso, y posteriormente se consulta el repositorio para obtener la información de álbumes.
El repositorio actúa como intermediario entre el dominio y las fuentes de datos. Puede obtener información desde la API REST usando Retrofit o desde la base local Room. También se incluye Espresso como componente de pruebas, ya que permite validar el comportamiento de la interfaz y comprobar que las pantallas principales funcionen correctamente.

<img width="443" height="1112" alt="image" src="https://github.com/user-attachments/assets/e69bc90a-a067-44ba-b4c6-9064e654916f" />


### Explicación del diagrama de clases
El diagrama de clases detalla las clases e interfaces principales que participan en las historias de usuario relacionadas con álbumes. La clase Album representa el modelo de dominio usado por la aplicación, mientras que AlbumDto representa los datos recibidos desde la API y AlbumEntity representa los datos almacenados localmente.
También se muestra cómo VinilosApiService, ServiceAdapter, AlbumRepositoryImpl, AlbumMapper y los casos de uso colaboran para obtener, transformar y entregar la información a las pantallas. Esta separación permite que la UI no dependa directamente de Retrofit ni de Room, sino de una capa de dominio más estable y fácil de probar.

<img width="443" height="1112" alt="image" src="https://github.com/user-attachments/assets/f93da6cf-8494-47ef-8031-b1c2b13fdd9b" />
