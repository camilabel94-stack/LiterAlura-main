•LiterAlura

Aplicación desarrollada en Java utilizando Spring Boot que permite consultar información de libros desde una API externa y almacenarlos en una base de datos PostgreSQL.

• Tecnologías utilizadas

Java 17

Spring Boot

Spring Data JPA

PostgreSQL

Maven

API Gutendex

Jackson (procesamiento JSON)

• Funcionalidades

La aplicación permite:

 Buscar libros por título

 Registrar libros en la base de datos

 Listar libros registrados

 Listar autores
 
 Listar autores vivos en determinado año

 Listar libros por idioma

 Base de datos

La aplicación utiliza PostgreSQL para almacenar:

libros

autores

idiomas

información de publicación

• Cómo ejecutar el proyecto

Clonar el repositorio

git clone https://github.com/TUUSUARIO/literalura.git

Configurar la base de datos PostgreSQL.

Configurar las variables en application.properties.

Ejecutar el proyecto con Maven:

mvn spring-boot:run
