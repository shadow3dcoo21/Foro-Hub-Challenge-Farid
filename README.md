
📌 Descripción

Foro-Hub Farid es una API RESTful desarrollada en Spring Boot, pensada para gestionar tópicos y respuestas en un foro. Incluye:

Autenticación segura con JWT

Validaciones de negocio

Persistencia en MySQL

Migraciones automáticas con Flyway

Con esta API puedes crear, listar, actualizar y eliminar tópicos y respuestas de manera segura y estructurada.

📌 Funcionalidades principales

✅ Gestión de Tópicos

Crear un tópico nuevo

Listar todos los tópicos

Ver un tópico específico

Actualizar un tópico existente

Eliminar un tópico

✅ Gestión de Respuestas

Crear una respuesta (POST /respuestas)

Listar respuestas (GET /respuestas)

Eliminar una respuesta (DELETE /respuestas/{id})

✅ Otras características destacadas

Rutas limpias y semánticas (RESTful)

Validaciones de entrada según reglas de negocio

Persistencia con MySQL y migraciones gestionadas por Flyway

Seguridad y control de acceso con Spring Security

✅ Seguridad con JWT

Registro y login de usuarios

Control de acceso a rutas privadas

✅ Buenas prácticas

Separación de capas: Controller, Service, Repository

Validaciones de datos

Documentación de endpoints clara

🛠️ Tecnologías utilizadas
Tecnología	Uso
Java 17+	Lenguaje base
Spring Boot	Framework principal
Spring Security	Autenticación y autorización
Flyway	Migraciones automáticas de la base
MySQL	Base de datos relacional
JPA / Hibernate	ORM para persistencia de datos
HATEOAS (opcional)	Navegación entre recursos (HAL)
🔐 Seguridad

Spring Security para autenticación y autorización

Rutas públicas y privadas bien definidas

Protección de endpoints sensibles con JWT

📦 Endpoints REST
🧵 Tópicos (/topicos)
Método	Ruta	Descripción
POST	/topicos	Crear nuevo tópico
GET	/topicos	Listar todos los tópicos
GET	/topicos/{id}	Obtener un tópico por ID
PUT	/topicos/{id}	Actualizar un tópico
DELETE	/topicos/{id}	Eliminar un tópico
💬 Respuestas (/respuestas)
Método	Ruta	Descripción
POST	/respuestas	Crear una nueva respuesta
GET	/respuestas	Listar respuestas paginadas
DELETE	/respuestas/{id}	Eliminar una respuesta
🧠 Estructura del Proyecto
src/
├── controller/      → Controladores REST
├── dto/             → Clases de transferencia de datos
├── model/           → Entidades de base de datos
├── repository/      → Interfaces JPA
├── service/         → Lógica de negocio
├── config/          → Configuración de seguridad JWT
├── security/        → Filtros, utils y autenticación
└── db/migration/    → Scripts de Flyway (ej: V1__init.sql)


👨‍💻 Autor:
Farid Lucio Gonzales Gonzalo

📄 Licencia
Este proyecto está bajo MIT License. Consulta el archivo LICENSE para más detalles.