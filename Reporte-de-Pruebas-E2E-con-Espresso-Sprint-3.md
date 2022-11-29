## Reporte de Pruebas E2E con Espresso

De acuerdo a la estrategia de pruebas, y los escenarios planteados para las pruebas automatizadas E2E con Espresso , se obtuvieron el siguiente análisis:

* Dispositivos Utilizados

Equipo de computo:

* Intel® Core™ i9-12900 Processor 30M Cache, up to 5.10 GHz
* RAM 32 GB ADATA 6400MHz
* SSD M.2 1Tb
* Windows 10 Profesional

Dispositivos Móvil físico 
* Huawei Mate 20 Lite - Android 10,0 ( Q),
* Samsung Galaxy J5 Prime - Android 8,0 (Oreo)
* Nokia 1.3 - Android 10(Q)

Emulador
* Pixel XL API 33 - Android 13 (Tiramisu)
* Pixel XL API 28 - Android 9.0(PIE)
* Pixel XL API 22 - Android 5.1(Lollipop)

## Pruebas Realizadas:

Las pruebas E2E automatizadas con Espresso fueron las siguientes:

* Ingresar a la pantalla de Consultar Álbumes
* Mostrara una lista con los Álbumes
* Hacer Scroll a la lista de los Álbumes
* Mostrar la información detallada del primer álbum, y revisar un nombre que no es correcto
* Mostrar el detalle de un álbum con todos sus campos
* Ver listado de canciones de un Álbum
* Ingresar a la pantalla de listar Artistas
* Ver un listado de Artistas correctamente
* Hacer Scroll a la lista de Artistas
* Mostrar Botón de crear álbum correctamente
* Diligenciar información en el formulario de crear un Álbum
* Seleccionar un genero de Álbum en el DropDown
* Mostrar correctamente el botón de asociar track en el detalle de un álbum
* Asociar un nuevo track a un álbum, diligenciando cada uno de los campos del formulario.
* Validar que se creó el track correctamente y se asoció al álbum
* Mostrar la información detallada del primer artista de la lista
* Validar que la información detallada de un artista se muestra correctamente
* Validar que la imagen de un artista se muestra correctamente
* Validar que se muestra correctamente la pantalla con la lista de coleccionistas
* Validar que se muestra correctamente la lista de coleccionistas
* Validar que se puede hacer Scroll a la lista de coleccionistas
* Mostrar la información detallada del primer artista de un coleccionista
* Validar que la información detallada de un coleccionista se muestra correctamente
* Validar que se muestran la lista de gustos musicales de un coleccionista

## Análisis y Resultados de las Pruebas:

* En la wiki en el enlace [Escenarios de Pruebas](https://github.com/org-miso/mobile/wiki/Escenarios-de-Pruebas-3), se encuentra un Excel detallado con las historias de usuario probadas, los escenarios planteados y los resultados obtenidos. Adicionalmente se encuentra un video por cada Escenario ejecutado en los diferentes dispositivos físicos y Emuladores planteados en la estrategia.


