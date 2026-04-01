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

## 3.1 Requerimiento Funcional 1

| Campo | Descripción |
|---|---|
| ID | RF-01 |
| Nombre del requerimiento | Registro de usuario |
| Descripción | El sistema debe permitir a un visitante registrarse con correo institucional `@escuelaing.edu.co` o con correo personal `@gmail.com`. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el visitante no debe estar registrado previamente y debe ingresar un correo válido permitido por la plataforma. |
| Actor | Visitante |
| Flujo principal | 1. El visitante accede al formulario de registro. <br> 2. Ingresa correo y contraseña. <br> 3. El sistema valida que el dominio del correo sea permitido. <br> 4. El sistema valida que el correo no esté registrado. <br> 5. El sistema crea la cuenta del usuario. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Registro de usuario**. |
| Poscondiciones | Se espera como resultado que el usuario quede registrado exitosamente en el sistema. |

---

## 3.2 Requerimiento Funcional 2

| Campo | Descripción |
|---|---|
| ID | RF-02 |
| Nombre del requerimiento | Autenticación de usuario |
| Descripción | El sistema debe permitir a un usuario autenticarse con correo y contraseña, generando un token JWT para gestionar su sesión. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el usuario debe estar previamente registrado y activo en la plataforma. |
| Actor | Usuario |
| Flujo principal | 1. El usuario accede a la opción de inicio de sesión. <br> 2. Ingresa correo y contraseña. <br> 3. El sistema valida las credenciales. <br> 4. El sistema genera un token JWT. <br> 5. El sistema concede acceso según el rol del usuario. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Autenticación de usuario**. |
| Poscondiciones | Se espera como resultado que el usuario inicie sesión correctamente y cuente con un token válido. |

---

## 3.3 Requerimiento Funcional 3

| Campo | Descripción |
|---|---|
| ID | RF-03 |
| Nombre del requerimiento | Cierre de sesión |
| Descripción | El sistema debe permitir a un usuario cerrar su sesión, invalidando su token activo. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el usuario debe tener una sesión iniciada. |
| Actor | Usuario |
| Flujo principal | 1. El usuario selecciona la opción de cerrar sesión. <br> 2. El sistema invalida el token activo o finaliza su uso. <br> 3. El sistema redirige al usuario a la pantalla de acceso. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Cerrar sesión**. |
| Poscondiciones | Se espera como resultado que el usuario finalice su sesión de forma segura. |

---

## 3.4 Requerimiento Funcional 4

| Campo | Descripción |
|---|---|
| ID | RF-04 |
| Nombre del requerimiento | Gestión de usuarios |
| Descripción | El sistema debe permitir al administrador listar, inactivar y cambiar el rol de cualquier usuario. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el administrador debe haber iniciado sesión y contar con permisos de administración. |
| Actor | Administrador |
| Flujo principal | 1. El administrador accede al módulo de usuarios. <br> 2. El sistema muestra la lista de usuarios. <br> 3. El administrador selecciona un usuario. <br> 4. El administrador modifica el rol o el estado del usuario. <br> 5. El sistema guarda los cambios realizados. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Gestionar usuarios**. |
| Poscondiciones | Se espera como resultado que la información del usuario quede actualizada correctamente. |

---

## 3.5 Requerimiento Funcional 5

| Campo | Descripción |
|---|---|
| ID | RF-05 |
| Nombre del requerimiento | Registro de auditoría de acciones |
| Descripción | El sistema debe registrar en un log de auditoría las acciones clave de los usuarios: inicio de sesión, cambio de estado de pago, cambio de roles y modificación de resultados de partidos. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, debe existir una acción relevante ejecutada por un usuario autenticado. |
| Actor | Sistema / Administrador |
| Flujo principal | 1. Un usuario realiza una acción relevante. <br> 2. El sistema identifica la acción ejecutada. <br> 3. El sistema registra usuario, acción, fecha y detalle. <br> 4. El administrador puede consultar posteriormente el log. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Registrar auditoría**. |
| Poscondiciones | Se espera como resultado que la acción quede almacenada en el log de auditoría. |

---

## 3.6 Requerimiento Funcional 6

| Campo | Descripción |
|---|---|
| ID | RF-06 |
| Nombre del requerimiento | Crear perfil deportivo |
| Descripción | El sistema debe permitir a un jugador registrado crear su perfil deportivo indicando posición de juego, número dorsal y semestre, si es estudiante. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el jugador debe estar autenticado y no tener un perfil deportivo creado previamente. |
| Actor | Jugador |
| Flujo principal | 1. El jugador accede al módulo de perfil deportivo. <br> 2. Ingresa su posición, dorsal y semestre. <br> 3. El sistema valida la información ingresada. <br> 4. El sistema registra el perfil deportivo del jugador. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Crear perfil deportivo**. |
| Poscondiciones | Se espera como resultado que el jugador tenga su perfil deportivo registrado en la plataforma. |

---

## 3.7 Requerimiento Funcional 7

| Campo | Descripción |
|---|---|
| ID | RF-07 |
| Nombre del requerimiento | Crear perfil deportivo |
| Descripción | El sistema debe permitir a un jugador registrado crear su perfil deportivo indicando posición de juego, número dorsal y semestre, si es estudiante. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el jugador debe estar autenticado y no tener un perfil deportivo creado previamente. |
| Actor | Jugador |
| Flujo principal | 1. El jugador accede al módulo de perfil deportivo. <br> 2. Ingresa su posición, dorsal y semestre. <br> 3. El sistema valida la información ingresada. <br> 4. El sistema registra el perfil deportivo del jugador. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Crear perfil deportivo**. |
| Poscondiciones | Se espera como resultado que el jugador tenga su perfil deportivo registrado en la plataforma. |

---

## 3.8 Requerimiento Funcional 8

| Campo | Descripción |
|---|---|
| ID | RF-08 |
| Nombre del requerimiento | Actualizar perfil deportivo |
| Descripción | El sistema debe permitir a un jugador actualizar su perfil deportivo en cualquier momento. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el jugador debe estar autenticado y tener un perfil deportivo existente. |
| Actor | Jugador |
| Flujo principal | 1. El jugador accede a su perfil deportivo. <br> 2. Modifica la información que desea actualizar. <br> 3. El sistema valida los nuevos datos. <br> 4. El sistema guarda los cambios realizados. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Actualizar perfil deportivo**. |
| Poscondiciones | Se espera como resultado que el perfil deportivo del jugador quede actualizado correctamente. |

---

## 3.9 Requerimiento Funcional 9

| Campo | Descripción |
|---|---|
| ID | RF-09 |
| Nombre del requerimiento | Subir foto de perfil |
| Descripción | El sistema debe permitir a un jugador subir una foto de perfil en formato JPG, PNG o PDF con un tamaño máximo de 5 MB. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el jugador debe estar autenticado y seleccionar un archivo válido. |
| Actor | Jugador |
| Flujo principal | 1. El jugador accede a la opción de subir foto. <br> 2. Selecciona un archivo desde su dispositivo. <br> 3. El sistema valida formato y tamaño del archivo. <br> 4. El sistema almacena la imagen y la asocia al perfil del jugador. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Subir foto de perfil**. |
| Poscondiciones | Se espera como resultado que la foto del jugador quede asociada a su perfil. |

---

## 3.10 Requerimiento Funcional 10

| Campo | Descripción |
|---|---|
| ID | RF-10 |
| Nombre del requerimiento | Marcar disponibilidad de jugador |
| Descripción | El sistema debe permitir a un jugador sin equipo marcarse como disponible para ser contactado por capitanes. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el jugador debe estar autenticado y no pertenecer a ningún equipo activo. |
| Actor | Jugador |
| Flujo principal | 1. El jugador accede a su perfil. <br> 2. Selecciona la opción de marcarse como disponible. <br> 3. El sistema valida que no pertenezca a un equipo. <br> 4. El sistema actualiza su estado como disponible. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Marcar disponibilidad**. |
| Poscondiciones | Se espera como resultado que el jugador aparezca disponible para búsquedas de capitanes. |

---

## 3.11 Requerimiento Funcional 11

| Campo | Descripción |
|---|---|
| ID | RF-11 |
| Nombre del requerimiento | Buscar jugadores disponibles |
| Descripción | El sistema debe permitir a los capitanes buscar jugadores disponibles filtrando por posición de juego y semestre. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el capitán debe estar autenticado y deben existir jugadores disponibles registrados en la plataforma. |
| Actor | Capitán |
| Flujo principal | 1. El capitán accede al módulo de búsqueda de jugadores. <br> 2. Ingresa filtros de posición o semestre. <br> 3. El sistema consulta los jugadores disponibles. <br> 4. El sistema muestra los resultados que cumplen con los filtros. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Buscar jugadores disponibles**. |
| Poscondiciones | Se espera como resultado que el capitán pueda visualizar jugadores disponibles para invitar. |

---

## 3.12 Requerimiento Funcional 12

| Campo | Descripción |
|---|---|
| ID | RF-12 |
| Nombre del requerimiento | Crear equipo |
| Descripción | El sistema debe permitir a un jugador registrado crear un equipo, asignándole nombre, escudo y colores de uniforme, adquiriendo automáticamente el rol de capitán de ese equipo. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el jugador debe estar autenticado y no pertenecer a otro equipo. |
| Actor | Jugador |
| Flujo principal | 1. El jugador accede al módulo de creación de equipos. <br> 2. Ingresa nombre, escudo y colores del uniforme. <br> 3. El sistema valida la información. <br> 4. El sistema crea el equipo. <br> 5. El sistema asigna al jugador como capitán del equipo. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Crear equipo**. |
| Poscondiciones | Se espera como resultado que el equipo quede creado y el usuario sea reconocido como capitán. |

---

## 3.13 Requerimiento Funcional 13

| Campo | Descripción |
|---|---|
| ID | RF-13 |
| Nombre del requerimiento | Invitar jugadores al equipo |
| Descripción | El sistema debe permitir al capitán invitar jugadores a su equipo. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el capitán debe estar autenticado, tener un equipo creado y existir jugadores elegibles para invitar. |
| Actor | Capitán |
| Flujo principal | 1. El capitán accede al equipo que administra. <br> 2. Busca o selecciona un jugador. <br> 3. El sistema valida que el jugador pueda ser invitado. <br> 4. El sistema registra la invitación enviada. |
| Diagrama de caso de uso | Imagen y link del caso de uso **Invitar jugador al equipo**. |
| Poscondiciones | Se espera como resultado que el jugador reciba una invitación pendiente para unirse al equipo. |

## 3.14 Requerimiento Funcional 14

| Campo | Descripción |
|---|---|
| ID | RF-14 |
| Nombre del requerimiento | Responder invitación de equipo |
| Descripción | El sistema debe permitir a un jugador aceptar o rechazar una invitación para unirse a un equipo. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el jugador debe estar autenticado y tener al menos una invitación pendiente. |
| Actor | Jugador |
| Flujo principal | 1. El jugador accede a sus invitaciones. <br> 2. Selecciona una invitación pendiente. <br> 3. Elige aceptar o rechazar. <br> 4. El sistema actualiza el estado de la invitación. <br> 5. Si acepta, el sistema lo vincula al equipo correspondiente. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que la invitación quede respondida y, en caso de aceptación, el jugador quede asociado al equipo. |

---

## 3.15 Requerimiento Funcional 15

| Campo | Descripción |
|---|---|
| ID | RF-15 |
| Nombre del requerimiento | Validar cantidad y composición del equipo |
| Descripción | El sistema debe validar que un equipo tenga mínimo 7 y máximo 12 jugadores, y que más de la mitad pertenezcan a los programas definidos. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el equipo debe tener jugadores registrados o estar en proceso de inscripción. |
| Actor | Sistema |
| Flujo principal | 1. El sistema consulta la cantidad de integrantes del equipo. <br> 2. Verifica que la cantidad esté entre 7 y 12 jugadores. <br> 3. Valida que más de la mitad de los integrantes pertenezcan a los programas definidos. <br> 4. El sistema aprueba o rechaza la validación. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el sistema determine si el equipo cumple o no con las condiciones exigidas. |

---

## 3.16 Requerimiento Funcional 16

| Campo | Descripción |
|---|---|
| ID | RF-16 |
| Nombre del requerimiento | Restringir jugador a un solo equipo |
| Descripción | El sistema no debe permitir que un jugador pertenezca a más de un equipo simultáneamente. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el jugador debe intentar unirse o ser agregado a un equipo. |
| Actor | Sistema |
| Flujo principal | 1. El sistema recibe una solicitud para vincular un jugador a un equipo. <br> 2. Verifica si el jugador ya pertenece a otro equipo. <br> 3. Si ya pertenece, rechaza la operación. <br> 4. Si no pertenece, permite la vinculación. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que cada jugador quede asociado como máximo a un solo equipo. |

---

## 3.17 Requerimiento Funcional 17

| Campo | Descripción |
|---|---|
| ID | RF-17 |
| Nombre del requerimiento | Consultar información de equipos |
| Descripción | El sistema debe permitir a cualquier usuario consultar los integrantes y la información de cualquier equipo participante. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, debe existir al menos un equipo registrado en la plataforma. |
| Actor | Usuario |
| Flujo principal | 1. El usuario accede al módulo de equipos. <br> 2. Selecciona un equipo participante. <br> 3. El sistema consulta la información del equipo y sus integrantes. <br> 4. El sistema muestra los datos al usuario. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el usuario visualice correctamente la información e integrantes del equipo seleccionado. |

---

## 3.18 Requerimiento Funcional 18

| Campo | Descripción |
|---|---|
| ID | RF-18 |
| Nombre del requerimiento | Organizar alineación del equipo |
| Descripción | El sistema debe permitir al capitán organizar la alineación de su equipo antes de cada partido, seleccionando 7 titulares y marcando el resto como reservas. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el capitán debe estar autenticado, tener un equipo registrado y existir un partido programado. |
| Actor | Capitán |
| Flujo principal | 1. El capitán accede al partido programado. <br> 2. Selecciona los jugadores titulares. <br> 3. El sistema valida que haya exactamente 7 titulares. <br> 4. El sistema marca al resto de jugadores como reservas. <br> 5. El sistema guarda la alineación. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el partido quede con la alineación del equipo definida correctamente. |

---

## 3.19 Requerimiento Funcional 19

| Campo | Descripción |
|---|---|
| ID | RF-19 |
| Nombre del requerimiento | Bloquear cambios en equipos con torneo activo |
| Descripción | El sistema no debe permitir realizar cambios en los integrantes de un equipo una vez el torneo se encuentra en estado **Activo** o **En Progreso**. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el equipo debe estar asociado a un torneo en estado Activo o En Progreso. |
| Actor | Sistema |
| Flujo principal | 1. Un usuario intenta modificar la plantilla del equipo. <br> 2. El sistema consulta el estado del torneo asociado. <br> 3. Si el torneo está Activo o En Progreso, el sistema rechaza la operación. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que la plantilla del equipo permanezca sin cambios durante el torneo activo o en progreso. |

---

## 3.20 Requerimiento Funcional 20

| Campo | Descripción |
|---|---|
| ID | RF-20 |
| Nombre del requerimiento | Crear torneo |
| Descripción | El sistema debe permitir al organizador crear un torneo con su información básica: nombre, fecha inicial, fecha final, cantidad de equipos y costo por equipo. El torneo se crea en estado **Borrador**. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el organizador debe estar autenticado y contar con permisos para gestionar torneos. |
| Actor | Organizador |
| Flujo principal | 1. El organizador accede al módulo de torneos. <br> 2. Ingresa la información básica del torneo. <br> 3. El sistema valida la información. <br> 4. El sistema crea el torneo en estado Borrador. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el torneo quede creado en estado Borrador. |

---

## 3.21 Requerimiento Funcional 21

| Campo | Descripción |
|---|---|
| ID | RF-21 |
| Nombre del requerimiento | Configurar información del torneo |
| Descripción | El sistema debe permitir al organizador definir el reglamento, fechas importantes, horarios de partidos, canchas y sanciones del torneo. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el torneo debe existir y el organizador debe tener permisos de edición. |
| Actor | Organizador |
| Flujo principal | 1. El organizador accede a la configuración del torneo. <br> 2. Registra o actualiza reglamento, fechas, horarios, canchas y sanciones. <br> 3. El sistema valida y guarda la información. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el torneo quede configurado con toda su información complementaria. |

---

## 3.22 Requerimiento Funcional 22

| Campo | Descripción |
|---|---|
| ID | RF-22 |
| Nombre del requerimiento | Cambiar estado del torneo |
| Descripción | El sistema debe permitir al organizador cambiar el estado del torneo a través de su ciclo de vida: **Borrador → Activo → En Progreso → Finalizado**. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el torneo debe existir y cumplir con las condiciones necesarias para cada transición. |
| Actor | Organizador |
| Flujo principal | 1. El organizador selecciona el torneo. <br> 2. Elige la transición de estado. <br> 3. El sistema valida si la transición es permitida. <br> 4. El sistema actualiza el estado del torneo. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el torneo quede en el nuevo estado definido. |

---

## 3.23 Requerimiento Funcional 23

| Campo | Descripción |
|---|---|
| ID | RF-22 |
| Nombre del requerimiento | Validar inicio del torneo |
| Descripción | El sistema solo debe permitir iniciar un torneo si existen al menos dos equipos con pago en estado **Aprobado**. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, deben existir inscripciones registradas para el torneo. |
| Actor | Sistema / Organizador |
| Flujo principal | 1. El organizador intenta iniciar el torneo. <br> 2. El sistema consulta las inscripciones del torneo. <br> 3. Verifica cuántos equipos tienen pago aprobado. <br> 4. Si hay al menos dos equipos aprobados, permite iniciar el torneo. <br> 5. Si no, rechaza la operación. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el torneo solo pueda iniciarse cuando cumpla la condición mínima de equipos aprobados. |

---

## 3.24 Requerimiento Funcional 24

| Campo | Descripción |
|---|---|
| ID | RF-24 |
| Nombre del requerimiento | Consultar información pública del torneo |
| Descripción | El sistema debe permitir a cualquier usuario autenticado consultar la información pública del torneo: reglamento, fechas, equipos participantes y calendario de partidos. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, debe existir al menos un torneo registrado en la plataforma. |
| Actor | Usuario autenticado |
| Flujo principal | 1. El usuario accede al módulo de torneos. <br> 2. Selecciona un torneo. <br> 3. El sistema consulta la información pública disponible. <br> 4. El sistema muestra reglamento, fechas, equipos participantes y calendario. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el usuario pueda visualizar la información pública del torneo seleccionado. |

---

## 3.25 Requerimiento Funcional 25

| Campo | Descripción |
|---|---|
| ID | RF-25 |
| Nombre del requerimiento | Inscribir equipo en torneo |
| Descripción | El sistema debe permitir al capitán inscribir su equipo en un torneo activo subiendo el comprobante de pago. La inscripción inicia en estado **Pendiente**. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el capitán debe estar autenticado, el torneo debe estar activo y el equipo debe cumplir con las condiciones mínimas de inscripción. |
| Actor | Capitán |
| Flujo principal | 1. El capitán accede al torneo activo. <br> 2. Selecciona la opción de inscribir equipo. <br> 3. Sube el comprobante de pago. <br> 4. El sistema valida el archivo y las condiciones del equipo. <br> 5. El sistema registra la inscripción en estado Pendiente. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el equipo quede inscrito en el torneo con estado Pendiente. |

## 3.26 Requerimiento Funcional 26

| Campo | Descripción |
|---|---|
| ID | RF-26 |
| Nombre del requerimiento | Consultar comprobantes pendientes |
| Descripción | El sistema debe permitir al organizador consultar una bandeja con los comprobantes de pago pendientes de revisión. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el organizador debe estar autenticado y deben existir inscripciones con comprobantes cargados. |
| Actor | Organizador |
| Flujo principal | 1. El organizador accede al módulo de inscripciones. <br> 2. Selecciona la bandeja de comprobantes pendientes. <br> 3. El sistema consulta las inscripciones en estado Pendiente o En Revisión. <br> 4. El sistema muestra la lista de comprobantes disponibles para revisión. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el organizador visualice los comprobantes de pago pendientes de revisión. |

---

## 3.27 Requerimiento Funcional 27

| Campo | Descripción |
|---|---|
| ID | RF-27 |
| Nombre del requerimiento | Gestionar estado de inscripción |
| Descripción | El sistema debe permitir al organizador cambiar el estado de una inscripción: **Pendiente → En Revisión → Aprobado / Rechazado**. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el organizador debe estar autenticado y la inscripción debe existir en el sistema. |
| Actor | Organizador |
| Flujo principal | 1. El organizador selecciona una inscripción. <br> 2. Revisa el comprobante de pago. <br> 3. Selecciona el nuevo estado de la inscripción. <br> 4. El sistema valida la transición. <br> 5. El sistema actualiza el estado de la inscripción. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que la inscripción quede actualizada con el nuevo estado definido. |

---

## 3.28 Requerimiento Funcional 28

| Campo | Descripción |
|---|---|
| ID | RF-28 |
| Nombre del requerimiento | Auditar cambios de estado de inscripción |
| Descripción | El sistema debe registrar en el log de auditoría cada cambio de estado de una inscripción, con marca de tiempo y el usuario que realizó la acción. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, debe existir una modificación de estado sobre una inscripción. |
| Actor | Sistema |
| Flujo principal | 1. El organizador cambia el estado de una inscripción. <br> 2. El sistema identifica la acción realizada. <br> 3. El sistema registra el estado anterior, el nuevo estado, la fecha y el usuario responsable. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el cambio de estado quede registrado en el log de auditoría. |

---

## 3.29 Requerimiento Funcional 29

| Campo | Descripción |
|---|---|
| ID | RF-29 |
| Nombre del requerimiento | Restringir participación a equipos aprobados |
| Descripción | El sistema debe permitir participar en el torneo únicamente a los equipos con inscripción en estado **Aprobado**. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, deben existir equipos inscritos en el torneo. |
| Actor | Sistema |
| Flujo principal | 1. El sistema consulta los equipos inscritos. <br> 2. Verifica el estado de cada inscripción. <br> 3. Solo habilita la participación de los equipos con estado Aprobado. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que solo los equipos aprobados puedan participar oficialmente en el torneo. |

---

## 3.30 Requerimiento Funcional 30

| Campo | Descripción |
|---|---|
| ID | RF-30 |
| Nombre del requerimiento | Generar partidos automáticamente |
| Descripción | El sistema debe generar automáticamente los partidos de la fase de grupos al iniciar el torneo. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el torneo debe pasar a estado **En Progreso** y existir equipos aprobados suficientes. |
| Actor | Sistema |
| Flujo principal | 1. El organizador inicia el torneo. <br> 2. El sistema identifica los equipos aprobados. <br> 3. El sistema genera automáticamente los enfrentamientos de la fase de grupos. <br> 4. El sistema registra los partidos en el calendario. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el torneo tenga sus partidos de fase de grupos programados automáticamente. |

---

## 3.31 Requerimiento Funcional 31

| Campo | Descripción |
|---|---|
| ID | RF-31 |
| Nombre del requerimiento | Asignar árbitro a partido |
| Descripción | El sistema debe permitir al organizador asignar un árbitro a cada partido. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el organizador debe estar autenticado, el partido debe existir y el árbitro debe estar registrado en el sistema. |
| Actor | Organizador |
| Flujo principal | 1. El organizador accede al listado de partidos. <br> 2. Selecciona un partido. <br> 3. Elige un árbitro disponible. <br> 4. El sistema asigna el árbitro al partido. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el partido quede asociado a un árbitro. |

---

## 3.32 Requerimiento Funcional 32

| Campo | Descripción |
|---|---|
| ID | RF-32 |
| Nombre del requerimiento | Consultar partidos asignados al árbitro |
| Descripción | El sistema debe permitir al árbitro consultar los detalles de los partidos que tiene asignados: fecha, hora, cancha y equipos. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el árbitro debe estar autenticado y tener partidos asignados. |
| Actor | Árbitro |
| Flujo principal | 1. El árbitro accede a su panel de partidos. <br> 2. El sistema consulta los partidos asignados. <br> 3. El sistema muestra fecha, hora, cancha y equipos de cada partido. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el árbitro visualice correctamente los partidos que debe dirigir. |

---

## 3.33 Requerimiento Funcional 33

| Campo | Descripción |
|---|---|
| ID | RF-33 |
| Nombre del requerimiento | Registrar resultado del partido |
| Descripción | El sistema debe permitir al organizador registrar el marcador, goleadores y tarjetas amarillas y rojas de un partido. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el organizador debe estar autenticado y el partido debe existir en el sistema. |
| Actor | Organizador |
| Flujo principal | 1. El organizador selecciona un partido. <br> 2. Ingresa marcador, goleadores y tarjetas. <br> 3. El sistema valida la información registrada. <br> 4. El sistema guarda el resultado oficial del partido. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el partido quede con su resultado registrado oficialmente. |

---

## 3.34 Requerimiento Funcional 34

| Campo | Descripción |
|---|---|
| ID | RF-34 |
| Nombre del requerimiento | Consultar alineaciones de partido |
| Descripción | El sistema debe permitir a cualquier usuario consultar las alineaciones de los equipos participantes en un partido. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el partido debe existir y las alineaciones deben haber sido registradas. |
| Actor | Usuario |
| Flujo principal | 1. El usuario accede al detalle de un partido. <br> 2. El sistema consulta las alineaciones registradas de ambos equipos. <br> 3. El sistema muestra titulares y reservas. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el usuario visualice las alineaciones de los equipos del partido. |

---

## 3.35 Requerimiento Funcional 35

| Campo | Descripción |
|---|---|
| ID | RF-35 |
| Nombre del requerimiento | Actualizar tabla de posiciones |
| Descripción | El sistema debe calcular y actualizar automáticamente la tabla de posiciones al registrar el resultado de un partido, mostrando partidos jugados, ganados, empatados, perdidos, goles a favor, goles en contra, diferencia de gol y puntos. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, debe existir al menos un resultado de partido registrado en el torneo. |
| Actor | Sistema |
| Flujo principal | 1. Se registra el resultado de un partido. <br> 2. El sistema recalcula estadísticas de cada equipo involucrado. <br> 3. El sistema actualiza la tabla de posiciones del torneo. <br> 4. El sistema muestra la tabla actualizada. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que la tabla de posiciones quede actualizada automáticamente con los datos correctos. |

---

## 3.36 Requerimiento Funcional 36

| Campo | Descripción |
|---|---|
| ID | RF-36 |
| Nombre del requerimiento | Generar llaves eliminatorias |
| Descripción | El sistema debe generar automáticamente las llaves eliminatorias, como cuartos de final, semifinal y final, al activar la fase eliminatoria del torneo. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el torneo debe haber definido los equipos clasificados a la fase eliminatoria. |
| Actor | Sistema |
| Flujo principal | 1. El organizador activa la fase eliminatoria. <br> 2. El sistema consulta la clasificación del torneo. <br> 3. El sistema genera automáticamente las llaves correspondientes. <br> 4. El sistema publica las llaves del torneo. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el torneo quede con las llaves eliminatorias generadas y visibles. |

---

## 3.37 Requerimiento Funcional 37

| Campo | Descripción |
|---|---|
| ID | RF-37 |
| Nombre del requerimiento | Consultar estadísticas del torneo |
| Descripción | El sistema debe permitir consultar las estadísticas del torneo, incluyendo máximos goleadores, historial de partidos y resultados por equipo. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, deben existir partidos jugados y resultados registrados. |
| Actor | Usuario |
| Flujo principal | 1. El usuario accede al módulo de estadísticas. <br> 2. Selecciona el tipo de estadística que desea consultar. <br> 3. El sistema consulta la información histórica del torneo. <br> 4. El sistema muestra los datos solicitados. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el usuario visualice correctamente las estadísticas del torneo. |

---

## 3.38 Requerimiento Funcional 38

| Campo | Descripción |
|---|---|
| ID | RF-38 |
| Nombre del requerimiento | Consultar log de auditoría |
| Descripción | El sistema debe permitir al administrador consultar el log de auditoría con todas las acciones registradas. |
| Precondiciones | Para que el sistema cumpla con este requerimiento, el administrador debe estar autenticado y deben existir registros de auditoría almacenados. |
| Actor | Administrador |
| Flujo principal | 1. El administrador accede al módulo de auditoría. <br> 2. El sistema consulta los registros almacenados. <br> 3. El sistema muestra el listado de acciones registradas con sus detalles. |
| Diagrama de caso de uso | Pendiente de anexar imagen y link del diagrama correspondiente. |
| Poscondiciones | Se espera como resultado que el administrador pueda revisar la trazabilidad de acciones del sistema. |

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

## 📊 5. Diagramas
 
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