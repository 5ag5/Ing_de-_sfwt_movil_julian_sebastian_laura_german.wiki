## Reuniones del equipo
[Link-reunion-equipo-semana-5](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQCtuJSiWEkeTYOeZZkDiVA4AfMP9qH-IpGwEyt4MHYOgoc)

[Link-reunion-equipo-semana-6](https://uniandes-my.sharepoint.com/:v:/g/personal/jf_dazar1_uniandes_edu_co/IQAhp5e0VbF3RbvQzhnwlCGRAUgHp9ryQ_qefw1UTUTSYHk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=PMRnYg)


## Estrategia de pruebas
[ESTRATEGIA.DE.PRUEBAS.V1 - IT2.pdf](https://github.com/user-attachments/files/27579891/ESTRATEGIA.DE.PRUEBAS.V1.-.IT2.pdf)

## Diseño de Arquitectura

### Explicación del diagrama de paquetes
El diagrama de paquetes muestra cómo se organiza internamente la aplicación Android Vinilos. La estructura separa la interfaz de usuario en ui, la lógica de negocio en domain, el acceso a datos en data y la configuración de dependencias en di. Esta división permite mantener una arquitectura MVVM más ordenada, donde cada paquete tiene una responsabilidad clara.
Además, se evidencia que la aplicación puede consumir información desde la API REST mediante remote, almacenar datos localmente mediante local y transformar objetos entre capas usando mappers. Esta organización facilita el mantenimiento, las pruebas y la evolución de las historias HU01 a la HU08.

<img width="1163" height="797" alt="image" src="https://github.com/user-attachments/assets/3fc59c20-5e83-4de7-b87b-40dd5137dba8" />

### Explicación del diagrama de clases
El diagrama de clases detalla el flujo iniciando en la capa de presentación (screens), que invoca casos de uso en el dominio.
Los casos de uso dependen de interfaces de repositorio, las cuales son implementadas en la capa de datos.
Estas implementaciones interactúan con fuentes remotas (API) y locales (DAO), usando mappers para transformar entre DTOs, entidades y modelos de dominio. Esta separación permite que la UI no dependa directamente de Retrofit, sino de una capa de dominio más estable y fácil de probar.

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
