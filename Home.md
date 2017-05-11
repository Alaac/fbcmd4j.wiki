IMPORTANTE: LA APLICACION NECESITA UN ACCESS TOKEN **VIGENTE** PARA FUNCIONAR.
**Los access tokens pierden su vigencia con el tiempo así que asegurese de introducir uno nuevo.**
![Diagrama de flujo]([Link a Diagrama de Flujo](https://ibb.co/iqyV35))

Acerca de: brevemente se explica la aplicación.
La aplicación es un cliente de facebook que permite al usuario realizar acciones como mostrar el newsfeed del usuario,
el muro del usuario, hacer publicaciones, guardar información en archivos de texto, modificar permisos, ver logs,
entre otras cosas.

Primeramente para que la aplicación funcione correctamente se debe de proporcionar una clave de usuario valida (AccessToken), ya que estas se desactivan después de un rato.

Proyecto: Incluir el diagrama de flujo en la entrega uno, además de describir cada una de
las clases incluidas, su propósito y descripción de sus métodos y variables.

Main
La clase main contiene todo lo que hará el programa, todas las funciones y los métodos que hacen posible la funcionalidad
de la aplicación

logger
Objeto con el que manejaremos todos los archivos de logs y los mensajes al usuario.

CONFIG_DIR
Directorio donde se encuentra la configuración de la aplicación.

CONFIG_FILE
Nombre del archivo de configuración

APP_VERSION
Versión de la aplicación

LOG_FILE
Nombre del archivo donde se guardaran los logs

accessToken
String que representa el accesstoken que se utilizará en la aplicación.

appID
String que representa el identificador de la aplicación

appSecret
Un string que representa una clave secreta de la aplicación. No distribuir.

scanner
Objeto que nos ayuda a leer entradas del usuario.

facebook
Objeto con el que manipularemos el manejo de datos de facebook. Leer, escribir, etc.

.setOAuthAppId
Método con el que establecemos la identificación de la aplicación.

.setOAuthAccessToken
Método en el que introducimos el access token "vigente".

Mostrar Newsfeed
No es un método sino mas bien una sección en la que se muestra una lista del newsfeed del usuario.
Cuenta con la posibilidad de guardar la lista en un archivo de texto

Mostrar Muro
Se muestra una lista de los últimos posts en el muro del usuario.
Cuenta con la posibilidad de guardar la lista en un archivo de texto

Publicar Estado
Permite al usuario elegir entre si desea publicar un link o un estado. Al introducirlo se sube.

Modificar Parámetros
Permite modificar los parámetros con los que la aplicación hace su conexión. AccessToken, AppId, AppSecret

Mostrar Log
Muestra el Log Actual

Mostrar Parámetros Actuales
Muestra los valores de los parámetros actuales.

Salir
Sale de la aplicación.


Guías: pasos para configurar, ejecutar el programa, y crear un JAR ejecutable desde el
código almacenado en el repositorio.

En IDE
Bajar el repositorio o bajar el zip del ultimo tag del repositorio. Importar el proyecto a eclipse como un zip o
como un sistema de archivos. Una vez importado correr el programa. NO OLVIDAR PONER UN ACCESSTOKEN VIGENTE dentro 
del programa (darle a la opcion modificar parametros).
Para crear un jar solo dar clic derecho en la carpeta del proyecto - exportar - runnable jar.

EN JAR
Bajar el repositorio. Abrir el proyecto en el ultimo tag. Abrir la cadena de comandos en el directorio en donde
se encuentra el jar. Ejecutarlo con java -jar FinalEvidence.jar. Introducir parámetro para accesstoken valido.
Correr programa.


