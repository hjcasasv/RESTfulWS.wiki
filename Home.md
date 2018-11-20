## Tabla de contenidos
* [Acerca de](#acerca-de)
* [Proyecto](#proyecto)
* [Guías](#gu%C3%ADas)

## Acerca de
**RESTfulWS** es un proyecto de servicios web desarrollado por Hector Casas para la materia de computacion avanzada en java.

## Proyecto

### Descripción
Servicios web para manejar archivos, directorios, usuarios y enviar notificaciones.

### Requerimientos
**Java:** jdk1.7+  
**Servidor web:** Apache Tomcat v8+  
**Servidor DB:** Simulación por medio de las clases en el paquete `org.godhc.restfulws.repository`

**Dependencias**  
Las dependencias del proyecto se encuentran dentro del archivo `pom.xml`.
* com.fasterxml.jackson.core
* com.fasterxml.jackson.datatype
* commons-fileupload
* javax.annotation
* javax.el
* javax.inject
* javax.mail
* javax.servlet
* javax.servlet.jsp
* javax.servlet.jsp.jstl
* javax.validation
* junit
* org.aspectj
* org.apache.commons
* org.apache.logging.log4j
* org.aspectj
* org.glassfish.web
* org.springframework

### Clases
**org.godhc.restfulws.rest.DirectoryRest**  
Clase @Controller que se encarga de los servicios web para el manejo de directorios.

*Variables*
* `FileService fileService` Instancia @Autowired de la clase FileService para el manejo de archivos.

*Métodos*
* `ResponseEntity<?> showOptions()`  
Muestra la documentación del recurso.  
```
OPTIONS .../api/v1/directory
```
* `Map<String, Object> getFilesJSON(@RequestParam(value = "dir") String dir)`  
Lista los archivos del directorio (respuesta en JSON).  
```
GET .../api/v1/directory?dir=
```
* `FileLinkListResource getFilesXML(@RequestParam(value = "dir") String dir)`  
Lista los archivos del directorio (respuesta en XML).  
```
GET .../api/v1/directory?dir=
```

**org.godhc.restfulws.rest.FileRest**  
Clase @Controller que se encarga de los servicios web para el manejo de archivos.

*Variables*
* `FileService fileService` Instancia @Autowired de la clase FileService para el manejo de archivos.

*Métodos*
* `ResponseEntity<?> showOptions()`  
Muestra la documentación del recurso.  
```
OPTIONS .../api/v1/file
```
* `View downloadFile(@RequestParam(value = "path") String path)`  
Descarga un archivo.  
```
GET .../api/v1/file?path=
```
* `String deleteFile(@RequestParam(value = "path") String path)`  
Elimina un archivo.  
```
DELETE .../api/v1/file?path=
```
* `ResponseEntity<?> uploadFile(@RequestParam(value = "file") MultipartFile file, @RequestParam(value = "name") String name, @RequestParam(value = "dir") String dir)`  
Sube un archivo.  
```
POST .../api/v1/file name="imagen.jpg" dir="/Files" file@/Users/User/Downloads/imagen.jpg --form
```

**org.godhc.restfulws.rest.IndexRest**  
Clase @Controller que se encarga de listar los recursos disponibles.

*Métodos*
* `ResponseEntity<?> showOptions()`  
Muestra la documentación del recurso.  
```
OPTIONS .../api/v1
```
* `Map<String, Object> indexJSON()`  
Lista los recursos disponibles (respuesta en JSON).  
```
GET .../api/v1
```
* `Resource indexXML()`  
Lista los recursos disponibles (respuesta en XML).  
```
GET .../api/v1
```

**org.godhc.restfulws.rest.NotificationRest**  
Clase @Controller que se encarga de los servicios web para el envío de notificaciones.

*Variables*
* `NotificationService notificationService` Instancia @Autowired de la clase NotificationService para el envío de notificaciones.

*Métodos*
* `ResponseEntity<?> showOptions()`  
Muestra la documentación del recurso.  
```
OPTIONS .../api/v1/notify
```
* `Map<String, Object> getNotificationsJSON()`  
Lista las notificaciones enviadas (respuesta en JSON).  
```
GET .../api/v1/notify
```
* `NotificationLinkListResource getNotificationsXML()`  
Lista las notificaciones enviadas (respuesta en XML).  
```
GET .../api/v1/notify
```
* `ResponseEntity<?> notify(@RequestBody NotificationForm form)`  
Envía una notificación.  
```
POST .../api/v1/notify subject="hello" message="Hello from Spring" toAddress="a@email.com" ccAddress="b@email.com"
```

**org.godhc.restfulws.rest.UserRest**  
Clase @Controller que se encarga de los servicios web para el manejo de usuarios.

*Variables*
* `UserService userService` Instancia @Autowired de la clase UserService para el manejo de usuarios.

*Métodos*
* `ResponseEntity<?> userIndex()`  
Muestra la documentación del recurso.  
```
OPTIONS .../api/v1/user
```
* `ResponseEntity<?> userOptions(@PathVariable("username") String username)`  
Muestra la documentación del recurso.  
```
OPTIONS .../api/v1/user/{username}
```
* `Map<String, Object> getUsersJSON()`  
Lista los usuarios (respuesta en JSON).  
```
GET .../api/v1/user
```
* `UserLinkListResource getUsersXML()`  
Lista los usuarios (respuesta en XML).  
```
GET .../api/v1/user
```
* `Map<String, Object> getUserJSON(@PathVariable("username") String username)`  
Muestra la información del usuario (respuesta en JSON).  
```
GET .../api/v1/user/{username}
```
* `UserResource getUserXML(@PathVariable("username") String username)`  
Muestra la información del usuario (respuesta en XML).  
```
GET .../api/v1/user/{username}
```
* `void deleteUser(@PathVariable("username") String username)`  
Elimina un usuario.  
```
DELETE .../api/v1/user/{username}
```
* `ResponseEntity<User> create(@RequestBody UserForm form)`  
Crea un usuario.  
```
POST .../api/v1/user username="user" password="pass" fullName="John Doe"
```
* `void update(@PathVariable("username") String username, @RequestBody UserForm form)`  
Modifica un usuario.  
```
PUT .../api/v1/user/{username} username="user" password="pass" fullName="John Doe"
```

## Guías
**Clonar el repositorio**  
```
git clone https://github.com/hjcasasv/RESTfulWS.git
```

**Importar a Eclipse**  
1. Dar clic en `File -> Import -> Existing Projects into Workspace`.
2. Seleccionar la carpeta raíz donde se clonó el proyecto.
3. Correr `Maven install`.

**Configuración de los requerimientos**  
1. Dentro del archivo `pom.xml` se pueden modificar las dependencias del proyecto y la configuración de Maven.
2. Para modificar el "classpath" de Java:
	1. Dar clic derecho al proyecto en Eclipse.
	2. Seleccionar `Properties`.
	3. Dentro de `Java Build Path` se pueden configurar las propiedades de compilación.

**Exportar .war**  
1. Dar clic derecho al proyecto en Eclipse.
2. Seleccionar `Export -> WAR file`.

**Desplegar el archivo .war**  
1. Descargar o exportar el archivo WAR.
2. Ir a la página principal de Tomcat `http://localhost:8080`.
3. Dar clic en `Manager App`.
4. Escribir el usuario y contraseña correctos.
5. Dar clic en `Choose File` y seleccionar el archivo WAR.
6. Dar clic en `Desplegar`.