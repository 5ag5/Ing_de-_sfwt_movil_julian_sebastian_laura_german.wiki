### **Reunión de equipo W3**
[Link-reunion-equipo](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQACHt9Nz2z3Sq3YcX84KIRsAcQ1_w2NvNaQkDoJI6MVjB4?e=AmBro0&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

### **Reunión de equipo W4**
[Link-reunion-equipo](https://uniandes-my.sharepoint.com/:v:/g/personal/l_pinzonm2_uniandes_edu_co/IQANuxWrW48bSaQ9HHrthWFSAffVgDyFYd7Myz4UlosTHxA?email=jf.dazar1%40uniandes.edu.co&e=oShU9X)

### **Estrategia de pruebas**
[ESTRATEGIA DE PRUEBAS V0.pdf](https://github.com/user-attachments/files/26882049/ESTRATEGIA.DE.PRUEBAS.V0.pdf)


### **Resultados pruebas E2E**
* **HU01 - Consultar catálogo de álbumes**


<img width="900"  src="https://github.com/user-attachments/assets/0dbb656a-3493-4422-9264-d65ae6562954" />

**Análisis:**

La imagen muestra el reporte generado por Gradle 8.7 tras ejecutar las pruebas de interfaz (E2E) con Espresso para la HU01. Se ejecutaron 4 tests dentro del paquete com.tsdc.vinilos, obteniendo 0 failures, 0 skipped y una duración total de 14.186s, alcanzando un 100% de éxito. Estas pruebas validan que la actividad principal se inicia correctamente, que se muestra el encabezado de la librería al navegar a la sección de álbumes, que el catálogo despliega los títulos esperados y que el filtro de búsqueda funciona adecuadamente. El resultado confirma que el flujo completo de consulta del catálogo de álbumes opera según lo esperado.


* **HU02 - Consultar información detallada de un album**

<img width="900" src="https://github.com/user-attachments/assets/ad024b86-af40-4212-9342-8e31e2613187" />

**Análisis:**

La imagen presenta el reporte de ejecución de la clase `AlbumDetailE2ETest`, perteneciente al paquete `com.tsdc.vinilos`, realizado sobre un emulador Medium Phone (AVD) con Android 14. En total se ejecutaron 4 pruebas, sin fallos ni omisiones (0 failures, 0 skipped), con una duración de 44.274 segundos, alcanzando una tasa de éxito del 100%.

Las pruebas verifican el correcto funcionamiento del flujo de consulta del detalle de un álbum: primero, que al seleccionar el primer elemento del listado se navega adecuadamente a la vista de detalle (`fromAlbumsTab_tapFirstItem_showsAlbumDetail`); segundo, que se despliegan correctamente los metadatos del álbum (`showsAlbumMetadata`); tercero, que se visualizan tanto la descripción como el botón de regreso (`showsDescriptionAndBackButton`); y finalmente, que al utilizar dicho botón se retorna al listado de álbumes (`fromAlbumDetail_tapBack_returnsToAlbumsTab`).

En conjunto, los resultados evidencian que el flujo completo de visualización del detalle de un álbum se ejecuta de manera correcta y consistente, cumpliendo con los criterios funcionales esperados.