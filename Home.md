Acerca de: brevemente se explica la aplicación.
La aplicación es un cliente de facebook que permite al usuario realizar acciones como mostrar el newsfeed del usuario,
el muro del usuario, hacer publicaciones, guardar información en archivos de texto, modificar permisos, ver logs,
entre otras cosas.

Primeramente para que la aplicación funcione correctamente se debe de proporcionar una clave de usuario valida (AccessToken), ya que estas se desactivan después de un rato.

Proyecto: Incluir el diagrama de flujo en la entrega uno, además de describir cada una de
las clases incluidas, su propósito y descripción de sus métodos y variables.

Main
logger
CONFIG_DIR
CONFIG_FILE
APP_VERSION
LOG_FILE
accessToken
appID
appSecret
scanner
facebook
.setOAuthAppId
.setOAuthAccessToken
Mostrar Newsfeed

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


