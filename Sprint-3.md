## Reuniones del equipo
[Link-reunion-equipo-semana-7](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQA6tALLK73OS5akxb1of7UPATqtExOtVbj6ldiqd_BaLD4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=4Sfiu5)

[Link-reunion-equipo-semana-8](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQDJgiEESvkvTYAze2z2Q2QPAY7WuQNHHfqb0O0AMUpSWhQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=l8IZRw)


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

# Pruebas exploratorias - Monkeys

## Evidencias de la Ejecución Monkey

| Evidencia | Descripción | Imagen |
|------------|------------|---------|
| Evidencia 1 | Inicio de la ejecución de Monkey y configuración de parámetros. | <img src="https://github.com/user-attachments/assets/904047cd-b641-4905-b7db-c77a1ae3b5cc" width="250"> |
| Evidencia 2 | Aplicación durante la ejecución de eventos aleatorios. | <img src="https://github.com/user-attachments/assets/df449ff7-39a0-4ddf-8f59-0480b2422f6d" width="250"> |
| Evidencia 3 | Registro de eventos generados por Monkey. | <img src="https://github.com/user-attachments/assets/9cdef955-249d-44bc-bc59-825a23bb652e" width="250"> |
| Evidencia 4 | Intentos de navegación hacia aplicaciones externas bloqueados por Monkey. | <img src="https://github.com/user-attachments/assets/1c2e0483-9883-4d5a-be95-23d88b23a303" width="250"> |
| Evidencia 5 | Finalización de la ejecución y resultados obtenidos. | <img src="https://github.com/user-attachments/assets/5466288d-961b-4329-8d6c-a5ec0b6a5ff9" width="250"> |

Nota: Si las imagenes se ven distorsionadas o muy pequeñas abrir en una pestaña nueva

## Aspectos evaluados

| Aspecto Evaluado | Resultado | Observaciones |
|------------------|-----------|--------------|
| Aplicación evaluada | com.tsdc.vinilos | Aplicación bajo prueba. |
| Herramienta utilizada | Monkey Testing | Generación automática de eventos aleatorios. |
| Semilla utilizada | 42 | Permite reproducir exactamente la misma ejecución. |
| Eventos configurados | 24.000 | Cantidad total de eventos planeados. |
| Tipos de eventos | Touch (60%), Motion (20%), Navigation (10%), Major Navigation (5%), Any Event (5%) | Distribución configurada para la prueba. |
| Eventos ejecutados (Prueba 1) | 12.774 | La ejecución se interrumpió antes de finalizar. |
| Eventos ejecutados (Prueba 2) | Más de 6.100 observados | La ejecución continuó normalmente en el fragmento analizado. |
| Crash de la aplicación | No detectado | No se encontraron errores tipo `FATAL EXCEPTION` o `CRASH` asociados a la aplicación. |
| ANR de la aplicación | No detectado | No se evidenciaron bloqueos de la aplicación bajo prueba. |
| ANR del sistema | Detectado | Se presentó un ANR en el launcher de Android (`com.google.android.apps.nexuslauncher`). |
| Salida de la aplicación | Sí | Monkey generó eventos de navegación que intentaron abrir aplicaciones externas y componentes del sistema. |
| Intentos de apertura de otras aplicaciones | Detectados | Se registraron intentos de acceso a Gmail, YouTube Music, Calendario y otros componentes del sistema, los cuales fueron bloqueados por la restricción del paquete evaluado. |
| Estabilidad general | Satisfactoria | La aplicación mantuvo su ejecución frente a miles de eventos aleatorios sin evidencias de fallos propios. |
| Resultado general | Aprobado con observaciones | No se identificaron fallos atribuibles a la aplicación; la interrupción observada correspondió a componentes del sistema Android. |
| Evidencias (videos)| [Links](https://drive.google.com/drive/folders/1G28WLpMxR9aqRPL-O7zY62Pha5BC9nCn?usp=sharing) | Capturas de pantalla, logs Monkey y registros Logcat. |

 ## Conclusiones
Las pruebas de reconocimiento realizadas mediante Monkey Testing permitieron explorar el comportamiento de la aplicación `com.tsdc.vinilos` frente a interacciones aleatorias simuladas. Durante las ejecuciones analizadas no se identificaron cierres inesperados (*crash*) ni bloqueos (*ANR*) atribuibles a la aplicación, lo que evidencia una adecuada capacidad de respuesta ante escenarios de uso no previstos.

# Pruebas exploratorias - Firebase
## Evidencias Pruebas de Reconocimiento

### Grafico de Rastreo
https://uniandes-my.sharepoint.com/:i:/g/personal/l_pinzonm2_uniandes_edu_co/IQA-U_Xj4Xk9QLbEI3IM6jDMARKsV-QWiqmBMsZqfTxmaCU?e=As5oXR

### Pantallazos de las Pantallas
<img width="1677" height="945" alt="image" src="https://github.com/user-attachments/assets/eab037c0-dcae-4199-a24a-1e64b11f6cef" />


### Video
https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQDzvevS57-eTaPTYaym1KvVARgwANer6Slwux9V-2RgYnY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=LWr54H

### Rendimiento
<img width="1269" height="462" alt="image" src="https://github.com/user-attachments/assets/9f72ba27-e711-4533-8186-32c94774163e" />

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