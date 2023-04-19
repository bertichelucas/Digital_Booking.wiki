**Instrucciones de cómo un nuevo integrante debería armarse su ambiente de desarrollo**
- Instalar los IDEs IntelliJ IDEA y Visual Studio Code.
- Instalar MySQL Workbench
- Instalar Postman
- Añadir la extensión de Selenium IDE al navegador
- Clonar el repositorio
- Abrir la carpeta 'grupo-09' del proyecto, y dentro de ella las carpetas "back" en IntelliJ y "front" en Visual Studio Code.

- **Front-End**
  - Para utilizar la aplicación, en una carpeta y en la terminal, clonar el repositorio.
    - $ git clone url
  - En la carpeta de frontend instalar los paquetes de node.
    - $ npm install
  - Para iniciar el proyecto.
    - $ npm run dev

- **Backend**
  - Para correr el back se debe abrir el mismo en su IDE de preferencia por ejemplo Intellij.
  - Modificar el application.properties con usuario y contraseña.
Correr la Api.

- **Base de datos**
  - Recuerde crear su base de datos antes de ejecutar el proyecto y actualizar el nombre de la misma en el archivo application.properties.
  - El proyecto está configurado para conectarse a una base de datos MySQL pero puede cambiar en el application.properties las propiedades de conexión que se ajusten a su base de datos.
  - Desde el apartado File seleccionar “Run SQL Script” u “Open SQL Script” y correr el script que creara el schema con el nombre db_digitalbooking y sus tablas y relaciones correspondientes. (<!-- nombre del schema -->). Los scripts se encuentran <!-- donde se encuentran los schemas -->.
  - Posteriormente abrir y correr el script de inserción de datos (<!-- script de inserción de datos -->).