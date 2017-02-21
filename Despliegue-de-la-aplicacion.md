
# Requisitos 

* PHP (Minimo 5)
* Servidor Web
* MySQL o MariaDB

# Instalación

* Hay dos maneras de instalar la aplicación: manualmente o mediante el instalador(3er punto de la Wiki) .
* Extraer el zip descargado del github o clonar el repositorio en la raiz del servidor.
* Editar /application/config/database.php y sustituir su contenido por el siguiente con la configuracion de la base de datos:

    $active_group = 'default';

    $query_builder = TRUE;

    $db['default'] = array(

	&emsp;'dsn'	=> '',

	&emsp;'hostname' => '&lt;host&gt;',

	&emsp;'username' => '&lt;nombre usuario&gt;',

	&emsp;'password' => '&lt;contraseña de la bd&gt;',

	&emsp;'database' => '&lt;nombre de la bd&gt;',

	&emsp;'dbdriver' => 'mysqli',

	&emsp;'dbprefix' => '',

	&emsp;'pconnect' => FALSE,

	&emsp;'db_debug' => (ENVIRONMENT !== 'production'),

	&emsp;'cache_on' => FALSE,

	&emsp;'cachedir' => '',

	&emsp;'char_set' => 'utf8',

	&emsp;'dbcollat' => 'utf8_general_ci',

	&emsp;'swap_pre' => '',

	&emsp;'encrypt' => FALSE,

	&emsp;'compress' => FALSE,

	&emsp;'stricton' => FALSE,

	&emsp;'failover' => array(),

	&emsp;'save_queries' => TRUE
    );



* Ejecutar la url **<direccion>/Migraciones** 
* Para empezar a utilizar la aplicacion loguearse como admin@bolsatrabajo.es con contraseña admin.
