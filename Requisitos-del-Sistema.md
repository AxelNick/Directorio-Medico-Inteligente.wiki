# 3. REQUISITOS ESPECÍFICOS DEL SISTEMA

Esta sección describe detalladamente las funciones que debe proporcionar el Directorio Médico Inteligente, las condiciones bajo las cuales debe operar y los criterios que permitirán verificar el cumplimiento de los requisitos.

## 3.1 Requisitos Funcionales (RF)

### Rol: Paciente

| Código | Nombre del Requisito | Descripción Corta |
| :--- | :--- | :--- |
| **RF-PAC-001** | Triage Operativo por IA | El paciente podrá ingresar una consulta en texto libre describiendo sus malestares o síntomas en el widget de chat. El backend procesará la solicitud enviándola a la API REST del LLM externo y retornará la especialidad médica sugerida junto con una breve explicación. |
| **RF-PAC-02** | Detección y Alerta de Emergencias Médicas | Si la consulta del paciente contiene palabras clave relativas a situaciones de urgencia vital (ej. dolor torácico agudo, pérdida de conciencia), el sistema suspenderá la recomendación ordinaria y desplegará una alerta visual roja de atención médica urgente inmediata. |
| **RF-PAC-03** | Buscador Avanzado de Directorio con Filtros Combinados | El paciente podrá buscar especialistas en el directorio utilizando filtros por nombre, especialidad médica, ubicación/centro de atención o número de colegiatura. |
| **RF-PAC-04** | Visualización de Perfil y Carta de Presentación del Médico | El paciente podrá acceder a la ficha técnica completa de cada médico, visualizando su foto, biografía, colegiatura verificada, especialidades y direcciones de sus centros de atención. |
| **RF-PAC-05** | Fallback Manual ante Indisponibilidad de IA | En caso de timeout, latencia elevada o caída de la API del LLM externo, el sistema aislará el fallo sin colapsar la SPA y derivará automáticamente al paciente al motor de búsqueda manual por filtros. |
| **RF-PAC-06** | Calificación y Reseña de Médicos | El paciente podrá registrar una valoración numérica (de 1 a 5 estrellas) y redactar una reseña o comentario opcional sobre su experiencia de atención con el especialista. *Criterio de Aceptación: Solo se permite una calificación por paciente hacia el mismo médico.* |
| **RF-PAC-07** | Filtro de Búsqueda por Calificación Mínima | En el motor de búsqueda del directorio, el paciente podrá aplicar un filtro adicional para mostrar únicamente médicos con un promedio de valoración superior a un umbral seleccionado (ej. 4 estrellas o más). |

### Rol: Médico

| Código | Nombre del Requisito | Descripción Corta |
| :--- | :--- | :--- |
| **RF-MED-01** | Registro y Autenticación con JWT | El médico podrá registrarse en la plataforma ingresando sus datos personales y credenciales. Al iniciar sesión exitosamente, el backend emitirá un token JWT con el rol `ROLE_MEDICO`. |
| **RF-MED-02** | Gestión de Carta de Presentación | El médico podrá crear, consultar y actualizar su carta de presentación profesional, incluyendo biografía, años de experiencia, fotografía de perfil y datos de contacto públicos. |
| **RF-MED-03** | Registro de Colegiatura Médica | El médico debe ingresar obligatoriamente su número de colegiatura médica profesional durante el registro o actualización de perfil para su posterior verificación. |
| **RF-MED-04** | Gestión de Centros y Ubicaciones de Atención | El médico podrá agregar, editar o eliminar múltiples direcciones físicas (clínicas, consultorios o centros de atención) asociadas a su perfil profesional. |
| **RF-MED-05** | Asignación de Especialidades Médicas | El médico podrá seleccionar de la lista oficial de la plataforma las especialidades en las que está acreditado para ejercer. |
| **RF-MED-06** | Panel de Feedback y Reputación Profesional | El médico podrá acceder desde su panel de autogestión a un resumen estadístico de sus calificaciones recibidas (promedio global, número total de opiniones) y consultar los comentarios dejados por sus pacientes. |

### Rol: Administrador

| Código | Nombre del Requisito | Descripción Corta |
| :--- | :--- | :--- |
| **RF-ADM-01** | Autenticación con Privilegios | El administrador accederá mediante credenciales protegidas con Spring Security y token JWT con rol de administración. |
| **RF-ADM-02** | Moderación y Verificación de Perfiles Médicos | El administrador contará con un panel para revisar perfiles médicos recién creados, comprobar la veracidad de la colegiatura y aprobar, suspender o deshabilitar la visibilidad del médico en el directorio público. |
| **RF-ADM-03** | Gestor del Catálogo de Especialidades | El administrador podrá crear, editar o deshabilitar especialidades médicas en el sistema. Se restringirá la eliminación si existen perfiles de médicos activos vinculados. |
| **RF-ADM-04** | Visualización de Registros de Auditoría | El administrador podrá consultar el historial de auditoría capturado automáticamente por los aspectos de Spring AOP (quién modificó un perfil, qué campo cambió, fecha y hora del evento). |
| **RF-ADM-05** | Control de Estado de Cuentas de Usuario | El administrador podrá habilitar o bloquear el acceso de cualquier usuario (paciente o médico) ante incumplimiento de términos o actividad sospechosa. |
| **RF-ADM-06** | Moderación y Control de Reseñas | El administrador tendrá la facultad de revisar, ocultar o eliminar comentarios que contengan lenguaje inapropiado, difamatorio o spam, manteniendo la calidad y el respeto en la plataforma. |


## 3.4 Requisitos No Funcionales (RNF)

| Código | Nombre del Requisito | Descripción Corta |
| :--- | :--- | :--- |
| **RNF-001** | Rendimiento | El sistema deberá responder en los siguientes tiempos, bajo una carga previamente definida: máximo 2 segundos para la mayoría de las consultas. |
| **RNF-002** | Seguridad | El sistema deberá utilizar contraseñas protegidas mediante hash, tokens con expiración, HTTPS y control de acceso por roles. |
| **RNF-003** | Protección de datos | Los usuarios solo podrán acceder a la información autorizada. Los datos sensibles no deberán exponerse en mensajes de error ni registros técnicos. |
| **RNF-004** | Usabilidad | La interfaz deberá ser clara, intuitiva y consistente, con mensajes comprensibles y validaciones adecuadas. |
| **RNF-006** | Confiabilidad | El sistema deberá garantizar la consistencia de los datos durante las reservas, reprogramaciones y cancelaciones, evitando duplicidades y operaciones incompletas. |
| **RNF-007** | Observabilidad | El sistema deberá registrar información suficiente para identificar errores, operaciones fallidas, componentes involucrados y posibles problemas con servicios externos. |


# 4. REQUISITOS DE INTERFACES EXTERNAS

## 4.1 Interfaz de Usuario (UI)
Desarrollada como Single Page Application (SPA) usando React y TypeScript. El diseño implementará componentes responsivos orientados a la claridad y accesibilidad del paciente mediante Tailwind CSS.

## 4.2 Interfaz de Hardware e Infraestructura
El entorno de despliegue principal se manejará mediante Docker Compose. El backend requerirá servidores con soporte para la máquina virtual de Java 21. Del lado del cliente, solo se requiere un navegador web moderno (Chrome, Firefox, Safari).

## 4.3 Interfaz de Software e Integraciones
- **APIs Internas:** Comunicación Frontend-Backend basada en endpoints RESTful.
- **Persistencia:** Mapeo ORM mediante Spring Data JPA e Hibernate.
- **Integración IA:** Peticiones HTTP a la API RESTful de Inteligencia Artificial (ej. OpenAI/Gemini) procesando objetos JSON.

## Corte de implementación del Integrante 1 (26/11/2026)

Este corte corresponde al código `106483311b5f8a629a18fbde516f0eea07ba7a76` y añade criterios verificables a la especificación.

| Requisitos | Criterio verificado |
| --- | --- |
| RF-MED-01, RF-MED-02 y RF-MED-03 | El registro y la edición recogen nombres y apellidos. El titular de una cuenta antigua completa ambos datos en su sesión y conserva el ID, las relaciones y su estado de CMP. El navegador puede cargar JPG, PNG y WebP de hasta 1 MiB. |
| RF-PAC-03 y RF-PAC-04 | La búsqueda combina nombre, especialidad, ciudad, CMP y reputación, con orden, total y paginación ejecutados en PostgreSQL. El directorio solo presenta perfiles aprobados con CMP verificada e identidad completa. La ficha excluye datos de la cuenta. |
| RF-PAC-001, RF-PAC-02 y RF-PAC-05 | La alerta local se evalúa antes del proveedor. La API solo devuelve una especialidad activa o el camino de búsqueda manual. El ensayo de extremo a extremo usa un proveedor simulado. El adaptador externo se verifica con servidor HTTP de prueba. |
| RF-PAC-06, RF-PAC-07 y RF-MED-06 | Solo crea reseñas el paciente autenticado. Dos solicitudes simultáneas del mismo paciente hacia el mismo médico generan 201, 409 y una sola fila. El promedio y el filtro mínimo usan reseñas visibles. La ficha y la reputación reflejan la moderación confirmada. |

El criterio de búsqueda de menos de dos segundos se observó en Docker local con 30 solicitudes y 1.000 coincidencias ficticias. El máximo fue 171,5 ms. El informe, los scripts reproducibles, la arquitectura y el guion de sustentación se encuentran en `docs/qa/` del repositorio de aplicación.
