# Reporte de Perfilamiento Sprint 2

Para realizar las pruebas de perfilamiento, usamos un emulador PIXEL XL API 33, donde se evidencia que las micro optimizaciones realizadas ayudaron a que la APP no presentara picos significativos en cuanto al consumo de recursos de Memoria y CPU.

En el siguiente enlace presentamos los video de las pruebas de perfilamiento realizadas.

* Device Pixel XL API 33

[Enlace Video Prueba Perfilamiento - Emulador](https://1drv.ms/v/s!AgjoTVEhwxqqiMxcXtDIVmiijKXjGQ?e=We6r50)

* Dispositivo Físico Huawei Mate 20 Lite
  * Android 10.0 (Q)
  * PROCESADOR | Kirin 710Mali G51-MP4
  * RAM 4GB

[Enlace Video Prueba Perfilamiento - Huawei Mate 20 Lite](https://drive.google.com/file/d/10wFmNGtOI7M_hiq5pFWLEdKx8lDPcyS0/view?usp=sharing)


# Análisis del perfilamiento.

### Antes de las Micro Optimizaciones

* El consumo de CPU en general al iniciar la APP es de un 1% a 5% cuando se realiza una consulta a la pantalla de listar álbumes, y detalle de un álbum.
* El consumo de MEMORIA No sobrepasa los 128M, aún cuando se realiza consultas de detalles o lista de artistas. 
* El consumo de la Energía es ligero, aún cuando se inicia la App, o se realizan consultas por las diferentes pantallas de la App.

![image](https://user-images.githubusercontent.com/98791998/202833477-4b1613e3-202c-43d5-aacb-73a1eeb205b2.png)


### Después de las Micro Optimizaciones

Después de realizar las Micro Optimizaciones sugeridas [Micro Optimizaciones](https://github.com/org-miso/mobile/wiki/Micro-Optimizaciones-Sprint-2), se puede apreciar una ligera mejora en el consumo de CPU en un 2%, y en MEMORIA de 8M.

* El consumo de CPU en general al iniciar la APP es de un 1% a 3% cuando se realiza una consulta a la pantalla de listar álbumes, y detalle de un álbum.
* El consumo de MEMORIA No sobrepasa los 110M, aún cuando se realiza consultas de detalles o lista de artistas. 
* El consumo de la Energía es ligero, aún cuando se inicia la App, o se realizan consultas por las diferentes pantallas de la App.

![image](https://user-images.githubusercontent.com/98791998/202833509-3e6192ef-eedf-488c-8359-cac65a1705f3.png)

![image](https://user-images.githubusercontent.com/98791998/202832786-04023018-8413-4550-b516-934550b77cae.png)




