**Job-bank** esta desarrollado desde **windows**. Para ello se han utilizado los programas de  Xampp y CodeIgniter para su desarrollo.

**XAMPP** es un programa gratuito y fácil de instalar que simula un servidor, el cual instala MariaDB y PHP, los cuales son claves para la instalación y desarrollo del proyecto. Para instalarlo ve a este [link](https://www.apachefriends.org/es/index.html).

En MariaDB se almacenara la base de datos de la bolsa de trabajo y PHP nos permite programar en el backend, es decir trabajar en el servidor. 

**Opciones de descarga**

* Mediante ZIP. 

1. Descomprime el archivo ZIP en una carpeta (click derecho, extraer en ...) y cambiar el nombre de la carpeta a **job-bank**, o darle otro nombre pero tener en cuenta ese nombre para los siguientes pasos. 
2. Mete la carpeta descomprimida en la carpeta htdocs del XAMPP.
3. Abra en el navegador [phpmyadmin](http://localhost/phpmyadmin/) (localhost/phpmyadmin)
4. Crea una base de datos con el nombre **jobankdb** y crea un usuario con todos los permisos para está, cuyo nombre es **cooldeveloper** y cuya contraseña es **cooldeveloper**
5. Escribe en tu navegador [localhost/job-bank/migrate](http://localhost/job-bank/migrate) para importar la base de datos al proyecto









