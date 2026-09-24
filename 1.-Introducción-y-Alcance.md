# 1. INTRODUCCIÓN

## 1.1 Propósito
El propósito de este documento SRS es proveer una descripción detallada, técnica y funcional del Sistema de Gestión de Citas Médicas. Va dirigido a:
* **Desarrolladores y Arquitectos:** Para guiar la implementación del backend en Java 21 con Spring Boot, el frontend en React con TypeScript, y la separación de responsabilidades mediante Spring AOP.
* **Equipo de QA:** Para definir los criterios de aceptación que validarán las pruebas unitarias y de integración (JUnit 5 y Mockito).
* **Stakeholders:** Para alinear expectativas sobre las capacidades entregables.

## 1.2 Alcance del Sistema
El software centralizará el agendamiento clínico integrando un **Asistente Inteligente (IA)** que procesará lenguaje natural para realizar un *triage* operativo, sugiriendo la especialidad adecuada y facilitando la búsqueda de horarios. Aplicará **Programación Orientada a Aspectos (AOP)** para controlar auditoría y logs de forma invisible a la lógica de negocio.
*El sistema no emitirá diagnósticos, no procesará pagos ni almacenará historias clínicas complejas (EHR).*

## 1.3 Definiciones, Acrónimos y Abreviaturas
* **SRS:** Software Requirements Specification.
* **AOP (Aspect-Oriented Programming):** Paradigma para separar funcionalidades transversales (como logs y seguridad).
* **Triage Operativo:** Evaluación inicial por IA de síntomas en texto para derivar al paciente.
* **JWT:** JSON Web Token (Autenticación).
* **SPA:** Single Page Application (React).

## 1.4 Referencias
* Estándar Internacional ISO/IEC/IEEE 29148:2018.
* Documentación de Spring Framework, Spring Boot y Spring AOP.

# 2. DESCRIPCIÓN GENERAL Y GESTIÓN DEL ALCANCE

## 2.1 Perspectiva del Producto
El software es independiente y construido bajo arquitectura monolítica modular. Persiste datos en un contenedor de PostgreSQL (Docker) y se conecta vía APIs RESTful con un modelo de lenguaje (LLM) externo.

## 2.2 DENTRO DEL ALCANCE (Requisitos Comprometidos)
* **Seguridad:** Autenticación y roles con Spring Security y JWT.
* **Asistente IA:** Chatbot para sugerir especialidades y extraer horarios.
* **Citas:** Interfaz CRUD completa para disponibilidad y reservas.
* **Capa AOP:** Auditoría, logging, rendimiento y captura de excepciones.
* **Buscador:** Filtros dinámicos con Spring Data JPA.

## 2.3 FUERA DEL ALCANCE (Exclusiones)
* **Clínico:** La IA está restringida de emitir diagnósticos o recetas.
* **Pagos:** No incluye pasarelas de pago ni EPS.
* **Historias Clínicas:** No almacena radiografías ni laboratorios.
* **Migración:** No se importan registros heredados de la clínica.

## 2.4 Características de los Usuarios
* **Administrador:** Acceso total, gestión maestra y monitoreo exclusivo de auditorías (AOP).
* **Paciente:** Autogestión web (SPA) restringida a su información y reservas.
* **Médico:** Perfil simplificado de solo lectura para su agenda.

## 2.5 Restricciones
* **Stack:** Obligatorio Java 21 LTS, Spring Boot, React y TypeScript.
* **Dependencia:** El NLP requiere disponibilidad de la API de IA externa.