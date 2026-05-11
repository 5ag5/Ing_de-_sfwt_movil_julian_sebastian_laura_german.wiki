


## Reuniones del equipo
[Link-reunion-equipo-semana-5](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQCtuJSiWEkeTYOeZZkDiVA4AfMP9qH-IpGwEyt4MHYOgoc)

[Link-reunion-equipo-semana-6](https://uniandes-my.sharepoint.com/:v:/g/personal/jf_dazar1_uniandes_edu_co/IQAhp5e0VbF3RbvQzhnwlCGRAUgHp9ryQ_qefw1UTUTSYHk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=PMRnYg)


## Estrategia de pruebas
[ESTRATEGIA.DE.PRUEBAS.V1 - IT2.pdf](https://github.com/user-attachments/files/27579891/ESTRATEGIA.DE.PRUEBAS.V1.-.IT2.pdf)

## Diseño de Arquitectura

### Explicación del diagrama de paquetes
El diagrama de paquetes muestra cómo se organiza internamente la aplicación Android Vinilos. La estructura separa la interfaz de usuario en ui, la lógica de negocio en domain, el acceso a datos en data y la configuración de dependencias en di. Esta división permite mantener una arquitectura MVVM más ordenada, donde cada paquete tiene una responsabilidad clara.
Además, se evidencia que la aplicación puede consumir información desde la API REST mediante remote, almacenar datos localmente mediante local y transformar objetos entre capas usando mappers. Esta organización facilita el mantenimiento, las pruebas y la evolución de las historias HU01 a la HU05.

<img width="1035" height="709" alt="image" src="https://github.com/user-attachments/assets/528682c6-7e3c-48a9-a384-4222827a0c60" />


### Explicación del diagrama de componentes
El diagrama de componentes representa el flujo general de comunicación entre las partes principales de la aplicación. El usuario interactúa con las pantallas Android, estas se apoyan en el ViewModel o casos de uso, y posteriormente se consulta el repositorio para obtener la información de álbumes.
El repositorio actúa como intermediario entre el dominio y las fuentes de datos. Puede obtener información desde la API REST usando Retrofit o desde la base local Room. También se incluye Espresso como componente de pruebas, ya que permite validar el comportamiento de la interfaz y comprobar que las pantallas principales funcionen correctamente.

<img width="1861" height="755" alt="diagram-8502060840490549692" src="https://github.com/user-attachments/assets/45eee847-53a9-4333-a043-5a533937e6e6" />

### Explicación del diagrama de clases
El diagrama de clases detalla el flujo iniciando en la capa de presentación (screens), que invoca casos de uso en el dominio.
Los casos de uso dependen de interfaces de repositorio, las cuales son implementadas en la capa de datos.
Estas implementaciones interactúan con fuentes remotas (API) y locales (DAO), usando mappers para transformar entre DTOs, entidades y modelos de dominio. Esta separación permite que la UI no dependa directamente de Retrofit, sino de una capa de dominio más estable y fácil de probar.

<img width="1902" height="423" alt="diagram-10919539456557189791" src="https://github.com/user-attachments/assets/21ceeb51-8f98-43d2-8534-1e43cf4edd64" />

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

## Micro optimizaciones
| Tipo | Cambio realizado | Optimización | Beneficio |
|---|---|---|---|
| feat | Configuración de Lint y SonarQube | Integración de análisis estático en `build.gradle.kts` | Detección automática de problemas de calidad, rendimiento y mantenibilidad |
| refactor | Limpieza de `MainActivity` | Eliminación de logs y código de debugging innecesario | Reduce trabajo en startup y mejora limpieza del código |
| refactor | Limpieza de `ArtistScreen` | Remoción de callbacks vacíos y placeholders innecesarios | Código más claro, mantenible y con menos ruido visual |
| refactor | Centralización de recursos UI | Creación de `DimensionConstants`, `TextSizeConstants` y `ColorConstants` | Evita magic numbers y mejora reutilización |
| refactor | Centralización de colores | Adición de colores reutilizables en `colors.xml` | Mayor consistencia visual y mantenibilidad |
| refactor | Centralización de textos | Migración de strings hardcodeadas a `strings.xml` | Facilita internacionalización y mantenimiento |
| fix | Corrección de `UiTestTags` duplicado | Eliminación de redeclaración y restauración de referencias | Recupera estabilidad del build y mejora organización de constantes |

Durante el proceso de micro-optimizaciones se implementaron mejoras enfocadas en calidad de código, mantenibilidad y buenas prácticas de desarrollo Android. Se integraron herramientas de análisis estático como Android Lint y SonarQube para identificar posibles problemas de rendimiento, duplicación y código innecesario.

Adicionalmente, se realizó limpieza de código de debugging, eliminación de callbacks vacíos y centralización de recursos reutilizables como colores, textos y dimensiones. También se reorganizaron constantes de UI y etiquetas de prueba para mejorar la separación de responsabilidades y reducir deuda técnica dentro del proyecto.

## Resultados del perfilamiento de la app

### Perfilamiento de memoria — Heap Dump

<img width="1232" height="1374" alt="image" src="https://github.com/user-attachments/assets/8afdc2fc-d05a-4a97-8ccd-149c86f3144e" />

Se realizó un análisis de memoria utilizando Android Profiler mediante la funcionalidad *Heap Dump*, mientras la aplicación ejecutaba flujos funcionales relacionados con la visualización de detalles de álbumes y navegación entre pantallas.

Durante la ejecución se observó:

- Uso estable de memoria durante la interacción con la aplicación.
- 0 leaks detectados, indicando ausencia de fugas de memoria evidentes.
- 0 duplicates críticos en objetos analizados.
- Correcto comportamiento de componentes Jetpack Compose y renderizado de imágenes.
- Consumo controlado de memoria Java y memoria nativa durante las pruebas.

El análisis permitió validar la estabilidad general del manejo de memoria y el comportamiento adecuado de la aplicación bajo escenarios normales de uso.

### Monitoreo en tiempo real — CPU y memoria

<img width="1600" height="578" alt="image" src="https://github.com/user-attachments/assets/52dd2b3f-9e69-4915-8622-ea4008cb77f4" />

Se realizó monitoreo en tiempo real utilizando Android Profiler durante la navegación e interacción continua con la aplicación, incluyendo carga de pantallas, visualización de detalles y consumo de datos desde el backend.

El análisis permitió observar:

- Uso estable de memoria durante toda la ejecución.
- Consumo de CPU controlado durante la navegación entre pantallas.
- Actividad normal de hilos (threads) asociados a renderizado, Compose y procesamiento interno.
- Ausencia de picos críticos o comportamiento anómalo en el consumo de recursos.
- Correcto comportamiento de la aplicación bajo interacción continua del usuario.

Los resultados evidencian un desempeño estable de la aplicación y un manejo adecuado de recursos durante escenarios normales de uso.

### Seguimiento de asignaciones de memoria (Java/Kotlin Allocations)

<img width="1600" height="137" alt="image" src="https://github.com/user-attachments/assets/5d90f681-178f-456f-b0b6-34d0667522a4" />

Se realizó monitoreo de asignaciones de memoria utilizando Android Profiler durante la navegación e interacción continua con la aplicación, incluyendo carga de pantallas, apertura de detalles y consumo de datos desde el backend.

Durante la ejecución se observaron múltiples eventos de asignación de memoria (allocations) asociados a renderizado de componentes Jetpack Compose, navegación y procesamiento de información de la aplicación.

El análisis evidenció:

- Comportamiento estable del consumo total de memoria durante toda la prueba.
- Ausencia de incrementos progresivos o patrones asociados a fugas de memoria.
- Manejo adecuado de memoria Java y memoria nativa.
- Correcta liberación y reutilización de recursos durante la interacción del usuario.
- Estabilidad de la aplicación bajo escenarios normales de navegación y uso.

Los resultados obtenidos permiten concluir que la aplicación mantiene un consumo controlado de memoria y un comportamiento estable durante la ejecución monitoreada.

## Resultados de las pruebas de la aplicacion hechas con Espresso

<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/c6c09ae2-ed9a-4de1-a6d1-91e74f5d3a2f" />

### Análisis de pruebas ejecutadas con Espresso, Compose UI Test y Gradle 8.7

De acuerdo con el reporte generado por Gradle 8.7, se ejecutaron 17 pruebas instrumentadas sobre la aplicación Android Vinilos. El resultado general fue exitoso: 17 pruebas ejecutadas, 0 fallidas, 0 omitidas, duración total de 34.914 segundos y tasa de éxito del 100%. Esto indica que, para los escenarios automatizados definidos, la aplicación respondió correctamente en el emulador/dispositivo de prueba y no presentó fallos de ejecución durante la validación.

Las pruebas cubren principalmente flujos de interfaz de usuario usando Espresso y Jetpack Compose UI Testing. En el repositorio se observa que las pruebas se encuentran bajo app/src/androidTest/java/com/tsdc/vinilos, lo cual confirma que son pruebas instrumentadas ejecutadas sobre un entorno Android real o emulado, no únicamente pruebas unitarias locales. Además, el proyecto tiene configuradas dependencias para espresso-core, androidx.test, ui-test-junit4 y AndroidJUnitRunner, lo que respalda la estrategia de pruebas de UI e integración en Androi

El resultado obtenido permite concluir que los escenarios funcionales principales definidos para la interfaz de usuario se comportan correctamente en el entorno de prueba utilizado. Las pruebas validan tanto navegación como renderizado de información y acciones básicas del usuario.

Clase de prueba | Cantidad | Resultado | Enfoque evaluado
-- | -- | -- | --
AlbumDetailE2ETest | 4 | 100% | Navegación desde álbumes hacia detalle, metadata, descripción y botón volver
AlbumScreenEspressoTest | 3 | 100% | Pantalla de álbumes, visualización de catálogo y búsqueda
ArtistDetailComposeTest | 5 | 100% | Detalle de artista, metadata, favoritos, botón seguir y navegación atrás
ArtistListComposeTest | 2 | 100% | Listado de artistas y filtrado por búsqueda
CollectorListComposeTest | 2 | 100% | Listado de coleccionistas y filtrado por correo
MainActivityEspressoTest | 1 | 100% | Arranque básico de la actividad principal

