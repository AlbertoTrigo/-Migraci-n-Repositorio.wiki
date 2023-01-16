El objetivo de la Integración Continua es de automatizar todas las tareas que son repetitivas (compilar, ejecución de pruebas, construcción, desplegar proyectos, documentación... etc). Estas tareas deben ser ejecutadas lo más a menudo posible y de manera automática para así poder detectar fallos cuanto antes.

Lo primero que tendremos que realizar será la Deploy Key que sirve para lanzar proyectos desde un repositorio en GitHub.com a su servidor usando una clave SSH que otorga acceso a un solo repositorio, en el siguiente enlace se muestra como hacerlo: 
[Deploy key ]

Para este ejemplo usaremos un proyecto que está en GitHub, se hará un análisis con Sonarqube y se subirá de nuevo a un repositorio de Nexus, todo esto orquestado por Jenkins.
También hay que crear una credencial en Jenkins, entrando en Manage Jenkins > Credentials > System > Global Credentials, haremos click en "Add Credentials".

### Apareceran varias opciones:
* Kind: seleccionaremos 'SSH Username with private key'
* ID: pondremos el nombre que queramos dar a la clave, importante marcar la casilla 'Enter direcly' donde tendremos que pegar la clave privada de nuestra deploy key creada en el apartado anterior, una vez terminado clicamos en "Create".
 
Una vez finalizado los pasos anteriores abrimos SonarQube, en el apartado Administration > Security > Users podremos crear el token o clave que necesitaremos más adelante para tener permisos de acceso.
 
Clicamos en el icono para empezar a crear nuestro token.
