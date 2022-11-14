# Estrategia de Pruebas Sprint 2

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
* HU07 Crear un álbum
* HU08 Asociar tracks con un álbum


### 1.5 Diagrama de Arquitectura:

### 1.5.1 Diagrama de Paquetes:

![Diagrama de Paquetes 2](https://user-images.githubusercontent.com/98791998/201724457-6d7da525-0955-42f0-9bb5-0e5d19c44566.png)

### 1.5.1 Diagrama de Componentes:

![image](https://user-images.githubusercontent.com/98791998/201724742-c1f6d4f0-7046-4cf4-b2f4-5756f02a6548.png)

### 1.6 Diagrama de Contexto:

![image](https://user-images.githubusercontent.com/98791998/200143924-01ddd58d-dd0d-4f46-928c-56cb5e25559b.png)

### 1.7 Modelo de datos:

A continuación se presenta el modelo de datos pata las historias de usuario a probar.

![image](https://user-images.githubusercontent.com/98791998/201721409-16631b24-dc91-440d-b330-5917167f86cf.png)

### 1.8 Modelo GUI:

El modelo GUI se encuentra  en el siguiente enlace público de Figma:

https://www.figma.com/file/giGMwqcxqxRjEgRSUCslFR/Aplicaciones-M%C3%B3viles?node-id=1%3A2

1.8.1 : HU01 Consultar catálogo de álbumes:

![image](https://user-images.githubusercontent.com/98791998/200142242-52513b36-b505-459e-be79-9038866a01c2.png)

1.8.2 : HU02 Consultar la información detallada de un álbum:

![image](https://user-images.githubusercontent.com/98791998/200209554-9230a5c3-25a3-4cce-aef5-82973143b257.png)

1.8.3 : HU03 Consultar listado de artistas

![image](https://user-images.githubusercontent.com/98791998/200142293-f049d846-027b-425e-ba4d-4dcd0d2d0e60.png)

1.8.4 : HU07 Crear un álbum

![image](https://user-images.githubusercontent.com/98791998/201725468-72a0ab44-c4ee-41c9-8a04-1086e3ca66fb.png)

1.8.5 : HU08 Asociar tracks con un álbum

![image](https://user-images.githubusercontent.com/98791998/201725614-5a294de2-b55a-4759-b146-de9ef86f3444.png)

## 2. Contexto de la estrategia de Pruebas:

### 2.1. Objetivos

El enfoque que se dará a las pruebas está centrado en pruebas E2E.

* Enfocarnos en pruebas E2E con la herramienta Espresso

## 2.2. Duración de la iteración de pruebas

Las pruebas se realizaran durante las semana 6 correspondiente al Sprint 2 de desarrollo.

Se estima un total de 30 horas/hombre para la elaboración de las pruebas E2E con Espresso.

Dato | Valor
-- | --
Estrategia de pruebas| 3 horas
Escenarios de pruebas | 2 horas
Configuración ambiente para pruebas | 2 horas
Ejecución de pruebas| 20 horas
Documentación| 3 horas

## 2.3. Presupuesto de pruebas

## 2.3.1 Recursos Humanos

El grupo de pruebas se encuentra conformado por:

* Un ingeniero de pruebas senior, que se encargarán diseñar y ejecutar las pruebas E2E para las HU seleccionadas para el Sprint 2 (10 Horas).
* Un ingeniero de pruebas senior, que se encargarán diseñar y ejecutar las pruebas E2E para las HU seleccionadas para el Sprint 2 (10 Horas).
* Un ingeniero de sistemas senior, que se encargara de ejecutar las pruebas en un dispositivo móvil Android físico(5 Horas).
* Un ingeniero de sistemas senior, que se encargara de documentar las pruebas realizadas por los dos ingenieros de pruebas(5 Horas).

## 2.3.2 Recursos Computacionales

Cada ingeniero cuenta con un equipo dedicado para realizar sus respectivas pruebas con unas capacidades apropiadas para ejecutar Android Studio y un emulador, adicionalmente un dispositivo Android físico para realizar las pruebas en dicho dispositivo.

## 2.3.3 Recursos Computacionales

Se cuenta con 400 USD, distribuidos de la siguiente manera:

* 300 USD para contratar las 30 Horas de los ingenieros de pruebas Senior.
* 100 USD para contratar las 30 Horas de los ingenieros de pruebas Senior.


## 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas:

* Técnicas:

   *  Las pruebas serán automatizadas usando Espresso.

* Niveles:

   *  Pruebas de GUI.

* Niveles:

   *  prueba de GUI, UI, o interfaz de usuario para validar el comportamiento de la interfaz.


## 2.5. Distribución de Esfuerzo:

Para este Sprint 2 se hará uso de la distribución de esfuerzos tipo Pirámide de Alister Scott, sin embargo, por el tiempo necesario para poder cumplir a cabalidad con dicha distribución se acota esta, enfocándonos en las pruebas automatizadas de AP

Dado que el trabajo se asignó a nivel de componentes funcionales para cada desarrollador y considerando que los componentes a evaluar tienen una funcionalidad similar y no requieren recursos extra a la hora de ser probados se plantea dividir los recursos en 4, dado partes equitativas a que cada desarrollador realice las mismas tareas en el mismo margen de tiempo, pero con diferentes componentes.

## 2.6. Pros y contras de herramientas utilizadas

## 2.6.1 Pros y contras de Espresso

_Pros_

1. Es el framework open source oficial propuesto por Google 
2. Es fácil de aprender
3. Es soportada por el API level 8 (Froyo en adelante)

_Contras:_

No Aplica
