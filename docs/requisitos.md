# Requisitos del proyecto

## Requisitos funcionales (RF)

Los requisitos funcionales definen las funcionalidades que deberá proporcionar la plataforma AulaIT.

| ID | Descripción | Prioridad | Estado |
| --- | --- | --- | --- |
| RF-001 | Permitir el inicio de sesión de los usuarios. | Alta | Planificado |
| RF-002 | Gestionar usuarios, roles y permisos. | Alta | Planificado |
| RF-003 | Gestionar aulas y grupos de alumnos. | Alta | Planificado |
| RF-004 | Registrar y gestionar los ordenadores del centro. | Alta | Planificado |
| RF-005 | Monitorizar el estado y la conectividad de los equipos. | Alta | Planificado |
| RF-006 | Obtener información técnica mediante un agente de escritorio. | Alta | Planificado |
| RF-007 | Detectar y comunicar problemas técnicos automáticamente. | Alta | Planificado |
| RF-008 | Permitir comunicar incidencias informáticas. | Alta | Planificado |
| RF-009 | Gestionar el estado y la resolución de incidencias. | Alta | Planificado |
| RF-010 | Registrar la asistencia de forma semiautomática. | Alta | Planificado |
| RF-011 | Permitir al profesor confirmar y modificar la asistencia. | Alta | Planificado |
| RF-012 | Asignar ordenadores y puestos al alumnado. | Alta | Planificado |
| RF-013 | Registrar el uso de portátiles personales. | Alta | Planificado |
| RF-014 | Solicitar y autorizar préstamos o traslados de equipos. | Alta | Planificado |
| RF-015 | Enviar mensajes desde el panel del profesor a los equipos del aula. | Media | Planificado |
| RF-016 | Consultar estadísticas según los permisos del usuario. | Media | Planificado |
| RF-017 | Visualizar la distribución y el estado de los equipos del aula. | Media | Planificado |
| RF-018 | Gestionar y consultar el calendario de exámenes. | Baja | Opcional |
| RF-019 | Consultar horarios y cambios de aula. | Baja | Opcional |
| RF-020 | Publicar avisos y ausencias del profesorado. | Baja | Opcional |

## Clasificación de prioridades

- Alta: funcionalidades fundamentales del proyecto.
- Media: funcionalidades complementarias.
- Baja: ampliaciones que dependerán del tiempo disponible.

Los requisitos podrán modificarse durante el desarrollo del proyecto.

## Requisitos no funcionales (RNF)

| ID | Descripción | Prioridad | Estado |
| --- | --- | --- | --- |
| RNF-001 | Proteger las comunicaciones mediante HTTPS. | Alta | Planificado |
| RNF-002 | Almacenar las contraseñas mediante algoritmos de hash seguros. | Alta | Planificado |
| RNF-003 | Restringir el acceso a la información según los roles y permisos. | Alta | Planificado |
| RNF-004 | Realizar copias de seguridad automáticas diariamente. | Alta | Planificado |
| RNF-005 | Permitir la restauración de los datos ante fallos. | Alta | Planificado |
| RNF-006 | Disponer de una interfaz adaptable a ordenadores, móviles y tabletas. | Alta | Planificado |
| RNF-007 | Mantener un tiempo de respuesta inferior a 2 segundos en operaciones habituales bajo condiciones normales de prueba. | Media | Planificado |
| RNF-008 | Permitir la incorporación de nuevos módulos y funcionalidades. | Alta | Planificado |
| RNF-009 | Proteger la privacidad de los usuarios y respetar el RGPD. | Alta | Planificado |
| RNF-010 | Registrar las operaciones administrativas importantes. | Alta | Planificado |
| RNF-011 | Minimizar el consumo de recursos del agente de escritorio. | Media | Planificado |
| RNF-012 | Reiniciar automáticamente los servicios ante determinados fallos. | Alta | Planificado |
| RNF-013 | Facilitar la instalación y actualización mediante Docker Compose. | Alta | Planificado |
| RNF-014 | Disponer de una interfaz intuitiva y accesible. | Alta | Planificado |

## Requisitos del negocio (RN)

| ID | Descripción | Estado |
| --- | --- | --- |
| RN-001 | Reducir el tiempo dedicado al control de asistencia. | Planificado |
| RN-002 | Mejorar la gestión de los recursos informáticos del centro. | Planificado |
| RN-003 | Centralizar la comunicación de incidencias informáticas. | Planificado |
| RN-004 | Facilitar la comunicación entre profesorado y alumnado. | Planificado |
| RN-005 | Mejorar el seguimiento de los préstamos y traslados de equipos. | Planificado |
| RN-006 | Facilitar la toma de decisiones mediante estadísticas. | Planificado |
| RN-007 | Reducir el tiempo de detección y resolución de problemas técnicos. | Planificado |
| RN-008 | Reducir la dependencia de procedimientos manuales. | Planificado |
| RN-009 | Mantener un coste económico reducido mediante software libre y gratuito. | Planificado |
| RN-010 | Proteger la información personal de los usuarios del centro. | Planificado |
| RN-011 | Facilitar la organización y digitalización de las aulas informáticas. | Planificado |

## Requisitos específicos por módulos de ASIR

### ASGBD - Administración de Sistemas Gestores de Bases de Datos

- Instalación y configuración de MariaDB.
- Diseño del modelo entidad-relación.
- Creación de tablas, relaciones y consultas SQL.
- Administración de usuarios y permisos.
- Copias de seguridad y restauración de bases de datos.
- Optimización de consultas.

### ASO - Administración de Sistemas Operativos

- Instalación y administración de Debian.
- Administración de usuarios y permisos.
- Gestión de procesos y servicios.
- Automatización mediante scripts.
- Administración de contenedores Docker.
- Desarrollo e instalación del agente de escritorio.

### IAW - Implantación de Aplicaciones Web

- Desarrollo e implantación de AulaIT.
- Configuración del servidor web Nginx.
- Desarrollo de una API mediante FastAPI.
- Conexión de la aplicación con MariaDB.
- Gestión de sesiones y autenticación.
- Diseño de una interfaz web adaptable.

### Servicios de Red e Internet

- Configuración de la red del laboratorio.
- Configuración de servicios DNS.
- Administración remota mediante SSH.
- Configuración de HTTP y HTTPS.
- Comunicación entre los agentes y el servidor.
- Configuración del proxy inverso.

### Seguridad y Alta Disponibilidad

- Configuración del firewall.
- Cifrado de las comunicaciones.
- Control de acceso mediante roles.
- Monitorización de servicios y equipos.
- Automatización de copias de seguridad.
- Recuperación de servicios ante fallos.
- Registro y auditoría de operaciones.
- Protección de los datos personales.

## Matriz de trazabilidad de requisitos

La siguiente matriz relaciona los requisitos de AulaIT con los módulos profesionales del ciclo de ASIR.

| ID | Descripción | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RF-001 | Inicio de sesión | RF | ✓ | - | ✓ | - | ✓ | Planificado |
| RF-002 | Usuarios y permisos | RF | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| RF-003 | Gestión de aulas | RF | ✓ | - | ✓ | - | - | Planificado |
| RF-004 | Inventario de equipos | RF | ✓ | ✓ | ✓ | - | - | Planificado |
| RF-005 | Monitorización | RF | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
| RF-006 | Agente de escritorio | RF | - | ✓ | ✓ | ✓ | ✓ | Planificado |
| RF-007 | Diagnóstico automático | RF | ✓ | ✓ | - | ✓ | ✓ | Planificado |
| RF-008 | Comunicar incidencias | RF | ✓ | - | ✓ | - | - | Planificado |
| RF-009 | Resolver incidencias | RF | ✓ | ✓ | ✓ | - | - | Planificado |
| RF-010 | Registro de asistencia | RF | ✓ | - | ✓ | ✓ | ✓ | Planificado |
| RF-011 | Validar asistencia | RF | ✓ | - | ✓ | - | ✓ | Planificado |
| RF-012 | Asignación de puestos | RF | ✓ | - | ✓ | - | - | Planificado |
| RF-013 | Portátiles personales | RF | ✓ | - | ✓ | - | ✓ | Planificado |
| RF-014 | Préstamos y traslados | RF | ✓ | - | ✓ | - | ✓ | Planificado |
| RF-015 | Mensajería | RF | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
| RF-016 | Estadísticas | RF | ✓ | - | ✓ | - | ✓ | Planificado |
| RF-017 | Plano del aula | RF | ✓ | - | ✓ | - | - | Planificado |
| RF-018 | Exámenes | RF | ✓ | - | ✓ | - | - | Opcional |
| RF-019 | Horarios | RF | ✓ | - | ✓ | - | - | Opcional |
| RF-020 | Avisos del profesorado | RF | ✓ | - | ✓ | - | ✓ | Opcional |
| RNF-001 | HTTPS | RNF | - | - | ✓ | ✓ | ✓ | Planificado |
| RNF-002 | Hash de contraseñas | RNF | ✓ | - | ✓ | - | ✓ | Planificado |
| RNF-003 | Control de acceso | RNF | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| RNF-004 | Copias automáticas | RNF | ✓ | ✓ | - | - | ✓ | Planificado |
| RNF-005 | Restauración de datos | RNF | ✓ | ✓ | - | - | ✓ | Planificado |
| RNF-006 | Diseño adaptable | RNF | - | - | ✓ | - | - | Planificado |
| RNF-007 | Rendimiento | RNF | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| RNF-008 | Modularidad | RNF | - | ✓ | ✓ | - | - | Planificado |
| RNF-009 | Privacidad y RGPD | RNF | ✓ | - | ✓ | - | ✓ | Planificado |
| RNF-010 | Auditoría | RNF | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| RNF-011 | Consumo de recursos | RNF | - | ✓ | - | ✓ | - | Planificado |
| RNF-012 | Recuperación de servicios | RNF | - | ✓ | - | - | ✓ | Planificado |
| RNF-013 | Despliegue con Docker | RNF | - | ✓ | ✓ | ✓ | - | Planificado |
| RNF-014 | Usabilidad y accesibilidad | RNF | - | - | ✓ | - | - | Planificado |
| RN-001 | Agilizar la asistencia | RN | ✓ | - | ✓ | - | - | Planificado |
| RN-002 | Gestionar recursos | RN | ✓ | ✓ | ✓ | - | - | Planificado |
| RN-003 | Centralizar incidencias | RN | ✓ | - | ✓ | - | - | Planificado |
| RN-004 | Mejorar la comunicación | RN | - | - | ✓ | ✓ | - | Planificado |
| RN-005 | Gestionar préstamos | RN | ✓ | - | ✓ | - | - | Planificado |
| RN-006 | Facilitar decisiones | RN | ✓ | - | ✓ | - | - | Planificado |
| RN-007 | Detectar averías | RN | - | ✓ | - | ✓ | ✓ | Planificado |
| RN-008 | Reducir tareas manuales | RN | - | ✓ | ✓ | - | - | Planificado |
| RN-009 | Reducir costes | RN | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| RN-010 | Proteger los datos | RN | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
| RN-011 | Digitalizar las aulas | RN | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |

## Conclusión

La matriz permite comprobar que AulaIT contempla competencias de los cinco módulos profesionales de ASIR.

Los requisitos se encuentran en fase de planificación. Su cumplimiento se verificará mediante pruebas y evidencias durante el desarrollo del proyecto.
