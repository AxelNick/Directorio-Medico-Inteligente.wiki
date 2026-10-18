# 1. INTRODUCCIÓN

## 1.1 Propósito
El propósito de este documento SRS es proveer una descripción detallada, funcional y arquitectónica del "Directorio Médico Inteligente", estableciendo la única fuente de verdad para el ciclo de vida del desarrollo. Este documento va dirigido a:
- **Desarrolladores y Arquitectos de Software:** Para comprender los módulos a construir, el flujo de datos y la obligación de separar responsabilidades transversales utilizando Programación Orientada a Aspectos (AOP).
- **Equipo de QA (Aseguramiento de Calidad):** Para establecer el marco de referencia sobre el cual se diseñarán los casos de prueba y los criterios de aceptación de cada módulo.
- **Stakeholders y Docentes:** Para alinear expectativas comerciales y académicas respecto a las capacidades reales que serán entregadas al finalizar el proyecto, comprendiendo el pivote hacia un modelo de directorio interactivo.

## 1.2 Alcance del Sistema
El software a desarrollar es un Directorio Médico Inteligente. A nivel macro, el sistema es una plataforma digital diseñada para conectar a pacientes con especialistas médicos de forma eficiente. Su núcleo innovador radica en la integración de un Asistente Inteligente (IA) capaz de procesar el lenguaje natural del paciente para realizar un triage operativo (sugerir la especialidad correcta según los síntomas) y filtrar automáticamente el directorio. Asimismo, el sistema empodera a los profesionales de la salud brindándoles herramientas de autogestión para publicar sus perfiles y centros de atención. El sistema no es un gestor de reservas; no administrará calendarios ni bloqueará horarios. Los beneficios principales esperados son: democratizar el acceso a la información médica, reducir la fricción del paciente al buscar especialistas, y entregar un producto de software con un código backend altamente mantenible y auditable.

## 1.3 Definiciones, Acrónimos y Abreviaturas
- **SRS:** Software Requirements Specification (Especificación de Requisitos de Software).
- **AOP (Aspect-Oriented Programming):** Programación Orientada a Aspectos. Paradigma de ingeniería de software que permite aislar funcionalidades transversales (como la auditoría o la seguridad) de la lógica de negocio principal.
- **Triage Operativo:** Evaluación inicial e informatizada de los síntomas descritos en texto libre por el usuario, con el único fin de derivarlo a la especialidad médica pertinente.
- **LLM (Large Language Model):** Modelo de lenguaje de inteligencia artificial externo utilizado para interpretar las consultas de los pacientes.

## 1.4 Referencias
- Estándar Internacional ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering.
- Estándar IEEE 830-1998 - IEEE Recommended Practice for Software Requirements Specifications.
- Documentación Oficial de Spring Framework (Core & AOP).


# 2. DESCRIPCIÓN GENERAL Y GESTIÓN DEL ALCANCE

## 2.1 Perspectiva del Producto
El software se concibe como un producto independiente y autocontenido, estructurado bajo una arquitectura monolítica modular. Aunque su despliegue será autónomo, no operará de forma aislada, ya que depende de una integración externa crítica: la conexión en tiempo real con una API de Inteligencia Artificial de terceros para dar vida al Asistente de búsqueda, actuando como un puente entre el procesamiento de lenguaje natural y la base de datos interna del directorio.

## 2.2 Lista de Elementos DENTRO DEL ALCANCE (Requisitos Comprometidos)
La siguiente lista resume las capacidades y módulos principales que formarán parte entregable del sistema:
- **Módulo de Seguridad y Autenticación:** Sistema de registro y control de acceso segmentado por roles, garantizando la protección de los perfiles mediante tokens de seguridad.
- **Módulo de Autogestión Médica:** Interfaz dedicada para que los especialistas creen y administren de forma autónoma su carta de presentación, colegiatura, especialidades y direcciones de atención.
- **Asistente Inteligente (IA):** Chatbot integrado diseñado exclusivamente para interpretar malestares y sugerir especialidades médicas.
- **Motor de Búsqueda de Directorio:** Funcionalidad central de exploración y filtrado avanzado para que los pacientes ubiquen a los médicos según múltiples criterios.
- **Capa Transversal de Auditoría (AOP):** Implementación técnica profunda para el registro silencioso de logs, monitoreo y auditoría de modificaciones de perfiles.

## 2.3 Lista de Elementos FUERA DEL ALCANCE (Exclusiones / No Requisitos)
Para mitigar riesgos, evitar el "Scope Creep" (corrupción del alcance) y gestionar expectativas, los siguientes elementos quedan expresamente excluidos de este ciclo de desarrollo:
- **Gestión de Citas y Agendas:** El sistema no actuará como motor de reservas. No manejará calendarios, turnos, ni notificaciones de recordatorio de citas.
- **Responsabilidad y Diagnóstico Clínico:** El Asistente Inteligente está bloqueado por diseño para emitir diagnósticos médicos, sugerir tratamientos o recetar fármacos.
- **Procesamiento Financiero:** No se incluye la integración con pasarelas de pago, emisión de comprobantes electrónicos ni validación de seguros médicos (EPS).
- **Almacenamiento de Historias Clínicas (EHR):** El sistema no almacenará, ni procesará expedientes médicos de pacientes, resultados de laboratorio, ni imágenes radiológicas.
- **Migración de Datos Legacy:** No se realizará importación masiva de bases de datos antiguas o archivos de hojas de cálculo de clínicas externas.

## 2.4 Características de los Usuarios
- **Médico (Autogestión Activa):** Usuario generador de contenido. Requiere acceso para crear su perfil, verificar su identidad profesional y mantener actualizada su información de contacto y ubicaciones de atención.
- **Paciente (Buscador):** Usuario explorador. Accede al sistema con el objetivo único de interactuar con el asistente IA y utilizar el motor de búsqueda para encontrar al especialista que necesita. No requiere herramientas de gestión complejas.
- **Administrador (Moderador/Auditor):** Usuario con privilegios máximos en el backend. Su rol es validar la veracidad de los perfiles médicos creados y acceder a los registros técnicos (logs de auditoría) para garantizar la seguridad de la plataforma.

## 2.5 Restricciones y Suposiciones
- **Restricciones Tecnológicas:** El desarrollo se encuentra estrictamente limitado al uso de Java 21 y el framework Spring Boot para el backend, garantizando el uso de AOP. El frontend debe ser desarrollado como una Single Page Application (SPA).
- **Dependencia Operativa:** La capacidad de "triage operativo" está supeditada a la disponibilidad, latencia y políticas de uso de la API del modelo de lenguaje (LLM) de terceros.
- **Suposición de Continuidad Operativa (Fallback):** Se asume que, en caso de una caída crítica del servicio externo de IA, el sistema no colapsará; en su lugar, aislará el fallo y mantendrá operativo el buscador de directorio manual para no interrumpir el flujo del paciente.