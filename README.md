<h1 align="center">ApunteIA</h1>

<p align="center">
  <strong>AI-Powered Mobile Learning Assistant</strong>
  <br>
  Full-Stack Native Android Application
</p>

<p align="center">
  <a href="#english">English</a> ·
  <a href="#español">Español</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-4B2A46?style=for-the-badge&logo=kotlin&logoColor=F3E6EC" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Android-6E1D2F?style=for-the-badge&logo=android&logoColor=F3E6EC" alt="Android" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-7E4968?style=for-the-badge&logo=jetpackcompose&logoColor=F3E6EC" alt="Jetpack Compose" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring%20Boot-6E1D2F?style=for-the-badge&logo=springboot&logoColor=F3E6EC" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL-4B2A46?style=for-the-badge&logo=postgresql&logoColor=F3E6EC" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-B47A9A?style=for-the-badge&logo=docker&logoColor=1A1026" alt="Docker" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/REST%20APIs-9E3F57?style=for-the-badge&logo=postman&logoColor=F3E6EC" alt="REST APIs" />
  <img src="https://img.shields.io/badge/Generative%20AI-7E4968?style=for-the-badge&logoColor=F3E6EC" alt="Generative AI" />
  <img src="https://img.shields.io/badge/JWT-4B2A46?style=for-the-badge&logo=jsonwebtokens&logoColor=F3E6EC" alt="JWT" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-MVVM%20%C2%B7%20Clean%20%C2%B7%20Layered-2C182F?style=for-the-badge&labelColor=6E1D2F" alt="Architecture" />
</p>

---

## English

### About the project

ApunteIA is a full-stack native Android application designed to enhance students' learning experience through artificial intelligence, digital note management, personalized assessments, and knowledge gap identification.

The application allows students to scan academic notes, organize study materials by subject, process information using generative AI, and reinforce their knowledge through quizzes and learning assessments.

The project combines mobile application development, backend engineering, REST API integration, database management, software architecture, and artificial intelligence.

### Key features

- User registration and authentication.
- Course and academic note management.
- Note scanning using the device camera.
- Optical Character Recognition (OCR) for text extraction.
- AI-powered note processing and study material generation.
- Quiz generation and learning assessments.
- Identification of knowledge gaps.
- Learning progress and recent activity tracking.
- Multilingual user interface.
- Independent language preferences for AI-generated content.
- JWT authentication and role-based access control.

### Technology stack

| Frontend | Backend |
|---|---|
| Kotlin | Kotlin |
| Android Studio | Spring Boot |
| Jetpack Compose | Spring Security |
| Material Design 3 | Spring Data JPA |
| MVVM | Hibernate |
| Clean Architecture | Layered Architecture |
| Hilt | REST APIs |
| Retrofit and OkHttp | JWT Authentication |
| CameraX | PostgreSQL |
| Google ML Kit | H2 Database |
| Navigation Compose | Docker and Docker Compose |
| JUnit and Mockito | Gradle and Postman |

### Software architecture

The project follows a client-server architecture, separating the native Android application from backend services through REST APIs.

#### Frontend

The mobile application follows Clean Architecture and the MVVM design pattern.

- **Presentation:** user interfaces, ViewModels, navigation and UI state management.
- **Domain:** business models, use cases and repository contracts.
- **Data:** API communication, data sources, repository implementations and data mapping.

#### Backend

The backend follows a layered architecture to separate responsibilities and improve maintainability.

- Controllers
- Services
- Repositories
- Entities
- DTOs and Mappers
- Security and exception handling

### Artificial intelligence integration

Generative AI is integrated into the learning workflow to process academic notes and generate educational content.

The application allows users to configure the language of AI-generated responses independently from the interface language, providing a more flexible and personalized learning experience.

### Internationalization and localization

ApunteIA supports four languages:

- Spanish
- English
- Portuguese
- Italian

The localization implementation includes:

- Dynamic language switching.
- Persistent language preferences.
- Native Android string resources.
- Localization inside and outside Jetpack Compose.
- Locale-aware date and number formatting.
- Localized validation and error messages.
- Independent AI response language preferences.

The implementation uses LanguageManager, AppCompatDelegate and a custom L10n utility to manage localized resources across different application layers.

### Security

The application incorporates security mechanisms such as:

- JWT-based authentication.
- Role-based access control.
- Password hashing with BCrypt.
- Input validation.
- Protected REST API endpoints.
- Centralized error handling.

### Testing and validation

According to the project's technical documentation, the localization implementation was validated through:

- 47 successful unit tests.
- Successful Android debug compilation.
- Manual testing across all four supported languages.
- Validation of localized messages, errors and scanning workflows.
- Independent AI response language testing.

### Repository structure

    ApunteIA/
    ├── frontend/
    │   ├── app/
    │   ├── gradle/
    │   └── README.md
    ├── backend/
    │   ├── src/
    │   ├── postman/
    │   ├── Dockerfile
    │   ├── docker-compose.yml
    │   └── README.md
    └── README.md

### Getting started

#### Prerequisites

- JDK 17
- Android Studio
- Android SDK
- Git
- Docker and Docker Compose (optional)

#### Backend

1. Navigate to the backend directory.
2. Configure the required environment variables.
3. Start the Spring Boot application using Gradle.
4. Use H2 for local development or PostgreSQL for containerized environments.

#### Frontend

1. Open the frontend directory in Android Studio.
2. Synchronize the Gradle dependencies.
3. Configure the backend API connection.
4. Run the application on an Android emulator or physical device.

For additional instructions, refer to the documentation inside each directory:

- [Frontend documentation](./frontend/README.md)
- [Backend documentation](./backend/README.md)

### Academic context

| | |
|---|---|
| University | Universidad Nacional de Costa Rica (UNA) |
| Degree | Information Systems Engineering |
| Course | EIF411 - Mobile Platforms Design and Programming |
| Academic period | Second Semester, 2026 |
| Project type | Collaborative academic software development |

---

## Español

### Acerca del proyecto

ApunteIA es una aplicación móvil nativa para Android, desarrollada bajo un enfoque full-stack, cuyo objetivo es mejorar la experiencia de aprendizaje de los estudiantes mediante inteligencia artificial, gestión digital de apuntes, evaluaciones personalizadas e identificación de brechas de conocimiento.

La aplicación permite escanear apuntes académicos, organizar material de estudio por materia, procesar información mediante inteligencia artificial generativa y reforzar los conocimientos a través de cuestionarios y evaluaciones.

El proyecto combina desarrollo de aplicaciones móviles, ingeniería de backend, integración de APIs REST, gestión de bases de datos, arquitectura de software e inteligencia artificial.

### Funcionalidades principales

- Registro y autenticación de usuarios.
- Gestión de cursos y apuntes académicos.
- Escaneo de apuntes mediante la cámara.
- Reconocimiento óptico de caracteres (OCR).
- Procesamiento de apuntes y generación de material de estudio mediante IA.
- Generación de cuestionarios y evaluaciones.
- Identificación de brechas de conocimiento.
- Seguimiento del progreso y actividad reciente.
- Interfaz de usuario multiidioma.
- Configuración independiente del idioma del contenido generado por IA.
- Autenticación JWT y control de acceso por roles.

### Tecnologías utilizadas

| Frontend | Backend |
|---|---|
| Kotlin | Kotlin |
| Android Studio | Spring Boot |
| Jetpack Compose | Spring Security |
| Material Design 3 | Spring Data JPA |
| MVVM | Hibernate |
| Clean Architecture | Arquitectura en capas |
| Hilt | APIs REST |
| Retrofit y OkHttp | Autenticación JWT |
| CameraX | PostgreSQL |
| Google ML Kit | Base de datos H2 |
| Navigation Compose | Docker y Docker Compose |
| JUnit y Mockito | Gradle y Postman |

### Arquitectura de software

El proyecto implementa una arquitectura cliente-servidor, separando la aplicación móvil nativa de los servicios del backend mediante APIs REST.

#### Frontend

La aplicación móvil utiliza Clean Architecture y el patrón de diseño MVVM.

- **Presentación:** interfaces, ViewModels, navegación y gestión del estado.
- **Dominio:** modelos de negocio, casos de uso y contratos de repositorios.
- **Datos:** comunicación con APIs, fuentes de datos, repositorios y mapeo de información.

#### Backend

El backend utiliza una arquitectura en capas que facilita la separación de responsabilidades y el mantenimiento del sistema.

- Controladores.
- Servicios.
- Repositorios.
- Entidades.
- DTOs y Mappers.
- Seguridad y manejo de excepciones.

### Integración de inteligencia artificial

La inteligencia artificial generativa se incorpora al flujo de aprendizaje para procesar apuntes académicos y generar contenido educativo.

La aplicación permite seleccionar el idioma de las respuestas generadas por IA independientemente del idioma de la interfaz, ofreciendo una experiencia de aprendizaje más flexible y personalizada.

### Internacionalización y localización

ApunteIA cuenta con soporte para cuatro idiomas:

- Español.
- Inglés.
- Portugués.
- Italiano.

La implementación incluye:

- Cambio dinámico de idioma.
- Persistencia de preferencias de idioma.
- Recursos nativos de Android.
- Localización dentro y fuera de Jetpack Compose.
- Adaptación regional de fechas y números.
- Traducción de mensajes de validación y error.
- Configuración independiente del idioma de las respuestas de IA.

Se utilizaron LanguageManager, AppCompatDelegate y una utilidad personalizada denominada L10n para gestionar los recursos localizados en las diferentes capas de la aplicación.

### Seguridad

La aplicación incorpora mecanismos de seguridad como:

- Autenticación mediante JWT.
- Control de acceso por roles.
- Hash de contraseñas mediante BCrypt.
- Validación de datos de entrada.
- Protección de endpoints REST.
- Manejo centralizado de errores.

### Pruebas y validación

Según la documentación técnica del proyecto, la implementación de localización fue validada mediante:

- 47 pruebas unitarias exitosas.
- Compilación satisfactoria de Android.
- Pruebas manuales en los cuatro idiomas.
- Validación de mensajes, errores y procesos de escaneo.
- Pruebas del idioma independiente de las respuestas de inteligencia artificial.

### Estructura del repositorio

    ApunteIA/
    ├── frontend/
    │   ├── app/
    │   ├── gradle/
    │   └── README.md
    ├── backend/
    │   ├── src/
    │   ├── postman/
    │   ├── Dockerfile
    │   ├── docker-compose.yml
    │   └── README.md
    └── README.md

### Instalación y ejecución

#### Requisitos

- JDK 17.
- Android Studio.
- Android SDK.
- Git.
- Docker y Docker Compose (opcional).

#### Backend

1. Ingresar al directorio backend.
2. Configurar las variables de entorno requeridas.
3. Iniciar la aplicación Spring Boot mediante Gradle.
4. Utilizar H2 para desarrollo local o PostgreSQL para entornos contenerizados.

#### Frontend

1. Abrir el directorio frontend desde Android Studio.
2. Sincronizar las dependencias de Gradle.
3. Configurar la conexión con la API del backend.
4. Ejecutar la aplicación en un emulador o dispositivo Android.

Para consultar instrucciones adicionales:

- [Documentación del Frontend](./frontend/README.md)
- [Documentación del Backend](./backend/README.md)

### Contexto académico

| | |
|---|---|
| Universidad | Universidad Nacional de Costa Rica (UNA) |
| Carrera | Ingeniería en Sistemas de Información |
| Curso | EIF411 - Diseño y Programación de Plataformas Móviles |
| Periodo académico | II Ciclo, 2026 |
| Tipo de proyecto | Desarrollo colaborativo de software académico |

--- 

<p align="center">
  Developed at Universidad Nacional de Costa Rica · 2026
</p>
