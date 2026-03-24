# InundaGO

InundaGO es una aplicación web multiplataforma para el cálculo de rutas inteligentes teniendo en cuenta zonas inundables y nivel de riesgo asociado.

La aplicación puede ejecutarse en cualquier dispositivo con navegador web moderno (Windows, macOS, Linux, Android o iOS), ofreciendo una interfaz responsive y dinámica.

El sistema integra frontend, backend y base de datos geoespacial, permitiendo generar rutas principales y alternativas, visualizar zonas de riesgo, almacenar historial de consultas y gestionar usuarios autenticados.


**Aplicacion desplegada:** 

https://zippy-bavarois-5be7c3.netlify.app/


## Arquitectura del Sistema

El proyecto sigue una arquitectura cliente-servidor:

```
Usuario
  ↓
Aplicacion Web (Angular 20)
  ↓
API REST (Spring Boot 4)
  ↓
Capa de servicios
  ↓
Capa de repositorios
  ↓
PostgreSQL + PostGIS (Supabase)
```

La comunicación se realiza mediante peticiones HTTP con autenticación basada en JWT. El backend se despliega en Render y el frontend en Netlify.


## Tecnologias

### Frontend

- Angular 20.3.9 (standalone components)
- TypeScript 5.9
- Mapbox GL JS 3.18
- Tailwind CSS + DaisyUI
- HttpClient / RxJS
- JWT (interceptor HTTP)
- Iconify Icons

### Backend

- Java 21: Lenguaje principal
- Spring Boot 4.0.2: Framework principal
- Spring Security: Autenticación y autorización
- JPA / Hibernate + Hibernate Spatial: Mapeo de geometrías PostGIS
- JTS Core 1.19: Operaciones con geometrías
- JJWT 0.12.6: Generación y validación de tokens
- Maven: Gestión de dependencias

### Base de datos

- PostgreSQL + PostGIS: Almacenamiento relacional y geoespacial.

### Despliegue

- Netlify: frontend
- Render: backend
- Supabase: base de datos


### Caracteristicas principales

Análisis de rutas con inteligencia geoespacial
- Cálculo de ruta principal optimizada entre origen y destino
- Detección automática de zonas inundables en el trayecto mediante consultas PostGIS
- Puntuación de riesgo combinando datos geoespaciales y meteorológicos
- Ruta alternativa disponible únicamente cuando la ruta principal es catalogada como insegura: — el botón solo aparece cuando hay una alternativa real que ofrecer

Integración meteorológica en paralelo
- Consulta simultánea a OpenWeatherMap para cada zona inundable del trayecto
- Las llamadas se realizan en paralelo mediante hilos Java (`Thread` + `Collections.synchronizedList`), minimizando el tiempo de respuesta
- El riesgo climático se pondera junto al riesgo geoespacial para el resultado final

Cartografía interactiva
- Mapa Mapbox GL JS en pantalla completa
- Rutas pintadas con código de color según el nivel de riesgo detectado
- Capa visual de zonas inundables activable/desactivable por el usuario
- Selección de origen y destino directamente sobre el mapa
- Reverse geocoding para mostrar nombres de ubicación legibles

Gestión de usuarios
- Registro e inicio de sesión con validación de datos
- Perfil editable con actualización en tiempo real en toda la interfaz
- Historial de rutas consultadas por usuario autenticado
- Sesión persistente mediante JWT con interceptor automático

Experiencia de usuario
- Diseño completamente responsive adaptado a dispositivos móviles
- Sistema de notificaciones tipo toastr para feedback no intrusivo
- Indicador visual de carga durante operaciones asíncronas
- Actualización dinámica sin recargas de página


### Seguridad

- Autenticación basada en JWT con expiración configurable
- Spring Security como capa de proteccion global de endpoints
- Configuración centralizada de CORS en SecurityConfig
- Interceptor HTTP en Angular que inyecta el token en cada petición
- AuthGuard en Angular para bloquear el acceso a rutas privadas sin sesión activa
- Variables sensibles (claves API, cadenas de conexión) gestionadas por entorno


## Instalación y ejecución

Requisitos previos:

- Java 21
- Maven 3.9+
- Angular CLI
- PostgreSQL con extensión PostGIS

BASE DE DATOS:

​-sql: CREATE EXTENSION IF NOT EXISTS postgis;

Configura las variables de conexión en `application.properties`.

BACKEND:

cd backend
mvn spring-boot:run

FRONTEND:

cd frontend/inundago-frontend
npm install
ng serve

Accede a `http://localhost:4200`


## Endpoints principales de la API

| Metodo | Ruta | Descripcion |
|--------|------|-------------|
| POST | `/auth/login` | Inicio de sesion |
| POST | `/auth/register` | Registro de usuario |
| POST | `/api/v1/routes/calculate` | Calculo de ruta con analisis de riesgo |
| GET | `/api/v1/routes/me` | Historial de rutas del usuario |
| DELETE | `/api/v1/routes/me` | Eliminar historial de rutas |
| GET | `/api/v1/flood-zones` | Obtener zonas inundables |
| GET | `/api/v1/users/me` | Perfil del usuario actual |

---

### Contribuciones por Miembro

 **JESSICA** Arquitectura, lógica de negocio e integraciones

#### Backend completo

- Diseño e implementación de la arquitectura en capas (controladores, servicios, repositorios)
- Modelado de entidades con soporte geoespacial: rutas como LineString, coordenadas como Point (PostGIS, SRID 4326)
- DTOs de entrada y salida para todos los módulos: autenticación, rutas, usuarios, alertas y zonas inundables
- Servicio de rutas (RouteServiceImpl): cálculo, análisis de riesgo, almacenamiento y recuperación del historial
- Integración con la API de Mapbox para el cálculo de rutas y rutas alternativas en una sola llamada, siendo la primera del array la ruta principal
- Integración con OpenWeatherMap mediante llamadas en paralelo usando hilos (Thread + Collections.synchronizedList) para evaluar el riesgo climático por zona inundable
- Consultas geoespaciales con PostGIS (ST_DWithin, ST_GeomFromText) para detectar zonas inundables en el trayecto
- Servicio de alertas según el nivel de riesgo detectado
- Reverse geocoding integrado en el backend
- Manejo global de excepciones con GlobalExceptionHandler y respuestas de error estandarizadas

#### Seguridad

- Configuración completa de Spring Security con autenticación stateless
- Implementación del filtro JWT (JwtAuthFilter) que valida el token en cada petición entrante
- Servicio JWT (JwtServiceImpl) para generación y validación de tokens con JJWT
- Configuración global de CORS en SecurityConfig para permitir peticiones desde el frontend desplegado
- Validación de datos de registro con RegisterRequestValidator

#### Despliegue

- Despliegue del backend en **Render** usando variables de entorno para credenciales
- Configuracion del perfil de producción (application-prod.properties) con inyección de variables de entorno
- Despliegue de la base de datos PostgreSQL + PostGIS en **Supabase**
- Despliegue del frontend en **Netlify**

### Frontend

#### Autenticación y seguridad

- Implementación de las pantallas de **login y registro** completas (lógica y estilos)
- Configuración del AuthGuard para proteger las rutas privadas de la aplicación, redirigiendo al login si no hay sesión activa
- Interceptor JWT en Angular que adjunta automáticamente el token de autenticación a las peticiones HTTP

#### Panel de rutas y mapa

- Ajustes en el panel de rutas: estética de botones, estilos y disposición visual
- Lógica para mostrar u ocultar el botón de ruta alternativa únicamente cuando el backend indica que la ruta principal no es segura, evitando mostrar opciones innecesarias al usuario
- Indicador de carga (loading) para mostrar visualmente cuándo la aplicación está procesando una operación
- Implementación de iconos con Iconify

#### Perfil de usuario y navbar

- Sincronización del nombre del usuario en el navbar: cuando el usuario actualiza su nombre en el perfil, el cambio se refleja automáticamente en la barra de navegación sin necesidad de recargar la página
- Persistencia de los datos de usuario tras modificar el perfil

#### Diseño y responsive

- Modificación de fondos y estilos visuales generales de la aplicación
- Adaptación del navbar para móvil: reposicionamiento y cambio de estado de botones según el tamaño de pantalla, haciendo la aplicación completamente responsive

#### Notificaciones

- Implementación del sistema de **alertas tipo toastr** para mostrar notificaciones de las alertas meteorológicas

