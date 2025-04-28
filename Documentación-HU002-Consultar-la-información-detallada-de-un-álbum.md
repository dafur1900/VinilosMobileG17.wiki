Id: HU02

Nombre: Consultar la información detallada de un álbum

**Como** usuario visitante **quiero** ver el detalle de un álbum **para** ampliar la información sobre él

**Criterios de Aceptación:**

**CA01:** Al seleccionar un álbum de la lista, se debe mostrar una pantalla con la información detallada del álbum.

**CA02:** La información detallada del álbum debe incluir al menos el título, el artista, el año de lanzamiento y la lista de canciones.

**CA03:** La pantalla de detalle debe ofrecer una opción para volver a la lista de álbumes.

**CA04:** Si la información del álbum incluye una portada, esta debe mostrarse en la pantalla de detalle.

**Estrategia de Pruebas**
Nuestra estrategia de pruebas para esta historia de usuario se centrará en verificar que la funcionalidad de visualización del detalle de un álbum se implemente correctamente y cumpla con los criterios de aceptación definidos. Utilizaremos pruebas de interfaz de usuario (UI) con Espresso para simular las interacciones del usuario y verificar el comportamiento de la aplicación.

**Niveles de Prueba:**

Pruebas de Interfaz de Usuario (UI): Utilizaremos Espresso para interactuar con la interfaz de usuario de la aplicación y verificar que al seleccionar un álbum de la lista, se navegue correctamente a la pantalla de detalle y que la información mostrada sea la esperada.

**Casos de Prueba:**

**Verificación de la navegación al detalle del álbum:**

**Pasos:**
1. Abrir la aplicación.
2. Visualizar la lista de álbumes.
3. Seleccionar un álbum específico de la lista.

**Resultado Esperado:** Se debe navegar a la pantalla de detalle del álbum seleccionado.

**Verificación de la información básica del álbum:**

**Pasos:**
1. Navegar a la pantalla de detalle de un álbum (como en el caso de prueba anterior).

**Resultado Esperado:** La pantalla de detalle debe mostrar el título, el artista y el año de lanzamiento del álbum.

**Verificación de la lista de canciones:**
**Pasos:**
1. Navegar a la pantalla de detalle de un álbum.

**Resultado Esperado:** La pantalla de detalle debe mostrar una lista de las canciones del álbum (si la información está disponible).

**Verificación del botón de retroceso:**

**Pasos:**
1. Navegar a la pantalla de detalle de un álbum.
2. Presionar el botón para volver a la lista de álbumes.

**Resultado Esperado:** Se debe volver a la pantalla que muestra la lista de álbumes.

**Verificación de la visualización de la portada (si existe):**

**Pasos:**
1. Navegar a la pantalla de detalle de un álbum que tiene una portada asociada.

**Resultado Esperado:** La portada del álbum debe ser visible en la pantalla de detalle.