## Reuniones del equipo
[Link-reunion-equipo-semana-7]

[Link-reunion-equipo-semana-8]


## Estrategia de pruebas
[ESTRATEGIA.DE.PRUEBAS.V1 - IT2.pdf]

## Diseño de Arquitectura

### Explicación del diagrama de paquetes
El diagrama de paquetes muestra cómo se organiza internamente la aplicación Android Vinilos. La estructura separa la interfaz de usuario en ui, la lógica de negocio en domain, el acceso a datos en data y la configuración de dependencias en di. Esta división permite mantener una arquitectura MVVM más ordenada, donde cada paquete tiene una responsabilidad clara.
Además, se evidencia que la aplicación puede consumir información desde la API REST mediante remote, almacenar datos localmente mediante local y transformar objetos entre capas usando mappers. Esta organización facilita el mantenimiento, las pruebas y la evolución de las historias HU01 a la HU08.

<img width="1163" height="797" alt="image" src="https://github.com/user-attachments/assets/3fc59c20-5e83-4de7-b87b-40dd5137dba8" />

### Explicación del diagrama de componentes
El diagrama de componentes representa el flujo general de comunicación entre las partes principales de la aplicación. El usuario interactúa con las pantallas Android, estas se apoyan en el ViewModel o casos de uso, y posteriormente se consulta el repositorio para obtener la información de álbumes.
El repositorio actúa como intermediario entre el dominio y las fuentes de datos. Puede obtener información desde la API REST usando Retrofit o desde la base local Room. También se incluye Espresso como componente de pruebas, ya que permite validar el comportamiento de la interfaz y comprobar que las pantallas principales funcionen correctamente.

<img width="2057" height="875" alt="diagram-10320940526080744553" src="https://github.com/user-attachments/assets/7fc28851-15d5-4130-a779-de10a8aa22fd" />


### Explicación del diagrama de clases
El diagrama de clases detalla el flujo iniciando en la capa de presentación (screens), que invoca casos de uso en el dominio.
Los casos de uso dependen de interfaces de repositorio, las cuales son implementadas en la capa de datos.
Estas implementaciones interactúan con fuentes remotas (API) y locales (DAO), usando mappers para transformar entre DTOs, entidades y modelos de dominio. Esta separación permite que la UI no dependa directamente de Retrofit, sino de una capa de dominio más estable y fácil de probar.

<img width="2374" height="424" alt="diagram-14410252799421000593" src="https://github.com/user-attachments/assets/6330249f-d947-45fc-bb50-e8ed1c8f2ea9" />


## Caché local con Room
La app guarda en SQLite (Room) copias de los datos que vienen del API en Railway, para poder mostrarlos cuando no hay red o la petición falla.

### Comportamiento
Si la red responde bien: se obtienen datos del servidor, se muestran al usuario y se actualiza la caché (listas completas se reemplazan; el detalle de un álbum o artista se guarda por fila).
Si la red falla: se intenta leer lo último guardado en Room. Si hay datos guardados, se muestran; si la caché está vacía, se propaga el error como antes.

### Alcance
Álbumes: lista y detalle por ID.

Artistas: lista y detalle por ID (los favoritos siguen en su propia tabla; no se mezclan con la lista en caché).

Coleccionistas: lista.

### Notas
No hay caducidad por tiempo (TTL) ni borrado automático: la caché se renueva cuando una petición exitosa vuelve a escribir en Room, o desaparece si el usuario borra datos de la app o desinstala.
Con conectividad normal, siempre se prioriza el backend; la caché no oculta datos nuevos en el servidor.
