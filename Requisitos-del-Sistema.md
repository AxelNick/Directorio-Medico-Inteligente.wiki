# 3. REQUISITOS ESPECÍFICOS DEL SISTEMA

## 3.1 Requisitos Funcionales (RF)

| Código | Nombre | Descripción |
| :--- | :--- | :--- |
| **RF-001** | Registro de pacientes | Permite registrar mediante nombres, DNI, correo y contraseña. Valida campos obligatorios y evita duplicados. |
| **RF-002** | Autenticación | Permite iniciar sesión mediante correo/contraseña generando un token JWT. |
| **RF-003** | Control de roles | Restringe funcionalidades según el tipo (Paciente, Médico, Admin). |
| **RF-004** | Gestión de perfiles | Consulta y actualización de información validada según permisos. |
| **RF-005** | Gestión médica | El Admin podrá registrar y habilitar especialidades médicas. |
| **RF-006** | Búsqueda de horarios | Filtros dinámicos por especialidad, médico, fecha y rango. |
| **RF-009** | Reserva de citas | Verifica disponibilidad, registra la reserva y actualiza el estado evitando duplicidades. |
| **RF-010** | Consulta de citas | Visualización de citas propias según el rol. |
| **RF-011** | Cancelación | Cancelación de citas según políticas de la clínica. |
| **RF-012** | Asistente Inteligente | IA administrativa que sugiere especialidades. No emite diagnósticos ni recetas. |
| **RF-013** | Detección urgente | Si el bot detecta emergencia, recomienda atención urgente sin reemplazar el triage humano. |

## 3.2 Requisitos No Funcionales (RNF)

| Código | Nombre | Descripción Técnica |
| :--- | :--- | :--- |
| **RNF-01** | Rendimiento | Tiempo de respuesta máximo de 2.0 segundos para la mayoría de consultas. |
| **RNF-02** | Seguridad | Contraseñas con hash seguro, tokens JWT con expiración y protocolo HTTPS. |
| **RNF-03** | Protección | Datos sensibles ocultos en mensajes de error o logs técnicos. |
| **RNF-04** | Usabilidad | Interfaz SPA (React) clara e intuitiva con validaciones frontend. |
| **RNF-06** | Confiabilidad | Consistencia transaccional de datos en bases PostgreSQL. |
| **RNF-07** | Observabilidad | Trazabilidad con Spring AOP para registrar errores y rendimiento de servicios externos. |

# 4. REQUISITOS DE INTERFACES EXTERNAS

## 4.1 Interfaz de Usuario (UI)
Desarrollada como Single Page Application (SPA) usando **React y TypeScript**. El diseño implementará componentes responsivos orientados a la claridad y accesibilidad del paciente mediante **Tailwind CSS**.

## 4.2 Interfaz de Hardware e Infraestructura
El entorno de despliegue principal se manejará mediante **Docker Compose**. El backend requerirá servidores con soporte para la máquina virtual de Java 21. Del lado del cliente, solo se requiere un navegador web moderno (Chrome, Firefox, Safari).

## 4.3 Interfaz de Software e Integraciones
* **APIs Internas:** Comunicación Frontend-Backend basada en endpoints RESTful.
* **Persistencia:** Mapeo ORM mediante Spring Data JPA e Hibernate.
* **Integración IA:** Peticiones HTTP a la API RESTful de Inteligencia Artificial (ej. OpenAI/Gemini) procesando objetos JSON.