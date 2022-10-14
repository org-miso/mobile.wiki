### Integrantes

| Nombre                   | Correo                                                          |
| ------------------------ | --------------------------------------------------------------- |
| Jhonnathan Alabarracin Peralta | [j.albarracinp@uniandes.edu.co](mailto:j.albarracinp@uniandes.edu.co)|
| Wilber Palomino Acosta   | [w.palomino@uniandes.edu.co](mailto:w.palomino@uniandes.edu.co) |
| Carlos Javier Pita Amaya | [c.pita@uniandes.edu.co](mailto:c.pita@uniandes.edu.co)|
| Franz Rogelez Carvajal | [f.rogelez@uniandes.edu.co](mailto:f.rogelez@uniandes.edu.co)|


Acción | Quién | Cuándo | Dónde
-- | -- | -- | --
Reuniones de trabajo | Todo el equipo | Lunes 7:00 pmJueves 7:00 pmViernes 7:00 pm [Opcional]Sábado 7:00 am | Zoom
Generar un Pull Request | Equipo de desarrollo | Solicitar la integración de los cambios en de una rama específica de una funcionalidad, enunciar los cambios solicitados | Repositorio Remoto
Aprobar el Pull request | Equipo de pruebas y revisión | Se realiza la actualización de la rama de manera local para luego realizar el code-review y las pruebas funcionales si supera ambas validaciones se realiza la aprobación del pull request. | Repositorio Local - Repositorio Remoto
Crear rama por historia de usuario | Equipo de Desarrollo | Crear una rama con la siguiente notación para ajustes feature/HU-<<Número de historia>>. Ejemplo: feature/HU-M01 | Repositorio Local
Crear rama por bug | Equipo de Desarrollo | Crear una rama con la siguiente notación para ajustes hotfix/BUG-<<Número de bug>>. Ejemplo: hotfix/BUG-001 | Repositorio Local
Pull | Equipo de desarrollo | Siempre al trabajar sobre alguna rama hacer PULL antes de PUSH | Repositorio Local
Commit | Equipo de desarrollo | Siempre al trabajar sobre alguna rama hacer COMMITS con el comentario y agrupar los archivos por funcionalidadEjemplos y formato de los commitsPara una nueva funcionalidad FUNCIONALIDAD :: [Modulo] - [Comentario]Para una un caso de prueba CASO DE PRUEBA ## :: [Modulo] - [Comentario]Para corregir un incidente INCIDENTE ## :: [Modulo] - [Comentario] | Repositorio Local
Push | Equipo de desarrollo | Siempre al trabajar sobre alguna rama hacer PUSH con los COMMITS siempre realizando buenas pruebas antes de subir cambios a la rama | Repositorio Local
Push Diario | Equipo de desarrollo | Siempre al trabajar sobre alguna rama feature hacer PUSH con los COMMITS del día sin importar si funciona el código para mantener siempre al día los cambios y así no tener perdidas o reprocesos, esto solo en las ramas feature que solo trabaja un desarrollador | Repositorio Local
Push en ramas feature | Equipo de desarrollo | Cuando se termine de desarrollar una feature/HU, se debe hacer un commit con la palabra VERDE para que ejecuten los scripts de integración continua (front,back), los cuales validan que las pruebas unitarias se ejecuten bien y se hace merge a la rama develop. | Repositorio local y remoto

</div></b>Acción
Quién
Cuándo
Dónde
Reuniones de trabajo
Todo el equipo
Lunes 7:00 pm
Jueves 7:00 pm
Viernes 7:00 pm [Opcional]
Sábado 7:00 am
Zoom
Generar un Pull Request
Equipo de desarrollo
Solicitar la integración de los cambios en de una rama específica de una funcionalidad, enunciar los cambios solicitados
Repositorio Remoto
Aprobar el Pull request
Equipo de pruebas y revisión
Se realiza la actualización de la rama de manera local para luego realizar el code-review y las pruebas funcionales si supera ambas validaciones se realiza la aprobación del pull request.
Repositorio Local - Repositorio Remoto
Crear rama por historia de usuario
Equipo de Desarrollo
Crear una rama con la siguiente notación para ajustes feature/HU-<<Número de historia>>. Ejemplo: feature/HU-M01
Repositorio Local
Crear rama por bug
Equipo de Desarrollo
Crear una rama con la siguiente notación para ajustes hotfix/BUG-<<Número de bug>>. Ejemplo: hotfix/BUG-001
Repositorio Local
Pull
Equipo de desarrollo
Siempre al trabajar sobre alguna rama hacer PULL antes de PUSH
Repositorio Local
Commit
Equipo de desarrollo
Siempre al trabajar sobre alguna rama hacer COMMITS con el comentario y agrupar los archivos por funcionalidad
Ejemplos y formato de los commits
Para una nueva funcionalidad FUNCIONALIDAD :: [Modulo] - [Comentario]
Para una un caso de prueba CASO DE PRUEBA ## :: [Modulo] - [Comentario]
Para corregir un incidente INCIDENTE ## :: [Modulo] - [Comentario]
Repositorio Local
Push
Equipo de desarrollo
Siempre al trabajar sobre alguna rama hacer PUSH con los COMMITS siempre realizando buenas pruebas antes de subir cambios a la rama
Repositorio Local
Push Diario
Equipo de desarrollo
Siempre al trabajar sobre alguna rama feature hacer PUSH con los COMMITS del día sin importar si funciona el código para mantener siempre al día los cambios y así no tener perdidas o reprocesos, esto solo en las ramas feature que solo trabaja un desarrollador
Repositorio Local
Push en ramas feature
Equipo de desarrollo
Cuando se termine de desarrollar una feature/HU, se debe hacer un commit con la palabra VERDE para que ejecuten los scripts de integración continua ([front](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Frontend-Grupo02/blob/master/.github/workflows/main.yml),[back](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Backend-Grupo02/blob/master/.github/workflows/main.yml)), los cuales validan que las pruebas unitarias se ejecuten bien y se hace merge a la rama develop.
Repositorio local y remoto