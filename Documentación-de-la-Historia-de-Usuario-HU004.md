**Id:** HU004

**Nombre:** Consultar la información detallada de un artista

**Como:** usuario visitante

**Quiero:** ver el detalle de un artista

**Para:** ampliar la información sobre él

**Criterios de Aceptación:**

**CA01:** Debe aparecer la foto del artista con su nombre en el encabezado de la foto.

**CA02:** Debe aparecer un texto con nombre completo, fecha de nacimiento y nacionalidad.

**CA03:** Debe aparecer un texto con su biografía.

**CA04:** Debe aparecer un botón en la parte inferior con la opción de volver al listado de artistas.

**Estrategia de Pruebas**

La estrategia de pruebas para esta historia de usuario se centrará en verificar que la pantalla de detalle de un artista se muestre correctamente y que todos los elementos de información y la funcionalidad de navegación hacia atrás cumplan con los criterios de aceptación definidos. Utilizaremos pruebas de interfaz de usuario (UI) con Espresso para simular las interacciones del usuario y verificar el comportamiento de la aplicación.

**Niveles de Prueba:**

**Pruebas de Interfaz de Usuario (UI): **
Utilizaremos Espresso para interactuar con la interfaz de usuario de la aplicación y verificar que al seleccionar un artista de la lista, se navegue correctamente a la pantalla de detalle y que la información (foto, nombre, datos personales, biografía y botón de volver) se muestre como se espera.

**Casos de Prueba:**

**Verificación de la navegación al detalle del artista:**

**Pasos:**

1. Abrir la aplicación.
2. Visualizar la lista de artistas.
3. Seleccionar un artista específico de la lista.

**Resultado Esperado:** Se debe navegar a la pantalla de detalle del artista seleccionado.

**Verificación del encabezado con foto y nombre:**

**Pasos:**
1. Navegar a la pantalla de detalle de un artista.

**Resultado Esperado:** En la parte superior de la pantalla debe mostrarse la foto del artista y justo debajo o superpuesto, su nombre.

**Verificación de la información personal:**

**Pasos:**
1. Navegar a la pantalla de detalle de un artista.
**Resultado Esperado:** Debe mostrarse un texto con el nombre completo del artista, su fecha de nacimiento y su nacionalidad.

**Verificación de la biografía:**

**Pasos:**
1. Navegar a la pantalla de detalle de un artista.

**Resultado Esperado:** Debe mostrarse un texto con la biografía del artista.

**Verificación del botón "Volver":**

**Pasos:**
1. Navegar a la pantalla de detalle de un artista.
**Resultado Esperado:** Debe haber un botón en la parte inferior de la pantalla con el texto "VOLVER" (o similar).

**Verificación de la funcionalidad del botón "Volver":**
**Pasos:**

1. Navegar a la pantalla de detalle de un artista.
2. Hacer clic en el botón "VOLVER".

**Resultado Esperado:** Se debe volver a la pantalla que muestra la lista de artistas.