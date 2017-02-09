# Requisitos 

* PHP (Minimo 5)
* Servidor Web
* MySQL o MariaDB

# Instalación

* Extraer el zip descargado del github o clonar el repositorio en la raiz del servidor.
* Editar /application/config/database.php y sustituir su contenido por el siguiente con la configuracion de la base de datos:

    $active_group = 'default';

    $query_builder = TRUE;

    $db['default'] = array(

	&emsp;'dsn'	=> '',

	'hostname' => '&lt;host&gt;',

	'username' => '&lt;nombre usuario&gt;',

	'password' => '&lt;contraseña de la bd&gt;',

	'database' => '&lt;nombre de la bd&gt;',

	'dbdriver' => 'mysqli',

	'dbprefix' => '',

	'pconnect' => FALSE,

	'db_debug' => (ENVIRONMENT !== 'production'),

	'cache_on' => FALSE,

	'cachedir' => '',

	'char_set' => 'utf8',

	'dbcollat' => 'utf8_general_ci',

	'swap_pre' => '',

	'encrypt' => FALSE,

	'compress' => FALSE,

	'stricton' => FALSE,

	'failover' => array(),

	'save_queries' => TRUE
    );



* Ejecutar la url **<direccion>/Migraciones** 
* Para empezar a utilizar la aplicacion loguearse como admin@bolsatrabajo.es con contraseña admin.
