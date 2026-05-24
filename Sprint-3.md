## Reuniones del equipo
[Link-reunion-equipo-semana-7]

[Link-reunion-equipo-semana-8]


## Estrategia de pruebas
[ESTRATEGIA.DE.PRUEBAS.V2 - IT3.pdf](https://uniandes-my.sharepoint.com/:b:/g/personal/l_pinzonm2_uniandes_edu_co/IQB_J2XfxBaHSKnkdJyfbAZWARL0m6ukLmnQZH8lFc6JvLM?e=AzKFGP)

## Reflexión retrospectiva sprint 2

[Reflexion Retrospectiva Sprint 2.pdf](https://uniandes-my.sharepoint.com/:b:/g/personal/l_pinzonm2_uniandes_edu_co/IQCvDso5_QbbQqiWSJRP2Y7wAfVezFVzus-vZ56A6gyM11U?e=U7ZRft)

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

## Accesibilidad — Vinilos App

| | |
|---|---|
| **Fecha** | 21 may 2026 |
| **Herramienta** | Google Accessibility Scanner |
| **App** | Android · Jetpack Compose |
| **Alcance** | 8 pantallas (reportes 1–8) |

## Objetivo

Documentar hallazgos de accesibilidad y las correcciones aplicadas (contraste, TalkBack, campos de búsqueda).

## Pantallas analizadas

| Tab / flujo | Pantalla |
|-------------|----------|
| HOME | Bienvenida + barra inferior |
| ALBUMS | Lista y detalle de álbum |
| ARTISTS | Lista y detalle de artista |
| COLLECTORS | Lista de coleccionistas |

## Hallazgos

| Tipo | Qué ocurría |
|------|-------------|
| **Contraste** | Grises claros (`#888888`, `#A0A7B5`, `#8C93A3`, dorado `#E0A126`) por debajo de 4.5:1 |
| **Descripciones duplicadas** | Nombre repetido (imagen + título); varios ítems con “Coleccionista” |
| **Texto no expuesto** | Bienvenida y búsqueda sin etiqueta accesible clara |

<img width="400" alt="screen2" src="https://github.com/user-attachments/assets/d47a731d-1cde-47a1-a0bb-205e5d37b458" />
<img width="400" alt="screen3" src="https://github.com/user-attachments/assets/fd9a8701-b228-413b-8a81-396f9b98664d" />
<img width="400" alt="screen4" src="https://github.com/user-attachments/assets/e595ac81-666e-41a2-a8c0-54848e76539e" />


<img width="400" alt="screen5" src="https://github.com/user-attachments/assets/ad966f37-eace-4d5e-af5d-e370b6808480" />
<img width="400" alt="screen6" src="https://github.com/user-attachments/assets/e64abd03-7357-4dfa-8339-b35ff16f34c9" />
<img width="400" alt="screen7" src="https://github.com/user-attachments/assets/2e04c5f8-3fd3-4f92-aeea-e53084a54203" />

## Correcciones


- **`navUnselected`** (`#5C5F66`) y **`accentGoldAccessible`** (`#7A5200`) en `ColorConstants`
- Barra inferior: color explícito en `Text` e `Icon` de cada pestaña
- Ítems de lista: `mergeDescendants` + descripción única; imágenes con `contentDescription = null`
- Detalle álbum/artista: portada + título en un solo nodo semántico
- Búsqueda: `label` + `semantics` (“Buscar coleccionistas”, etc.)

**Archivos principales:** `HomeScreen`, `Components`, `Album*`, `Artist*`, `Collector*`, `UiConstants.kt`

## Revalidación

```bash
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk


## Evidencias Pruebas de Reconocimiento

### Grafico de Rastreo
https://uniandes-my.sharepoint.com/:i:/g/personal/l_pinzonm2_uniandes_edu_co/IQA-U_Xj4Xk9QLbEI3IM6jDMARKsV-QWiqmBMsZqfTxmaCU?e=As5oXR

### Pantallazos de las Pantallas
<img width="1677" height="945" alt="image" src="https://github.com/user-attachments/assets/eab037c0-dcae-4199-a24a-1e64b11f6cef" />


### Video
https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQDzvevS57-eTaPTYaym1KvVARgwANer6Slwux9V-2RgYnY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=LWr54H

### Rendimiento
<img width="1269" height="462" alt="image" src="https://github.com/user-attachments/assets/9f72ba27-e711-4533-8186-32c94774163e" />

