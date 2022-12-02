Micro Optimizaciones Sprint 3

Para realizar las micro optimizaciones, se utilizó la herramienta de análisis estático de código incorporada en Android Studio.

## Micro optimizaciones realizadas:

* Eliminar importaciones no usadas.

![image](https://user-images.githubusercontent.com/98791998/204970201-23e0ff79-9609-4f31-ac83-21de52da4c8b.png)

* Eliminar dependencias obsoletas en el Gradle.

![image](https://user-images.githubusercontent.com/98791998/204970350-fb9f095e-bc03-4d87-b53b-4bf872122366.png)

* Eliminar parentesis innecesarios en llamados de expresiones lambas

![image](https://user-images.githubusercontent.com/98791998/204970537-9692c8f5-7ab6-4ca0-b307-9edf33bc6fe5.png)

* Eliminar parámetros que nunca son usados en los constructores.

![image](https://user-images.githubusercontent.com/98791998/204970574-78e15342-f0ca-4a9a-8592-cb9a61b10373.png)

## Optimización Memoria

* Se realiza optimización en recursos de memoria disminuyendo el tamaño de las imagenes de la APP; el cambio se evidencia agregando nuevos archivos de configuración los archivos de la carpeta drawable-v24

* Para mejorar el consumo de memoria en la App  utilizamos recyclerView, donde lo usamos como una forma de reutilización. 
