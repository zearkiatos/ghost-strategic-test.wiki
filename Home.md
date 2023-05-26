# Estrategia de pruebas Ghost CMS v3.41.1


***

## Video de presentación de estrategia

En el siguiente enlace podrá encontrar video de presentación de la estrategia de pruebas, **ver aquí**

![image](https://github.com/zearkiatos/ghost-strategic-test/assets/48004607/a443e2ee-a160-487a-9961-e3391f8edee1)


## Documento estrategia.

En el siguiente enlace podrá encontrar el documento en el que se explica la estrategia de pruebas, [ver aquí](https://uniandes-my.sharepoint.com/:w:/r/personal/ma_tovarb12_uniandes_edu_co/Documents/Pruebas%20automatizadas/Semana%208/Estrategia-pruebas-semana-8.docx?d=w6c7583bf7e864e2680ec840a8459e85f&csf=1&web=1&e=owkqKL)

## Funcionalidades que se probarán en la estrategia



Id | Funcionalidad | Descripción
-- | -- | --
FN001 | Inicio de sesión | Permite el acceso a ghost
FN002 | Páginas | Permite ver las páginas creadas agregar o editarlas
FN003 | Posts | Muestra los posts creados en el cms y permite crear nuevos post o editarlos.
FN004 | Tags | Permite ver los tags previamente creados y adicionalmente es posible crearlos o editarlos.
FN005 | Staff | Permite visualizar usuarios creados en el entorno con diferentes roles.
FN006 | Labs | Permite habilitar la opción de Miembros, entre otras funcionalidades.
FN007 | Posts agendados | Permite crear post y agregarle y programar su publicación.
FN008 | Posts publicados | Es el listado de post que se han publicado.
FN009 | Configuración general - navegación | Permite agregar opciones en el menú principal
FN010 | Configuración general - nombre del sitio | Permite modificar el nombre del sitio
FN011 | Diseño navegación - menú principal | Permite agregar o eliminar opciones al menú principal del sitio
FN012 | Inyección de código | Permite inyectar código HTML o scripts dentro del encabezado de la página y/o en el pie de la página
FN013 | Integraciones | Permite visualizar las integraciones de la aplicación
FN014 | Labs | Permite ver nuevas funcionalidades de la aplicación​ que están en evaluación.



## Inventario de pruebas manuales

En el siguiente enlace podrá encontrar el inventario de pruebas manuales, [ver aquí](https://uniandes-my.sharepoint.com/:x:/r/personal/ma_tovarb12_uniandes_edu_co/Documents/Pruebas%20automatizadas/Semana%208/inventario-pruebas-exploratorias.xlsx?d=w170476723ae7439490b4037328351773&csf=1&web=1&e=CLwRgM)

## Resultados de la estrategia de la primera semana.
A continuación se relaciona el avance de la estrategia de la primera semana:

En la semana 1 se ejecutan pruebas sobre las siguientes funcionalidades:
Id | Funcionalidad | Descripción
-- | -- | --
FN001 | Inicio de sesión | Permite el acceso a ghost
FN002 | Páginas | Permite ver las páginas creadas agregar o editarlas
FN003 | Posts | Muestra los posts creados en el cms y permite crear nuevos post o editarlos.
FN004 | Tags | Permite ver los tags previamente creados y adicionalmente es posible crearlos o editarlos.

* Pruebas Manuales. [ver aquí](https://uniandes-my.sharepoint.com/:x:/r/personal/ma_tovarb12_uniandes_edu_co/Documents/Pruebas%20automatizadas/Semana%208/inventario-pruebas-exploratorias.xlsx?d=w170476723ae7439490b4037328351773&csf=1&web=1&e=CLwRgM)


* Pruebas de reconocimiento

A continuación la relación de monkeys creados para la semana 1

Id | Funcionalidad | Descripción
-- | -- | --
1|Páginas|Monkey para pruebas de reconocimiento en la funcionalidad de páginas [ver monkey](https://github.com/zearkiatos/ghost-strategic-test/blob/864224410214c506bd160acd9d54fad799cf17bc/cypress/e2e/monkey/smart-monkey.cy.js#L659)


Resultado de ejecución de monkeys [ver aquí](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/results/monkey-execution.html)

* Pruebas e2e

A continuación la relación de escenarios de prueba e2e con generación de datos creados para la semana 1

Escenario | Descripción de escenario | Herramienta | Estrategía | Generación de datos
-- | -- | -- | -- | --
4 | [Crear una nueva página](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-create-page-random.cy.js) | cypress | Escenario aleatorio | Faker
5 | [Crear una nueva página con campos opcionales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-page-optional-fields-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo
6 | [Crear una página con título con caracteres especiales](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/pseudo-random-tests/test-create-page-title-with-special-characters-pseudorandom.cy.js) | cypress | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
7 | [Crear una página con una división o divider en el body](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/random-tests/test-create-page-with-divider-random.cy.js) | cypress | Escenario aleatorio | Faker
8 | [Crear una página con título con longitud superior al limite (255)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-post-longer-title-apriori.cy.js) | cypress | Pool de datos a priori | admin
9 | [Crear una página con título con longitud inferior al limite (255)](https://github.com/zearkiatos/tests-e2e-poc/blob/develop/cypress/cypress/e2e/apriori-tests/test-create-page-maximum-length-minus-one-title-apriori.cy.js) | cypress | Pool de datos a priori | Mockaroo



### Instrucciones para ejecutar los resultados de la estrategia primera semana
aquí van las instrucciones


## Incidencias encontradas

A continuación encontrará el listado de incidencias encontradas en Ghost tras la ejecución de la primera semana de pruebas:

#|Id | Defecto | 
--|-- | -- | 
1|[97](https://github.com/zearkiatos/tests-e2e-poc/issues/97)|Ghost revela información que vulnera las cuentas de usuario al iniciar sesión|
2|[98](https://github.com/zearkiatos/tests-e2e-poc/issues/98)|Ghost revela información que vulnera las contraseñas de los usuarios al iniciar sesión|
3|[99](https://github.com/zearkiatos/tests-e2e-poc/issues/99)|Ghost permite crear una página sin título|
4|[100](https://github.com/zearkiatos/tests-e2e-poc/issues/100)|Ghost permite crear páginas con títulos que tienen caracteres especiales|
5|[101](https://github.com/zearkiatos/tests-e2e-poc/issues/101)|Ghost no debería permitir crear un post con un titulo con caracteres especiales un post debería tener un título legible|
6|[102](https://github.com/zearkiatos/tests-e2e-poc/issues/102)|Mensaje incorrecto al invitar un miembro con una dirección de correo extensa|
7|[104](https://github.com/zearkiatos/tests-e2e-poc/issues/104)|Ghost permite crear un post sin título|
8|[105](https://github.com/zearkiatos/tests-e2e-poc/issues/105)|Ghost permite agregar cualquier texto al modificar idioma de publicación|
9|[108](https://github.com/zearkiatos/tests-e2e-poc/issues/108)|Ghost - Error en la creación de Tags sin nombre|
10|[109](https://github.com/zearkiatos/tests-e2e-poc/issues/109)|Ghost - Error en la actualización de una página existente|


[Ver carpeta de la estrategia](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_tovarb12_uniandes_edu_co/EvhDZJAmVyxEmxa9coKhLqUBWdvXwRmcXQXhREdvG49Sow?e=dNairW)