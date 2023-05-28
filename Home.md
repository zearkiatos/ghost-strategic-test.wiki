# Estrategia de pruebas Ghost CMS v3.41.1


***

## Video de presentación de estrategia

En el siguiente enlace podrá encontrar video de presentación de la estrategia de pruebas, [**ver aquí**](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_tovarb12_uniandes_edu_co/ElKg_weQhmNHryr1XZZYAwIBY8V5IDFXf7Wa0klOfJctVw?e=YdxwFf)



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

* Pruebas Manuales. 
En el siguiente enlace podrá encontrar la relación de pruebas manuales ejecutadas para la semana 1. [ver aquí](https://uniandes-my.sharepoint.com/:x:/r/personal/ma_tovarb12_uniandes_edu_co/Documents/Pruebas%20automatizadas/Semana%208/inventario-pruebas-exploratorias.xlsx?d=w170476723ae7439490b4037328351773&csf=1&web=1&e=CLwRgM)


* Pruebas de reconocimiento

A continuación la relación de monkeys creados para la semana 1

|Id  | Funcionalidad | Descripción|
-----|-------------- |------------|
|1|Páginas|Monkey para pruebas de reconocimiento en la funcionalidad de páginas [ver monkey](https://github.com/zearkiatos/ghost-strategic-test/blob/864224410214c506bd160acd9d54fad799cf17bc/cypress/e2e/monkey/smart-monkey.cy.js#L659)|
|2|Post | Monkeys para creación de post [Ver monkey](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/monkey/monkey-test-for-post.cy.js)|
|3|Tags| Monkeys para creación de Tags [Ver monkey](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/monkey/monkey-test-for-post.cy.js)|
|4|SignIn| Monkeys para inicio de sesión [Ver monkey](https://github.com/zearkiatos/ghost-strategic-test/blob/75aa69b4aa457cd6439b63519669f1cb059bfd81/cypress/e2e/monkey/smart-monkey.cy.js#L740)|


Resultado de ejecución de monkeys [ver aquí](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/results/monkey-execution.html)

* Pruebas e2e

A continuación la relación de escenarios de prueba e2e con generación de datos creados para la semana 1

Escenario | Descripción de escenario  | Estrategia | Generación de datos
-- | -- | -- | --
1 | [Crear una nueva página](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-page-random.cy.js) | Escenario aleatorio | Faker
2 | [Crear una nueva página con campos opcionales](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-page-optional-fields-apriori.cy.js)  | Pool de datos a priori | Mockaroo
3 | [Crear una página con título con caracteres especiales](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-page-title-with-special-characters-pseudorandom.cy.js)  | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
4 | [Crear una página con una división o divider en el body](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-page-with-divider-random.cy.js)  | Escenario aleatorio | Faker
5 | [Crear una página con título con longitud superior al limite (255)](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-page-longer-title-apriori.cy.js)  | Pool de datos a priori | admin
6 | [Crear una página con título con longitud inferior al limite (255)](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-page-maximum-length-minus-one-title-apriori.cy.js)  | Pool de datos a priori | Mockaroo
7 | [Crear un nuevo post con datos aleatorios](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-post.cy.js#L18)  | Escenario aleatorio | Faker
8 | [Obtener un error cuando se trata de crear un post programado con tiempo de publicación menor a 2 minutos con datos apriori](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-post.cy.js#L49)  | Pool de datos a priori | Mockaroo
9 | [Crear un nuevo post programado con datos pseudo aleatorio](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-post.cy.js#L79)  | pool de datos (pseudo) aleatorio dinámico | Mockaroo Api
10 | [Crear un nuevo post con markdown con data aleatoria](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-post.cy.js#L112)  | Escenario aleatorio | Faker
11 | [Crear un nuevo Tag](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-create-tag-random.cy.js)  | Escenario aleatorio | Faker
12 | [Actualizar un Tag con todos los campos opcionales](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-update-tag-optional-fields-apriori.cy.js)  | Escenario aleatorio | Mockaroo
13 | [Actualizar un tag habilitar opción Facebook Titulo - Unicamente caracteres especiales](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-update-tag-facebook-title-apriori.cy.js)  | Escenario aleatorio | Mockaroo
14 | [Actualizar un Tag existente con todos los campos opcionales y obligatorios](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-update-tag-all-fields-random.cy.js)  | Escenario aleatorio | Faker
15 | [Ingreso fallido debido al password incorrecto](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-sigIn-site-apriori-incorrect-password.cy.js)  | Escenario aleatorio | Faker
16 | [Ingreso fallido debido al correo incorrecto](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-sigIn-site-apriori-incorrect-username.cy.js)  | Escenario aleatorio | Faker
17 | [iniciar session al sistema correctamente](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/e2e/e2e-test/test-signIn-site-apriori.cy.js)  | Escenario aleatorio | Faker

## Precondiciones
1. Ghost previamente instalado
2. La configuración inicial (Creación del sitio) en ghost ha sido completada
3. Para la configuración inicial se sugiere que el usuario administrador tenga las siguientes credenciales de acceso: 
Usuario: teste2e@test.com 
Contraseña: Teste2e12345*
Sin embargo, es posible cambiar los datos de acceso de los test tanto para los casos en cypress en el siguiente archivo:
[cypress archivo login-data.json](https://github.com/zearkiatos/ghost-strategic-test/blob/develop/cypress/fixtures/login-data.json)

### Instrucciones para ejecutar los resultados de la estrategia primera semana

A continuación se puede encontrar las instrucciones para la ejecución de los escenarios de prueba con generación de datos.

1. Clonar el repositorio con el comando: `git clone https://github.com/zearkiatos/ghost-strategic-test.git` y ubicarse en la rama develop
2. Abrir el proyecto de pruebas clonado en su editor de preferencia, sugerimos Visual Studio Code
3. Ejecución del proyecto de pruebas de cypress 
3.1. Ingresar a la carpeta ghost-strategic-test/cypress con el comando cd 
3.2. Ejecutar el comando `npm install` para que las dependencias del proyecto se instalen
3.3. Ejecutar las pruebas con el comando `cypress open` o si se desea en modo headless con el comando `cypress aun headless`. 
4. Los monkeys creados en el proyecto están ubicados en la carpeta:
![image](https://github.com/zearkiatos/ghost-strategic-test/assets/48004607/319414cf-2968-4d5c-9c02-e6c712cb1877)
5. Los escenarios de pruebas e2e con generación de datos están ubicados en la carpeta:
![image](https://github.com/zearkiatos/ghost-strategic-test/assets/48004607/d21556f1-5dd4-45c0-b1e5-e6018cb82ec8)


Nota: Si se desea ejecutar en un sistema Mac o Linux utilizar el comando sudo.

### Instrucciones extra (opcional)

* Si desea puede usar docker 🐳 y script de javascript para ejecutar las pruebas
1. Debe tener instalado docker y docker compose en su equipo
2. Una vez tenga ambos recursos.
3. Podrá ejecutar con el siguiente comando

`npm run cypress:open`

Nota: Este comando ejecutara docker compose con una instancia de ghost y la UI de cypress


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
11|[4](https://github.com/zearkiatos/ghost-strategic-test/issues/4)|En la opción editar o crear post en post settings metadata permite ingresar más caracteres de los recomendados en cada campo y los valores se almacenan|
12|[5](https://github.com/zearkiatos/ghost-strategic-test/issues/5)|En editar post en la opción Post Settings meta data no tiene un botón para guardar cambios|
13|[6](https://github.com/zearkiatos/ghost-strategic-test/issues/6)|Crear post no permite definir la forma o distribución en que se mostrará el post publicado|
14|[8](https://github.com/zearkiatos/ghost-strategic-test/issues/8)|Ghost - Error en actualización de un Tag Existente|
15|[9](https://github.com/zearkiatos/ghost-strategic-test/issues/9)|Ghost - Error en creación de un Tag - Límite máximo de caracteres en descripción|
16|[10](https://github.com/zearkiatos/ghost-strategic-test/issues/10)|Ghost - Alerta de error obstructiva en actualización de Tag|
17|[11](https://github.com/zearkiatos/ghost-strategic-test/issues/11)|Ghost - En el formulario de creación de post el botón de agregar imagenes, html o markdown desaparece al ubicar foco en el titulo|
18|[12](https://github.com/zearkiatos/ghost-strategic-test/issues/12)|Ghost - Error creación de Tag en Descripción de la sección Meta|
19|[13](https://github.com/zearkiatos/ghost-strategic-test/issues/13)|Ghost - Error actualización de Tag en Descripción de la sección Meta|
20|[14](https://github.com/zearkiatos/ghost-strategic-test/issues/14)|Ghost - Error actualización de Tag en Descripción de la sección Facebook|

[Ver carpeta de la estrategia](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_tovarb12_uniandes_edu_co/EvhDZJAmVyxEmxa9coKhLqUBWdvXwRmcXQXhREdvG49Sow?e=dNairW)