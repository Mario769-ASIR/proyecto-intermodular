# Entorno tecnológico

## Introducción

Para desarrollar AulaIT se utilizará una infraestructura basada en servidores Linux, contenedores Docker, bases de datos y aplicaciones web.

Se priorizará el uso de tecnologías gratuitas, multiplataforma y de código abierto.

## Sistemas operativos previstos

| Sistema operativo | Finalidad |
| --- | --- |
| Windows 11 | Desarrollo y pruebas del proyecto. |
| Debian | Alojamiento y administración del servidor. |
| Windows y Linux | Equipos cliente del aula y pruebas del agente. |

## Herramientas de desarrollo y administración

| Herramienta | Finalidad |
| --- | --- |
| Visual Studio Code | Edición y desarrollo de código. |
| PowerShell | Administración de equipos Windows. |
| Bash | Administración de sistemas Linux. |
| Git | Control de versiones. |
| GitHub | Alojamiento del repositorio. |
| MkDocs Material | Documentación técnica. |
| GitHub Pages | Publicación de la documentación. |
| Docker Compose | Despliegue de servicios. |

## Tecnologías previstas

| Tecnología | Finalidad |
| --- | --- |
| Python | Desarrollo del servidor y agente de escritorio. |
| FastAPI | Desarrollo de la API. |
| HTML | Estructura de la aplicación web. |
| CSS | Diseño de la interfaz. |
| JavaScript | Interactividad de la aplicación. |
| MariaDB | Almacenamiento y gestión de información. |
| SQL | Consultas y administración de datos. |
| Docker | Aislamiento y despliegue de servicios. |
| Nginx | Servidor web y proxy inverso. |

## Servicios y componentes necesarios

- Servidor de aplicaciones.
- Servidor de bases de datos.
- Servidor web.
- Servicio DNS.
- Servicio SSH.
- Sistema de autenticación y permisos.
- Sistema de monitorización.
- Sistema de copias de seguridad.
- Agente de escritorio para los equipos del centro.
- Sistema de mensajería y notificaciones.

## Arquitectura inicial

AulaIT utilizará una arquitectura cliente-servidor.

Los usuarios accederán a la plataforma mediante un navegador web. Los ordenadores autorizados del centro dispondrán de un agente de escritorio encargado de comunicar información técnica al servidor.

La API recibirá las solicitudes, comprobará los permisos y gestionará el acceso a la base de datos.

## Agente de escritorio

El agente permitirá:

- Identificar los ordenadores del centro.
- Comunicar el estado de conexión.
- Obtener información del hardware.
- Monitorizar CPU, RAM y almacenamiento.
- Detectar determinados problemas técnicos.
- Recibir mensajes del profesorado.
- Comunicar información al servidor.

El agente no tendrá acceso directo a la base de datos, sino que utilizará la API del servidor.

## Seguridad de la infraestructura

- Comunicaciones cifradas mediante HTTPS.
- Autenticación de usuarios y equipos.
- Permisos diferenciados según los roles.
- Aislamiento de la base de datos.
- Configuración de firewall.
- Copias de seguridad automáticas.
- Registro de operaciones administrativas.
- Protección de los datos personales.

## Observaciones y decisiones técnicas iniciales

- Se utilizará Docker para facilitar la instalación y actualización.
- La plataforma tendrá una arquitectura modular y ampliable.
- No será necesario instalar aplicaciones en los portátiles personales.
- La asistencia deberá poder ser validada y corregida por el profesor.
- Los préstamos y traslados de equipos requerirán autorización.
- Las estadísticas estarán disponibles según los permisos de cada usuario.
- Las pruebas se realizarán utilizando datos ficticios.
- Las tecnologías podrán modificarse durante el desarrollo si fuera necesario.
