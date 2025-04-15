# Descripción
Este proyecto es construido para dar solución a la evidencia **GA7-220501096-AA5-EV01** del programa tecnólogo en análisis y desarrollo de software ofrecido por el Servicio Nacional de Aprendizaje SENA del año 2025. Este contiene una **API REST** construida con [NestJS](https://nestjs.com) para cumplir con los requerimientos presentados por la guía de aprendizaje.

# Requerimientos
* Se requiere realizar un servicio web para un registro y un inicio de sesión. El servicio recibirá un usuario y una contraseña, si la autenticación es correcta saldrá un mensaje de autenticación satisfactoria en caso contrario debe devolver error en la autenticación.
* El código debe contener comentarios.
* Se debe crear el proyecto utilizando herramientas de versionamiento.

# Configuración de entorno
Teniendo en cuenta el desarrollo empleado se requiere tener un entorno con los siguiente requisitos para poder levantar el proyecto, configurarlo y ejecutar sus peticiones.
## Tecnologías utilizadas
<table>
<tbody>
<tr>
<td><img src="https://nestjs.com/logo-small-gradient.d792062c.svg" alt="nestjs" width="40" /></td>
<td>NestJS - la versión más reciente y cli </td>
<td><a href="https://docs.nestjs.com/first-steps" target="_blank">NestJS</a></td>
</tr>
<tr>
<td><img src="https://miro.medium.com/v2/resize:fit:900/1*TY9uBBO9leUbRtlXmQBiug.png" alt="nodejs" width="40" /></td>
<td>NodeJS - la versión 20.16.0</td>
<td><a href="https://nodejs.org/es" target="_blank">NodeJS</a></td>
</tr>
<tr>
<td><img src="https://www.docker.com/app/uploads/2023/05/symbol_blue-docker-logo.png" alt="docker" width="40" /></td>
<td>Docker - como contenedor de imágenes para la base de datos</td>
<td><a href="https://www.docker.com" target="_blank">Docker desktop</a></td>
</tr>
<tr>
<td><img src="https://setapp.com/cdn-cgi/image/quality=75,format=auto,width=320/https://store.setapp.com/app/297/42234/icon-1743527232-67ec1d406d381.png" alt="tableplus" width="40" /></td>
<td>Tableplus - como administrador de base de datos e interfaz gráfica de esta</td>
<td><a href="https://tableplus.com/download/" target="_blank">Tableplus</a></td>
</tr>
<tr>
<td><img src="https://images.sftcdn.net/images/t_app-icon-m/p/917c77e8-96d1-11e6-8453-00163ed833e7/3780880766/mysql-com-icon.png" alt="mysql" width="40" /></td>
<td>MySQL - como base de datos</td>
<td>La imagen se instala en el Docker cuando se ejecuta</td>
</tr>
<tr>
<td><img src="https://nocodestartup.io/wp-content/uploads/2024/01/postman-nocode.webp" alt="postman" width="40" /></td>
<td>Postman - como plataforma de peticiones hacia la API REST</td>
<td><a href="https://www.postman.com/downloads/" target="_blank">Postman</a></td>
</tr>
</tbody>
</table>

> [!IMPORTANT]  
> Para llevar a cabo la configuración de su entorno de desarrollo local es necesario instalar los programas necesarios y expuestos en la tabla

## Paso a paso
Para poder ejecutar el proyecto en su entorno de desarrollo local, se sugieren estos pasos:
1. Clonar repositorio
1. Instalar dependencias
1. Configurar variables de entorno
1. Levantar la imagen del docker
1. Conectar el administrador de DB con la imagen de Docker
1. Levantar el proyecto
1. Configurar Postman / importar colección
1. Probar

### Clonar repositorio
Para mayor facilidad le dejamos nuevamente el comando para copiar el repositorio  
```
git clone https://github.com/DtaboSENA/auth-mock-example.git
```

### Instalar dependencias
Recuerde usar el comando de instalación según su manejador de paquetes, para **npm** sería el siguiente  
```
npm i
```

### Configurar variables de entorno
Una vez clonado e instaladas las dependencias puede dar un recorrido rápido por la estructura del proyecto donde encontrará los directorios base de un proyecto de tipo REST API con Typescript generado por el cli de NestJS y un archivo docker-compose.  
Este proyecto tiene una configuración de variables de entorno, eso significa que utiliza un archivo `.env` en la raíz del proyecto

> [!WARNING]
> El archivo **docker-compose.yml** también está configurado para recibir variables de entorno

La estructura del archivo `.env` puede ser más o menos así 
```
PORT=4848
# MySQL
MYSQL_VERSION=8.0
DB_HOST=localhost
DB_PORT=3307
DB_USER=db_user
DB_PASSWORD=db_pass
DB_NAME=db_name
DB_ROOT_PASSWORD=root123
```
> [!NOTE]
> Siéntase libre de configurar sus variables como desee mientras sean válidas, por ejemplo, no use una imagen de MySQL que no exista o que Docker no soporte

Por otro lado, si se da un vistazo a los `scripts` del archivo `package.json` encontrará que dejamos 2 de ellos que serán de mucha ayuda para levantar el entorno, estos son:
- `docker`: este comando le permitirá levantar la imagen del docker configurando el MySQL utilizando las variables de entorno
- `docker:off`: este comando le permitirá matar la imagen del docker apagando y eliminandola para volver a crearla  

### Comandos docker con npm
```
npm run docker
```
```
npm run docker:off
```

## Postman
Igualmente se generó una colección de Postman para hacer pruebas de la API REST y sus requerimientos, esta colección tiene 3 peticiones y un par de variables de entorno
[Auth mock example.postman_collection.json](https://github.com/user-attachments/files/19746051/Auth.mock.example.postman_collection.json)
