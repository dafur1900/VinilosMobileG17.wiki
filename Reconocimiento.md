**# Resultados pruebas de reconocimiento**

Para realizar la ejecución de las pruebas de reconocimiento se utilizó la herramienta Test Lab de Firebase. Una vez finalizado el desarrollo con todos los temas de accesibilidad, micro optimizaciones y buenas prácticas de desempeño, se generó el archivo apk que posteriormente se cargó en la herramienta Test Lab para que realizara las respectivas pruebas. A continuación se presentan los resultados obtenidos

## Estadísticas de rastreo
* Duración: 3m 32s
* Acciones: 143
* Actividades: 5
* Pantallas: 24

## Gráfico de rastro
En primer lugar, este fue el gráfico de rastreo generado tras las pruebas, donde se muestra toda la navegación que se llevó a cabo durante las pruebas y como fue el flujo de las mismas.
![image](https://github.com/user-attachments/assets/4df1af82-f653-4e99-8f6b-af7ad0ec5132)

## Video del funcionamiento de la aplicación
[Vinilos](https://drive.google.com/file/d/1C_PAfc1yGk6rfDqqy89I9cEjPQ2WgNre/view?usp=sharing)

## Rendimiento del aplicativo
Test Lab, también da un reporte de desempeño del aplicativo mientras se realizan las pruebas. A destacar podemos observar la gráfica de uso de CPU del aplicativo en la que se puede destacar que el pico más alto de consumo de CPU se vio cuando se navegó al listado de artistas, específicamente en ArtistFragment.
![image](https://github.com/user-attachments/assets/040f8c1f-3461-4c7d-89af-e842a1affdb7)

## Accesibilidad
Por último, se presentó un informe de accesibilidad donde se encontraron algunos hallazgos a tener en cuenta. El informe se divide en categorías según la criticidad de los problemas, encontrando así 3 problemas en la categoría de Advertencias a los cuales se les debería dar mayor prioridad. Estos problemas encontrados, se reportaron como bugs para una próxima etapa del proyecto. Ademas en la raíz del proyecto en la carpeta 2 se encuentran las evidencias de otra herramienta que se uso, Accesibility Scanner de google para ello se instalo en el emulador, ahi de pueden ver a detalle los hallazgos.

A continuación se muestra un resumen del informe de accesibilidad obtenido en Test Lab

![image](https://github.com/user-attachments/assets/752ac663-4eff-48fe-8b4b-be9eabd5397a)

![image](https://github.com/user-attachments/assets/4f0a7b71-9b86-41dd-8ac3-552ad41f0899)

![image](https://github.com/user-attachments/assets/bcd22ee8-c97a-46e6-b9bd-227f62f89035)

![image](https://github.com/user-attachments/assets/e7aa76e1-3b2a-47f3-b7e7-2f0fc764600b)

![image](https://github.com/user-attachments/assets/2b6d6754-bca2-41a5-9e70-cd5b3c503fec)

## Conclusiones
Finalmente, se puede concluir que luego de las pruebas de reconocimiento realizadas no se encontró ni se reportó ningún error de funcionamiento en el aplicativo.



