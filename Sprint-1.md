# Entrega Sprint 1

## Backlog Sprint 1
Id | Nombre | Resumen | PHU | Responsable
-- | -- | -- | -- | --
[HU01](https://github.com/vinilos-miso/mobile/wiki/HU01) | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan |3| [Franz Rogelez](mailto:f.rogelez@uniandes.edu.co)
[HU02](HU02) | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él |5| [Franz Rogelez](mailto:f.rogelez@uniandes.edu.co)
[HU03](HU03) | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan |3|[Wilber Palomino](mailto:w.palomino@uniandes.edu.co)

## APK de la aplicación
[Descargar Apk](https://drive.google.com/file/d/1n9AIXEpRaNjl93SY3e49ySngVNgG3YgE/view?usp=share_link )

## Arquitectura del sistema
[Visión de arquitectura Vinilos.pdf](https://github.com/org-miso/mobile/files/9948141/Vision.de.arquitectura._Vinilos.pdf)

## Estrategia de Pruebas

https://github.com/org-miso/mobile/wiki/Estrategia-de-Pruebas

## Escenarios de Pruebas

## Pruebas Exploratorias
[Escenarios de Pruebas.xlsx](https://github.com/org-miso/mobile/files/9948138/Escenarios.de.Pruebas.xlsx)

## Instrucciones Ejecución de Pruebas

* De acuerdo a la documentación de Google, se debe de seguir las siguientes recomendaciones:

Cómo configurar el entorno de prueba
Para evitar la fragilidad, recomendamos desactivar las animaciones del sistema en los dispositivos virtuales o físicos utilizados para las pruebas. En el dispositivo, en Configuración > Opciones para desarrolladores, desactiva las siguientes 3 configuraciones:

* Escala de animación de ventana
* Escala de animación de transición
* Escala de duración de animador

Referencia: https://developer.android.com/training/testing/espresso/setup?hl=es-419

Las pruebas se encuentran en la carpeta de tests del proyecto como se muestra en la siguiente imagen:

![image](https://user-images.githubusercontent.com/98791998/200214443-a1d9ebf8-76ff-45f1-8006-883b56979d2d.png)


Para ejecutar las pruebas debe dar click derecho en el archivo AlbumActivityTests y luego click en la opción "Run 'AlbumActivityTest'"

![image](https://user-images.githubusercontent.com/98791998/200214568-f4444078-d6e0-43a9-8415-efb4c4fe5fe7.png)

El LOG de la ejecución de las  pruebas se muestran como la siguiente imagen:

![image](https://user-images.githubusercontent.com/98791998/200214719-db5a9d54-732f-4244-a4b7-c5819911d261.png)

# Reportes Ejecución de Pruebas

## Reporte de ejecución de pruebas HU01: Consultar catálogo de álbumes

* TEST001: Validar que la App ingrese al Activity de Consultar Álbumes
* TEST002: Validar que la App muestra una lista con los Álbumes

![image](https://user-images.githubusercontent.com/98791998/200215656-21d8594f-9271-4391-ae12-3955a0c38f53.png)

## Reporte de ejecución de pruebas HU02: Consultar la información detallada de un álbum

* TEST003: Validar que al App ingresa al Activity de la información detallada del primer álbum de la lista de Álbumes
* TEST004: Validar que el App muestra el detalle de un álbum con todos sus campos

![image](https://user-images.githubusercontent.com/98791998/200226806-2d5f2454-29f7-4995-877a-e2b316ee8e23.png)

![image](https://user-images.githubusercontent.com/98791998/200226955-9cfca1ae-8e41-4172-b28f-d4a496906633.png)

## Reporte de ejecución de pruebas HU03: Consultar el listado de artistas

* TEST005: Validar que el álbum ingresa al Activity de Consultar artistas
* TEST006: Validar que la App muestra una lista con los Álbumes

![image](https://user-images.githubusercontent.com/98791998/200227308-8d1d9675-8069-4b1b-b39f-024cf5f09820.png)

![image](https://user-images.githubusercontent.com/98791998/200227385-3a72cd27-5796-4fd8-b621-6650ae2fe0af.png)



