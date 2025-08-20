Foro Hub 👩‍💻
Foro Hub es una plataforma de discusión diseñada para que los usuarios puedan comunicarse y debatir fácilmente. Permite crear y responder a temas, así como participar en conversaciones.

Funcionalidades ⚙️
Gestión de usuarios: Permite registrarse e iniciar sesión.
Gestión de temas: Los usuarios pueden crear, editar y eliminar sus propios temas de discusión.
Interacción con temas: Es posible responder a los temas existentes.
Visualización: Se pueden listar tanto los usuarios como los temas creados.
Seguridad: Utiliza JWT para la autenticación de usuarios.
Tecnologías empleadas ⚒️
El proyecto está construido con:

Java y Spring Boot
Spring Security para la seguridad
JWT para la autenticación
JPA para la persistencia de datos
H2 Database para el desarrollo y las pruebas
Postman para probar la API
Swagger para la documentación de la API
Estructura del proyecto 🖥️
El código está organizado en las siguientes secciones:

Entities: Clases que representan las tablas de la base de datos.
Dto: Clases para transferir datos entre el cliente y el servidor.
Repository: Interfaces para interactuar con la base de datos (operaciones CRUD).
Service: Contiene la lógica de negocio de la aplicación.
Controller: Maneja las solicitudes HTTP.
Security: Configuración de seguridad y autenticación.
Cómo instalarlo 🚧
Clonar el repositorio:
git clone https://github.com/manuelceron/ChallengeForoHub
Acceder al directorio:
cd ForoHub
Abrir en tu IDE: Abre el proyecto en IntelliJ IDEA o Eclipse.
Configuración de la base de datos 📈
Por defecto, el proyecto usa una base de datos H2 en memoria. Puedes cambiarla a MySQL u otra en el archivo application.properties.

Documentación de la API con Swagger 📊
Swagger genera automáticamente la documentación de la API. Puedes acceder a ella en:

http://localhost:8080/swagger-ui/index.html
Ejecución 🚀
Para iniciar la aplicación, ejecuta el siguiente comando en la raíz del proyecto:

mvn spring-boot:run
La aplicación estará disponible en http://localhost:8080.

Endpoints principales:
/login: Para autenticar usuarios (POST con username y password).
/usuarios: Para listar usuarios (requiere token JWT).
/topicos: Para crear, actualizar y eliminar temas.
Ejemplos de uso 📑
Autenticación: Envía un POST a /login con tus credenciales para obtener un token JWT.
Crear un tópico: Envía un GET a /topico/topicos con el token JWT en los encabezados y el cuerpo del tópico en formato JSON.
Contribuciones ⌨️
¡Las contribuciones son bienvenidas! Si tienes ideas o quieres hacer cambios, por favor, abre un "issue" para discutirlo o envía un "pull request" después de hacer un "fork" del proyecto.

Licencia 🚀
Este proyecto está bajo la Licencia MIT. Consulta el archivo LICENSE para más detalles.