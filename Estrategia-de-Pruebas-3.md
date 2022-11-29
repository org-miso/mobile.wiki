# Estrategia de Pruebas Sprint 3

## 1. Aplicación bajo Pruebas:

### 1.1  Nombre de la Aplicación: 
Vinilos
### 1.2  **Versión Móvil:**
    * Versión Front de la App: 1.1
    * Versión mínima de Android: Lollipop
### 1.3  Descripción: 

 
### 1.4 Funcionalidades Core:

* HU01 Consultar catálogo de álbumes
* HU02 Consultar la información detallada de un álbum
* HU03 Consultar listado de artistas
* HU04 Consultar la información detallada de un artista
* HU05 Consultar listado de coleccionistas
* HU06 Consultar la información detallada de coleccionista
* HU07 Crear un álbum
* HU08 Asociar tracks con un álbum


### 1.5 Diagrama de Arquitectura:

### 1.5.1 Diagrama de Paquetes:

![Diagrama de Paquetes Sprint 3](https://user-images.githubusercontent.com/98791998/204436374-ac70a328-3771-4be1-b5a8-7b4b413eb3ca.png)

### 1.5.1 Diagrama de Componentes:

![image](https://user-images.githubusercontent.com/98791998/201724742-c1f6d4f0-7046-4cf4-b2f4-5756f02a6548.png)

### 1.6 Diagrama de Contexto:

![image](https://user-images.githubusercontent.com/98791998/200143924-01ddd58d-dd0d-4f46-928c-56cb5e25559b.png)

### 1.7 Modelo de datos:

A continuación se presenta el modelo de datos pata las historias de usuario a probar.

![image](https://user-images.githubusercontent.com/98791998/204436396-c8e86cd4-352c-40ff-92c8-78f7e8fe3b82.png)

### 1.8 Modelo GUI:

El modelo GUI se encuentra  en el siguiente enlace público de Figma:

https://www.figma.com/file/giGMwqcxqxRjEgRSUCslFR/Aplicaciones-M%C3%B3viles?node-id=1%3A2

![MOCKUPS SPRINT 3](https://user-images.githubusercontent.com/98791998/203694163-535acb23-dde8-4782-9b11-04206aad283a.png)

## 2. Contexto de la estrategia de Pruebas, análisis de desempeño y análisis de accesibilidad:

### 2.1. Objetivos

* El enfoque que se dará a las pruebas está centrado en pruebas E2E.

* Se realizará un análisis de desempeño, para validar el consumo de recursos de la App desarrollada, y realizar posibles ajustes para mejorarlo

* Se realizará un análisis de accesibilidad, se implementará TalkBack para lectura de pantalla y se realizará un análisis estático de código para detectar problemas en cuanto a la accesibilidad.

## 2.2. Duración de la iteración de pruebas

Las pruebas se realizaran durante las semana 8 correspondiente al Sprint 3 de desarrollo.

Se estima un total de 37 horas/hombre para la elaboración de las pruebas E2E con Espresso, realizar el análisis de desempeño de la App, y realizar un análisis de accesibilidad

Dato | Valor
-- | --
Estrategia de pruebas| 3 horas
Escenarios de pruebas | 2 horas
Configuración ambiente para pruebas | 2 horas
Ejecución de pruebas| 15 horas
Análisis de desempeño| 5 horas
Análisis de accesibilidad| 7 horas
Documentación| 3 horas

## 2.3. Presupuesto de pruebas

## 2.3.1 Recursos Humanos

El grupo de pruebas se encuentra conformado por:

* Un ingeniero de pruebas senior, que se encargarán diseñar y ejecutar las pruebas E2E para las HU seleccionadas para el Sprint 3 (10 Horas).
* Un ingeniero de pruebas senior, que se encargarán diseñar y ejecutar las pruebas E2E para las HU seleccionadas para el Sprint 3 y realizar el análisis de desempeño de la APP (10 Horas).
* Un ingeniero de sistemas senior, que se encargara de ejecutar las pruebas en un dispositivo móvil Android físico, y realizar el análisis de accesibilidad de la App (12 Horas)
* Un ingeniero de sistemas senior, que se encargara de documentar las pruebas realizadas por los dos ingenieros de pruebas(5 Horas).

## 2.3.2 Recursos Computacionales

Cada ingeniero cuenta con un equipo dedicado para realizar sus respectivas pruebas con unas capacidades apropiadas para ejecutar Android Studio y un emulador, adicionalmente un dispositivo Android físico para realizar las pruebas en dicho dispositivo.

Dispositivo físicos para las pruebas:
 
* Huawei Mate 20 Lite - Android 10,0 (Q),
* Samsung Galaxy J5 Prime - Android 8,0 (Oreo)
* Nokia 1.3 - Android 10(Q)

## 2.3.3 Recursos Computacionales

Se cuenta con 400 USD, distribuidos de la siguiente manera:

* 300 USD para contratar las 20 Horas de los ingenieros de pruebas Senior.
* 100 USD para contratar las 17 Horas de los ingenieros de sistemas Senior.


## 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas:

* Técnicas:

   *  Las pruebas serán automatizadas usando Espresso.

* Niveles:

   *  De Sistema: para probar la GUI del sistema como un todo. Las funcionalidades a probar son las desarrolladas en el Sprint 1, Sprint 2 y Sprint 3 que se mencionan al inicio del documento como funcionalidades core.

* Niveles:

   *  prueba funcionales de GUI, UI, o interfaz de usuario para validar el comportamiento de la interfaz.
   *  Pruebas no funcionales: Se realizan pruebas de desempeño mediante el perfilamiento de la App con el fin de identificar el consumo de recursos en 
      los dispositivos mencionados en el reporte de Perfilamiento, incluyendo videos de su ejecución, adicionalmente se realizan pruebas de accesibilidad 
      después de implementar Talkback de lectura en pantalla y una análisis estático de código para identificar y corregir problemas de accesibilidad.
      

## 2.5. Distribución de Esfuerzo:

Para este Sprint 3 se hará uso de la distribución de esfuerzos tipo Pirámide de Alister Scott, sin embargo, por el tiempo necesario para poder cumplir a cabalidad con dicha distribución se acota esta, enfocándonos en las pruebas automatizadas de AP

Dado que el trabajo se asignó a nivel de componentes funcionales para cada desarrollador y considerando que los componentes a evaluar tienen una funcionalidad similar y no requieren recursos extra a la hora de ser probados se plantea dividir los recursos en 4, dado partes equitativas a que cada desarrollador realice las mismas tareas en el mismo margen de tiempo, pero con diferentes componentes.

## 2.6. Pros y contras de herramientas utilizadas

## 2.6.1 Pros y contras de Espresso

_Pros_

1. Es el framework open source oficial propuesto por Google 
2. Es fácil de aprender
3. Es soportada por el API level 8 (Froyo en adelante)

_Contras:_

No Aplica