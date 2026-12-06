# Centro SanaEsencia — Aplicación móvil

**Proyecto académico | Desarrollo de Aplicaciones Móviles**

## 1. Información del equipo

**Grupo:** 4

**Integrantes:**
- Felipe Araya
- Antonia Muñoz

## 2. Descripción del proyecto

Centro SanaEsencia es una aplicación móvil Android desarrollada para facilitar la consulta de servicios de atención, profesionales disponibles y la gestión de reservas del centro.

La aplicación permite a los pacientes registrarse, iniciar sesión, revisar el catálogo de servicios, consultar disponibilidad y administrar sus citas. También incorpora herramientas para facilitar la llegada al centro, como la consulta de recorridos y ubicación.

El proyecto utiliza una arquitectura basada en Android y microservicios, con persistencia centralizada en MySQL y servicios desplegados en AWS.

> Esta aplicación corresponde a un proyecto académico y no es el sistema oficial de SanaEsencia ni realiza reservas directamente en Medilink.

## 3. Objetivo del proyecto

Desarrollar una aplicación móvil que facilite la interacción entre pacientes y el centro, centralizando la consulta de servicios y profesionales, la disponibilidad de horas y la gestión de reservas.

Se busca entregar una experiencia sencilla, organizada y accesible desde dispositivos Android.

## 4. Funcionalidades principales

| Módulo | Descripción |
|---|---|
| Registro e inicio de sesión | Permite crear una cuenta e ingresar mediante credenciales. |
| Gestión de usuarios | Maneja los roles de paciente, especialista y administrador. |
| Catálogo | Permite consultar los servicios y profesionales disponibles. |
| Agenda y disponibilidad | Muestra fechas y horarios disponibles según el profesional y la modalidad. |
| Reservas | Permite crear, consultar, reprogramar y cancelar citas. |
| Gestión de especialistas | Permite revisar agendas y configurar disponibilidad. |
| Administración | Permite gestionar cuentas, profesionales, boxes, agendas y citas según los permisos correspondientes. |
| Mensajería | Permite la comunicación remota entre el paciente y el centro. |
| Ubicación y recorridos | Incorpora GPS y consulta de rutas hacia la sede mediante un servicio externo. |
| Recursos del dispositivo | Integra permisos y acceso a cámara, galería y aplicaciones externas de mapas y WhatsApp. |

## 5. Tecnologías utilizadas

### Aplicación móvil
- Kotlin.
- Android Studio.
- Jetpack Compose.
- Material Design 3.
- Arquitectura MVVM.
- Room.
- Retrofit.

### Backend e infraestructura
- Spring Boot.
- Microservicios.
- MySQL.
- AWS EC2.
- Ubuntu Server.
- Nginx.
- HTTPS.

### API externa
- TrueWay Directions mediante RapidAPI, consultada desde el microservicio de reservas.

## 6. Arquitectura del sistema

La aplicación utiliza una arquitectura que separa la interfaz, la lógica de negocio y el acceso a los datos.

La comunicación con el backend se realiza mediante Retrofit y los microservicios desarrollados con Spring Boot.

```mermaid
flowchart TD
    A[Aplicación Android] --> B[ViewModel]
    B --> C[Repository]
    C --> D[Retrofit]
    D --> E[Servidor AWS / Nginx]
    E --> F[Microservicio de usuarios]
    E --> G[Microservicio de catálogo]
    E --> H[Microservicio de reservas]
    F --> I[(MySQL)]
    G --> I
    H --> I
    H --> J[API TrueWay Directions]
```

Los tres microservicios principales son:

- **Usuarios:** administra el registro, inicio de sesión, cuentas y roles.
- **Catálogo:** entrega información de servicios y especialistas.
- **Reservas:** administra disponibilidad, agenda, citas y consultas de recorridos.

## 7. Flujo general de navegación

El flujo principal de la aplicación comienza con el acceso del usuario y continúa según el tipo de cuenta y las funcionalidades disponibles.

```mermaid
flowchart TD
    A[Inicio de la aplicación] --> B{¿Tiene una cuenta?}
    B -->|No| C[Registro]
    B -->|Sí| D[Inicio de sesión]
    C --> D
    D --> E[Inicio según el rol]
    E --> F[Catálogo de servicios]
    E --> G[Agenda y reservas]
    E --> H[Perfil]
    E --> I[Mensajería]
    E --> J[Ubicación y recorridos]
    G --> K[Seleccionar profesional]
    K --> L[Consultar disponibilidad]
    L --> M[Confirmar reserva]
    M --> N[Administrar cita]
```

## 8. Reglas importantes del sistema

- La disponibilidad se consulta según el profesional y la modalidad.
- Las reservas se almacenan de forma centralizada en MySQL.
- El servidor evita cruces de horarios entre pacientes, profesionales y boxes.
- Para las citas presenciales, el servidor asigna un box.
- Las citas online no utilizan box.
- La cancelación requiere al menos 12 horas de anticipación.
- Los roles determinan las operaciones permitidas para cada usuario.
- La aplicación no cuenta con sincronización con Medilink.

## 9. Instalación y ejecución

### Requisitos

- Android 7.0 o superior (API 24).
- Conexión a internet.
- Servicios de AWS activos para utilizar las funcionalidades conectadas al backend.

### Instalación mediante APK

1. Descargar el archivo APK desde el enlace disponible.
2. Abrir el archivo desde el dispositivo Android.
3. Autorizar la instalación si el sistema lo solicita.
4. Completar la instalación.
5. Abrir la aplicación y registrar una cuenta o ingresar con una cuenta existente.

**Versión de la aplicación:** 1.4  
**Código de versión:** 5  
**Paquete:** `com.example.sanaesencia`

**Descarga del APK:**  
https://54.204.182.160/descargas/SanaEsencia-1.4.apk

**SHA-256:**
`ecdb466a5b88656a97e187199d73f19a08eea5037ef66b0fd7380f3077a9ba20`

### Ejecución desde Android Studio

1. Abrir la carpeta raíz del proyecto en Android Studio.
2. Instalar el SDK de Android API 37.
3. Sincronizar el proyecto con Gradle.
4. Seleccionar un dispositivo o emulador compatible.
5. Ejecutar la aplicación.

Para compilar y ejecutar las pruebas:

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

## 10. Repositorios

**Aplicación Android:**  
https://github.com/AMunozPSo/SanaEsencia-ET

**Backend y microservicios:**  
https://github.com/AMunozPSo/Sanaesencia-Microservicios

El repositorio del backend contiene las ramas correspondientes a los microservicios de usuarios, catálogo y reservas.

## 11. Pruebas y validaciones

El proyecto incluye pruebas unitarias y verificaciones de funcionamiento para distintos componentes de la aplicación.

Entre las validaciones documentadas se encuentran:

- Validación de registro y acceso de usuarios.
- Control de permisos y roles.
- Persistencia y consulta de información.
- Sincronización del catálogo.
- Validación de disponibilidad y cruces de horarios.
- Creación, reprogramación y cancelación de reservas.
- Verificación de estados y lógica de los ViewModel.
- Consultas de recorridos mediante el backend.

La documentación del proyecto registra una cobertura de lógica mediante JaCoCo de:

- **86,87 %** de líneas.
- **81,75 %** de instrucciones.
- **61,08 %** de ramas.

Estos porcentajes corresponden a los paquetes de lógica considerados en el informe de cobertura, no a la totalidad de la interfaz gráfica.

## 12. Evidencias de la aplicación

En esta sección se incorporarán capturas reales de las pantallas principales para mostrar el funcionamiento de la aplicación.



1. Pantalla de inicio de sesión.
   ![Inicio de sesión](docs/imagenes/login.jpg)
2. Pantalla de registro
3. ![Registro](docs/imagenes/registro.jpg)
4. Pantalla principal.
   ![Inicio](docs/imagenes/inicio.jpg)
6. Catálogo de servicios.
 ![Catalogo](docs/imagenes/catalogo.jpg)
13. Perfil de usuario.
![Perfil](docs/imagenes/perfil.jpg)
15. Mensajería.
![mensajeriapt1](docs/imagenes/mensajeriapt1.jpg)
![mensajeriapt2](docs/imagenes/mensajeriapt2.jpg)
17. Ubicación y recorrido hacia el centro.
![Ubicacionpt1](docs/imagenes/ubicacionpt1.jpg)
![Ubicacionpt2](docs/imagenes/ubicacionpt2.jpg)
## 13. Conclusión

El desarrollo de Centro SanaEsencia permitió implementar una aplicación móvil orientada a facilitar la gestión de servicios y reservas de un centro de atención.

Mediante Kotlin, Jetpack Compose, arquitectura MVVM y una infraestructura de microservicios desplegada en AWS, se desarrolló una solución que integra gestión de usuarios, catálogo, agenda, reservas, mensajería y ubicación.

El proyecto reúne conocimientos de desarrollo móvil, comunicación con servicios web, persistencia de datos y organización de una arquitectura distribuida, dando como resultado una aplicación Android funcional y documentada.
