Micro Optimizaciones Sprint 2

Para realizar las micro optimizaciones, se utilizó la herramienta de análisis estático de código incorporada en Android Studio.

## Micro optimizaciones realizadas:

* Eliminar importaciones no usadas.

![image](https://user-images.githubusercontent.com/98791998/201991749-4a86c454-a9c7-4eff-9c25-76a92a11ce59.png)

* Eliminar dependencias obsoletas en el Gradle.

![image](https://user-images.githubusercontent.com/98791998/201991508-20bf01fc-819c-424f-86fc-92660216093c.png)

* Eliminar parámetros que nunca son usados en los contructores.
# 
![image](https://user-images.githubusercontent.com/98791998/201991223-76fe91ac-dc32-42cf-b6e9-2724874dc96e.png)

* Eliminar parentesis innecesarios en llamados de expresiones lambas

![image](https://user-images.githubusercontent.com/98791998/201992624-4f15d44a-6c0e-4c61-8a36-000118c985e7.png)

* Se utiliza expresiones lambda para simplificar líneas de código y generar un código más limpio. Se realiza en cada una de las clases del paquete Util y ViewModel
 
![image](https://user-images.githubusercontent.com/98791998/202104378-7778d18d-ea83-49c2-b2cf-6b4a5590ebcd.png)

![image](https://user-images.githubusercontent.com/98791998/202104869-360a6eb2-a6cc-4ff2-9c47-179ee72e8e3b.png)

## Optimización Memoria


Se realiza optimización en recursos de memoria disminuyendo el tamaño de las imagenes de la APP; el cambio se evidencia agregando nuevos archivos de configuración los archivos de la carpeta drawable-v24
