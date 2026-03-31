¡Bienvenido a la wiki de la TECHCUP-FUTBOL!
# ⚽ TECHCUP FÚTBOL
## Especificación de requisitos de software

Plataforma digital para la gestión del torneo semestral de fútbol del programa de Ingeniería de Sistemas, Inteligencia Artificial, Ciberseguridad y Estadística de la Escuela Colombiana de Ingeniería Julio Garavito.

---

# 📖 1. Introducción

El presente documento describe los requerimientos de software para el desarrollo de TECHCUP, una solución tecnológica que centraliza la gestión de torneos de fútbol dentro de la universidad.

El sistema permitirá:

- Gestionar torneos
- Administrar equipos
- Registrar participantes
- Consultar partidos y resultados
- Simplificar el proceso de inscripción
- Centralizar la información del torneo

La plataforma será una aplicación web que permitirá la interacción organizada entre todos los participantes del torneo.

---

# 🧭 2. Descripción General del Sistema

TECHCUP será una plataforma web diseñada para facilitar la gestión del torneo de fútbol universitario.

El sistema permitirá a los usuarios interactuar mediante una interfaz web según su rol dentro de la plataforma.

La información será almacenada en una base de datos y el sistema interactuará con servicios externos como:

- Servicios de autenticación
- Servicios financieros

---

# 👥 2.1 Roles del Sistema

| Rol | Descripción |
|----|----|
| Jugador | Puede registrarse en equipos y participar en torneos. |
| Capitán | Crea y gestiona equipos y los inscribe en torneos. |
| Árbitro | Consulta información sobre los partidos que debe arbitrar. |
| Organizador | Crea y gestiona los torneos. |
| Administrador | Controla el funcionamiento general del sistema. |

---

# ⚙️ 2.2 Suposiciones y Dependencias

El sistema depende de los siguientes elementos:

- Conexión a internet para su funcionamiento.
- Servicios externos de autenticación.
- Servicios financieros para validar pagos.

**Dependencias**

- D1: Servicios de autenticación  
- D2: Servicios financieros

---

# 📋 3. Requerimientos Funcionales

Los requerimientos funcionales describen las acciones que el sistema debe realizar.

| ID | Requerimiento |
|----|---------------|
| RF-01 | El sistema permite a un visitante registrarse con correo institucional (`@escuelaing.edu.co`) o con correo personal de Gmail (`@gmail.com`). |
| RF-02 | El sistema permite a un usuario autenticarse con correo y contraseña, generando un token JWT para gestionar su sesión. |
| RF-03 | El sistema permite a un usuario cerrar su sesión, invalidando su token activo. |
| RF-04 | El sistema permite al administrador listar, inactivar y cambiar el rol de cualquier usuario. |
| RF-05 | El sistema registra en un log de auditoría las acciones clave de los usuarios: inicio de sesión, cambio de estado de pago, cambio de roles y modificación de resultados de partidos. |
| RF-06 | El sistema permite a un jugador registrado crear su perfil deportivo indicando posición de juego, número dorsal y semestre (si es estudiante). |
| RF-07 | El sistema permite a un jugador actualizar su perfil deportivo en cualquier momento. |
| RF-08 | El sistema permite a un jugador subir una foto de perfil en formato JPG, PNG o PDF con un tamaño máximo de 5 MB. |
| RF-09 | El sistema permite a un jugador sin equipo marcarse como disponible para ser contactado por capitanes. |
| RF-10 | El sistema permite a los capitanes buscar jugadores disponibles filtrando por posición de juego y semestre. |
| RF-11 | El sistema permite a un jugador registrado crear un equipo, asignándole nombre, escudo y colores de uniforme, adquiriendo automáticamente el rol de capitán de ese equipo. |
| RF-12 | El sistema permite al capitán invitar jugadores a su equipo. |
| RF-13 | El sistema permite a un jugador aceptar o rechazar una invitación para unirse a un equipo. |
| RF-14 | El sistema valida que un equipo tenga mínimo 7 y máximo 12 jugadores, y que más de la mitad pertenezcan a los programas definidos. |
| RF-15 | El sistema no permite que un jugador pertenezca a más de un equipo simultáneamente. |
| RF-16 | El sistema permite a cualquier usuario consultar los integrantes y la información de cualquier equipo participante. |
| RF-17 | El sistema permite al capitán organizar la alineación de su equipo antes de cada partido, seleccionando 7 titulares y marcando el resto como reservas. |
| RF-18 | El sistema no permite realizar cambios en los integrantes de un equipo una vez el torneo se encuentra en estado **Activo** o **En Progreso**. |
| RF-19 | El sistema permite al organizador crear un torneo con su información básica: nombre, fecha inicial, fecha final, cantidad de equipos y costo por equipo. El torneo se crea en estado **Borrador**. |
| RF-20 | El sistema permite al organizador definir el reglamento, fechas importantes, horarios de partidos, canchas y sanciones del torneo. |
| RF-21 | El sistema permite al organizador cambiar el estado del torneo a través de su ciclo de vida: Borrador → Activo → En Progreso → Finalizado. |
| RF-22 | El sistema solo permite iniciar un torneo si existen al menos dos equipos con pago en estado **Aprobado**. |
| RF-23 | El sistema permite a cualquier usuario autenticado consultar la información pública del torneo: reglamento, fechas, equipos participantes y calendario de partidos. |
| RF-24 | El sistema permite al capitán inscribir su equipo en un torneo activo subiendo el comprobante de pago. La inscripción inicia en estado **Pendiente**. |
| RF-25 | El sistema permite al organizador consultar una bandeja con los comprobantes de pago pendientes de revisión. |
| RF-26 | El sistema permite al organizador cambiar el estado de una inscripción: Pendiente → En Revisión → Aprobado / Rechazado. |
| RF-27 | El sistema registra en el log de auditoría cada cambio de estado de una inscripción, con marca de tiempo y el usuario que realizó la acción. |
| RF-28 | Solo los equipos con inscripción en estado **Aprobado** podrán participar en el torneo. |
| RF-29 | El sistema genera automáticamente los partidos de la fase de grupos al iniciar el torneo. |
| RF-30 | El sistema permite al organizador asignar un árbitro a cada partido. |
| RF-31 | El sistema permite al árbitro consultar los detalles de los partidos que tiene asignados: fecha, hora, cancha y equipos. |
| RF-32 | El sistema permite al organizador registrar el marcador, goleadores y tarjetas (amarillas y rojas) de un partido. |
| RF-33 | El sistema permite a cualquier usuario consultar las alineaciones de los equipos participantes en un partido. |
| RF-34 | El sistema calcula y actualiza automáticamente la tabla de posiciones al registrar el resultado de un partido, mostrando: partidos jugados, ganados, empatados, perdidos, goles a favor, goles en contra, diferencia de gol y puntos. |
| RF-35 | El sistema genera automáticamente las llaves eliminatorias (cuartos de final, semifinal y final) al activar la fase eliminatoria del torneo. |
| RF-36 | El sistema permite consultar las estadísticas del torneo: máximos goleadores, historial de partidos y resultados por equipo. |
| RF-37 | El sistema permite al administrador consultar el log de auditoría con todas las acciones registradas. |

---

## 🧩 4. Requerimientos No Funcionales
 
Los requerimientos no funcionales describen las características de calidad, restricciones técnicas y atributos del sistema.
 
| Código | Nombre | Descripción |
|--------|--------|-------------|
| RNF-001 | Restricción de acceso por dominio | El sistema debe garantizar que solo usuarios con correo verificado (`@escuelaing.edu.co` o `@gmail.com`) puedan registrarse y acceder. Ninguna sesión puede iniciarse sin verificación del dominio del correo. |
| RNF-002 | Tokens de sesión seguros | El sistema debe gestionar sesiones mediante tokens JWT firmados, con tiempo de expiración configurable. Las sesiones deben invalidarse al cerrar sesión o al detectar inactividad prolongada. |
| RNF-003 | Control de roles y permisos (RBAC) | El sistema debe implementar control de acceso basado en roles (RBAC) para restringir las funcionalidades según el tipo de usuario: Jugador, Capitán, Organizador, Árbitro y Administrador. |
| RNF-004 | Registro de auditoría | El sistema debe registrar las acciones relevantes de los usuarios (quién, qué acción, cuándo) para fines de auditoría y trazabilidad. Los registros no pueden ser modificados ni eliminados por usuarios regulares. Las acciones auditadas son: inicio de sesión, cambio de estado de pago, modificación de resultados de partidos y cambios de roles. |
| RNF-005 | Gestión segura de archivos | Los comprobantes de pago y fotos subidas deben almacenarse de forma segura, accesibles únicamente por los roles autorizados. No deben ser públicamente accesibles mediante URL directa. |
| RNF-006 | Restricción de archivos subidos | Los archivos de comprobante de pago y foto de perfil deben ser imágenes (JPG, PNG) o PDF, con un tamaño máximo de **5 MB** por archivo. |
| RNF-007 | Trazabilidad del estado de inscripción | Cada cambio de estado de una inscripción (Pendiente → En Revisión → Aprobado / Rechazado) debe quedar registrado con marca de tiempo y el usuario que realizó la acción. |
| RNF-008 | Backend Spring Boot por capas | El backend debe desarrollarse con Spring Boot separado en capas: controladores, servicios, repositorios y entidades. |
| RNF-009 | API REST | El sistema debe exponer sus funcionalidades mediante una API REST desarrollada con Spring Boot, siguiendo convenciones estándar de verbos HTTP (`GET`, `POST`, `PUT`, `DELETE`) y códigos de respuesta HTTP. |
| RNF-010 | Frontend React con TypeScript | El frontend debe desarrollarse como una aplicación web utilizando React con TypeScript. |
| RNF-011 | Base de datos PostgreSQL | El sistema debe utilizar PostgreSQL como motor de base de datos relacional principal. |
| RNF-012 | Microservicio de imágenes con MongoDB | El almacenamiento de imágenes (fotos de perfil, escudos de equipos y comprobantes de pago) debe gestionarse mediante un microservicio independiente en Spring Boot conectado a MongoDB. |
| RNF-013 | Validación de integridad de datos | El sistema debe aplicar validaciones en la capa de negocio y en base de datos: un jugador no puede pertenecer a dos equipos, el número de jugadores por equipo debe estar entre 7 y 12, y más de la mitad deben pertenecer a los programas definidos. |
| RNF-014 | Tiempo de respuesta de la API | Los endpoints de consulta frecuente (tabla de posiciones, lista de partidos, búsqueda de jugadores) deben responder en **menos de 2 segundos** bajo condiciones normales de uso. |
| RNF-015 | Actualización automática de estadísticas | La tabla de posiciones y las estadísticas deben recalcularse automáticamente al registrar un resultado, sin intervención manual del organizador. |
| RNF-016 | Generación inmediata de llaves eliminatorias | La generación de llaves eliminatorias (cuartos de final, semifinal y final) debe ejecutarse de forma automática e inmediata al activar la fase eliminatoria, sin tiempos de espera perceptibles. |
| RNF-017 | Diseño responsive | La interfaz web debe ser responsive y adaptarse correctamente a dispositivos móviles, tablets y escritorio para facilitar el acceso desde cualquier dispositivo. |
| RNF-018 | Despliegue en contenedores Docker | El sistema debe estar completamente dockerizado, con contenedores independientes para el backend, frontend, base de datos PostgreSQL y MongoDB, orquestados mediante Docker Compose para facilitar su despliegue en cualquier entorno. |
| RNF-019 | Mantenibilidad del código | El código debe seguir los patrones de diseño definidos por el equipo, estar documentado en sus componentes principales y estructurado con Maven, facilitando la incorporación de nuevos integrantes al proyecto. |
| RNF-020 | Disponibilidad durante el torneo activo | El sistema debe estar disponible durante todo el periodo activo del torneo (estado **En Progreso**). Debe contar con respaldo periódico de la base de datos que permita restaurar el estado en caso de falla sin pérdida de datos. |
| RNF-021 | Pipeline de integración continua | El proyecto debe contar con un pipeline de CI/CD configurado en GitHub Actions que ejecute automáticamente la compilación y las pruebas unitarias ante cada Pull Request hacia la rama `develop`. |

---

## 📊 6. Diagramas
 
- 
![Diagrama de Contexto](https://github.com/I-am-Cristian/TECHCUP-FUTBOL-BACKEND/blob/develop/docs/images/DiagramaContexto.png)
- Diagrama de Clases UML *(en construcción)*
- Diagramas de Casos de Uso *(en construcción)*
- [Mockup y flujo de navegación](https://enjoy-slush-87404811.figma.site/)

---

## 🏗️ 6. Arquitectura Tecnológica
 
| Componente | Tecnología |
|------------|------------|
| Backend | Spring Boot (Java 17, Maven) |
| API | REST — Spring Boot |
| Frontend | React + TypeScript |
| Base de datos principal | PostgreSQL |
| Almacenamiento de imágenes | MongoDB (microservicio independiente) |
| Seguridad | Spring Security + JWT |
| Contenedores | Docker + Docker Compose |
| CI/CD | GitHub Actions |
| Gestión de proyecto | Jira (Scrum + Kanban) |
| Diseño UI | Figma |

---

# 🎯 Objetivo del Sistema

TECHCUP busca transformar la organización del torneo universitario de un proceso manual a una plataforma digital centralizada, mejorando:

- la organización del torneo
- la transparencia en resultados
- la comunicación entre participantes
- la gestión de equipos y partidos

---

*Documento elaborado por el equipo de desarrollo — DOSW Company*  
*Escuela Colombiana de Ingeniería Julio Garavito*