# ForoHubChallenge-BackEnd
# 🗣️ Foro Hub - API REST - Oracle ONE

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=java">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.0-brightgreen?style=for-the-badge&logo=spring-boot">
  <img src="https://img.shields.io/badge/Spring%20Security-JWT-red?style=for-the-badge&logo=spring-security">
  <img src="https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql">
  <img src="https://img.shields.io/badge/Status-Terminado-success?style=for-the-badge">
</p>

## 📄 Descripción

**Foro Hub** es una API RESTful desarrollada como desafío final de la especialización Backend en el programa **Oracle Next Education (ONE)**. 

El objetivo principal es replicar la funcionalidad del backend de un foro, permitiendo a los usuarios:
1.  Crear un nuevo tópico.
2.  Mostrar todos los tópicos creados.
3.  Mostrar un tópico específico.
4.  Actualizar un tópico.
5.  Eliminar un tópico.

Además, implementa mecanismos de **autenticación y autorización** mediante tokens **JWT (JSON Web Token)** para asegurar la integridad y seguridad de los datos.

## ⚙️ Funcionalidades

### 🔐 Autenticación
- **Login de Usuario:** Generación de Token JWT para acceso seguro.
- **Validación:** Filtros de seguridad para verificar el token en cada petición (Stateless).

### 📝 Gestión de Tópicos (CRUD)
- **Registrar Tópico:** Valida que no existan duplicados (mismo título y mensaje).
- **Listar Tópicos:** Muestra los tópicos activos con paginación.
- **Actualizar Tópico:** Permite modificar título, mensaje o estado.
- **Eliminar Tópico:** Realiza una eliminación lógica o física (según configuración) en la base de datos.

## 🛠️ Tecnologías Utilizadas

* **Java 17**: Lenguaje principal.
* **Spring Boot 3**: Framework para el desarrollo ágil.
* **Spring Security**: Gestión de autenticación y protección contra ataques.
* **JWT (Auth0)**: Generación y validación de tokens de acceso.
* **Spring Data JPA**: Persistencia de datos.
* **MySQL**: Base de datos relacional (Compatible con PostgreSQL).
* **Flyway Migration**: Control de versiones de la base de datos.
* **Lombok**: Reducción de código repetitivo (Boilerplate).
* **Bean Validation**: Validaciones de datos de entrada.

## 🚀 Cómo ejecutar el proyecto

### Prerrequisitos
1.  Tener instalado **Java 17**.
2.  Tener instalado **MySQL** (o PostgreSQL).
3.  Tener un cliente API como **Insomnia** o **Postman**.

### Configuración de Variables de Entorno
En el archivo `src/main/resources/application.properties`, configura tus credenciales:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/forohub_db
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update

# Configuración JWT
api.security.secret=tu_secreto_super_seguro
