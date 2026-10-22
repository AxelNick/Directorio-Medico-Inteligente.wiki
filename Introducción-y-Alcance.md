# 1. INTRODUCCIÓN

## 1.1 Propósito
El propósito de este documento SRS es proveer una descripción detallada, funcional y arquitectónica del "Directorio Médico Inteligente", estableciendo la única fuente de verdad para el ciclo de vida del desarrollo. Este documento va dirigido a:
- **Desarrolladores y Arquitectos de Software:** Para comprender los módulos a construir, el flujo de datos y la obligación de separar responsabilidades transversales utilizando Programación Orientada a Aspectos (AOP).
- **Equipo de QA (Aseguramiento de Calidad):** Para establecer el marco de referencia sobre el cual se diseñarán los casos de prueba y los criterios de aceptación de cada módulo.
- **Stakeholders y Docentes:** Para alinear expectativas comerciales y académicas respecto a las capacidades reales que serán entregadas al finalizar el proyecto, comprendiendo el pivote hacia un modelo de directorio interactivo.

## 1.2 Alcance del Sistema
El software a desarrollar es un Directorio Médico Inteligente. A nivel macro, el sistema es una plataforma digital diseñada para conectar a pacientes con especialistas médicos de forma eficiente y centralizar la información de salud del usuario. Su núcleo innovador radica en dos pilares: primero, la integración de un Asistente Inteligente (IA) capaz de procesar el lenguaje natural del paciente para realizar un triage operativo y filtrar automáticamente el directorio; segundo, el empoderamiento del paciente al otorgarle la propiedad y control absoluto de su Historial Clínico Personal, permitiéndole gestionarlo y compartirlo de forma segura con los médicos de la plataforma. Asimismo, el sistema brinda a los profesionales herramientas de autogestión para publicar sus perfiles. El sistema no es un gestor de reservas. Los beneficios principales son: democratizar el acceso a la información médica, otorgar soberanía de datos de salud al paciente, reducir la fricción en la búsqueda de especialistas, y entregar un producto con un código backend altamente mantenible.

## 1.3 Definiciones, Acrónimos y Abreviaturas
- **SRS:** Software Requirements Specification (Especificación de Requisitos de Software).
- **AOP (Aspect-Oriented Programming):** Programación Orientada a Aspectos. Paradigma de ingeniería que permite aislar funcionalidades transversales (como la auditoría o la seguridad).
- **Triage Operativo:** Evaluación inicial de los síntomas descritos por el usuario, con el único fin de derivarlo a la especialidad médica pertinente.
- **LLM (Large Language Model):** Modelo de lenguaje de inteligencia artificial externo utilizado para interpretar las consultas.
- **PHR (Personal Health Record):** Historial de Salud Personal. Registro de datos de salud donde el paciente es el único dueño, administrador y responsable de la información, decidiendo con quién la comparte.

## 1.4 Referencias
- Estándar Internacional ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering.
- Estándar IEEE 830-1998 - IEEE Recommended Practice for Software Requirements Specifications.
- Documentación Oficial de Spring Framework (Core & AOP).


# 2. DESCRIPCIÓN GENERAL Y GESTIÓN DEL ALCANCE

## 2.1 Perspectiva del Producto
El software se concibe como un producto independiente estructurado bajo una arquitectura monolítica modular. Operará dependiendo de una integración externa crítica: la conexión en tiempo real con una API de Inteligencia Artificial para el Asistente de búsqueda, actuando como puente entre el lenguaje natural y la base de datos interna. Además, actuará como un repositorio seguro de documentos y antecedentes médicos controlados por el paciente.

## 2.2 Lista de Elementos DENTRO DEL ALCANCE (Requisitos Comprometidos)
La siguiente lista resume las capacidades principales que formarán parte entregable del sistema:
- **Módulo de Seguridad y Autenticación:** Sistema de registro y control de acceso segmentado por roles, protegiendo los perfiles y documentos médicos mediante tokens JWT.
- **Módulo de Historial Clínico Personal (PHR):** Funcionalidad que permite al paciente crear, actualizar, almacenar y ser dueño de su propio expediente médico. Incluye la capacidad de generar accesos o compartir temporalmente esta información con especialistas específicos del directorio.
- **Módulo de Autogestión Médica:** Interfaz para que los especialistas creen su carta de presentación, especialidades, y cuenten con una bandeja para visualizar los historiales clínicos compartidos por los pacientes.
- **Asistente Inteligente (IA):** Chatbot integrado diseñado exclusivamente para interpretar malestares y sugerir especialidades médicas.
- **Motor de Búsqueda de Directorio:** Funcionalidad central de exploración y filtrado avanzado para ubicar médicos.
- **Capa Transversal de Auditoría (AOP):** Implementación técnica para el registro silencioso de logs, monitoreo y auditoría de accesos a historias clínicas y modificaciones de perfiles.

## 2.3 Lista de Elementos FUERA DEL ALCANCE (Exclusiones / No Requisitos)
Para mitigar riesgos y evitar el "Scope Creep", los siguientes elements quedan excluidos:
- **Gestión de Citas y Agendas:** El sistema no actuará como motor de reservas ni manejará calendarios.
- **Interoperabilidad Hospitalaria (HIS/HL7):** El sistema no se conectará automáticamente con bases de datos de hospitales o clínicas externas para extraer historiales; la carga y actualización de los datos del historial clínico dependerá netamente del paciente.
- **Responsabilidad y Diagnóstico Clínico (IA):** El Asistente Inteligente está bloqueado por diseño para emitir diagnósticos médicos o recetar fármacos.
- **Procesamiento Financiero:** No se incluye integración con pasarelas de pago ni validación de seguros médicos.

## 2.4 Características de los Usuarios
- **Paciente (Buscador y Propietario de Datos):** Usuario que accede al sistema para interactuar con la IA, buscar especialistas y, de forma crítica, gestionar su historial médico personal. Tiene el poder absoluto de otorgar o revocar permisos de lectura de su historial a los médicos del directorio.
- **Médico (Autogestión Activa):** Usuario generador de contenido. Requiere acceso para crear su perfil profesional, mantener actualizada su información de contacto y visualizar los historiales clínicos que los pacientes decidan compartirle de forma segura.
- **Administrador (Moderador/Auditor):** Usuario con privilegios máximos en el backend. Su rol es validar la veracidad de los perfiles médicos creados y acceder a los logs de auditoría (AOP) para garantizar la seguridad de la plataforma y evitar el acceso no autorizado a datos sensibles.

## 2.5 Restricciones y Suposiciones
- **Restricciones Tecnológicas:** Desarrollo limitado al uso de Java 21 y Spring Boot para el backend, garantizando el uso de AOP. El frontend debe ser desarrollado como una SPA. El almacenamiento de documentos clínicos deberá contemplar restricciones de seguridad (encriptación).
- **Dependencia Operativa:** El "triage operativo" está supeditado a la disponibilidad de la API del modelo LLM de terceros.
- **Suposición de Continuidad Operativa (Fallback):** Se asume que, en caso de una caída del servicio externo de IA, el sistema aislará el fallo y mantendrá operativo el buscador de directorio manual y el acceso a los historiales clínicos.
