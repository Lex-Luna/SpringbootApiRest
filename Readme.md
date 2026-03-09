# LexApiRest

LexApiRest es una API RESTful desarrollada con el framework Spring Boot. El proyecto está diseñado para interactuar con bases de datos relacionales y proporcionar servicios web robustos y escalables.

---

## 🚀 Tecnologías Utilizadas

Este proyecto utiliza las siguientes herramientas y frameworks:

- **Java 21**: La versión LTS más reciente para aprovechar las últimas mejoras de rendimiento.
- **Spring Boot 3.5.11**: Framework principal para el desarrollo de la aplicación.
- **Spring Data JPA**: Para la gestión de la persistencia de datos y el acceso a la base de datos de forma sencilla.
- **Spring Web**: Para la creación de endpoints REST y el manejo de peticiones HTTP.
- **PostgreSQL**: Driver de base de datos para entornos de producción y desarrollo.
- **Maven**: Herramienta de gestión de dependencias y construcción del proyecto.

---

## 🛠️ Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente:

- **Java Development Kit (JDK) 21** o superior.
- **Apache Maven** 3.6+
- **PostgreSQL** en ejecución.

---

## ⚙️ Configuración del Proyecto

Para que la aplicación se conecte a tu base de datos, debes configurar el archivo `src/main/resources/application.properties` (o `.yml`):

```properties
# Configuración de la base de datos PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/tu_base_de_datos
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña

# Configuración de JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## 🏃 Ejecución

Para ejecutar la aplicación localmente, abre una terminal en la raíz del proyecto y utiliza el siguiente comando de Maven:

```bash
mvn spring-boot:run
```

La API estará disponible por defecto en: **http://localhost:8080**

---

## 🧪 Pruebas

El proyecto incluye soporte para pruebas unitarias e integración con `spring-boot-starter-test`. Para ejecutar los tests:

```bash
mvn test
```

---

## 📦 Estructura del Proyecto

```
src/
├── main/
│   ├── java/
│   │   └── com/lex/apirest/
│   │       ├── controllers/       # Controladores REST
│   │       ├── services/          # Servicios de lógica de negocio
│   │       ├── models/            # Entidades y DTOs
│   │       ├── repositories/      # Interfaces de acceso a datos
│   │       └── LexapirestApplication.java
│   └── resources/
│       ├── application.properties  # Configuración
│       ├── static/                # Archivos estáticos
│       └── templates/             # Templates HTML
└── test/
    └── java/                       # Tests unitarios
```

- **Controladores**: Contienen los endpoints REST de la API.
- **Servicios**: Implementan la lógica de negocio.
- **Modelos**: Clases de entidades y DTOs.
- **Repositorios**: Interfaces para la interacción con la base de datos.
- **pom.xml**: Archivo de configuración de Maven con todas las dependencias.