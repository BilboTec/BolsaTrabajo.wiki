Una vez instalada la aplicacion se pueden realizar las copias de seguridad.
Estas se guardan en el servidor ftp que se haya configurado en un archivo zip.
Este zip contiene otro zip con la base de datos y el contenido de la carpeta data que incluye las imagenes, los archivos de texto de los cuerpos de email.

### Restauración
1. Descomprimir el archivo zip.
2. Importar en phpMyAdmin o su cliente de MySQL el archivo backup.
3. Extraer en la carpeta data de la aplicación el resto de archivos.

Listo para volver a utilizar.
