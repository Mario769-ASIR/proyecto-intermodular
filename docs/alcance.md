# Alcance del proyecto

## Alcance funcional

El proyecto AulaIT consistirá en desarrollar e implementar una plataforma centralizada para la gestión informática y educativa de un centro.

### Funcionalidades incluidas

- Gestión de usuarios, roles y permisos.
- Gestión de aulas y ordenadores.
- Monitorización y diagnóstico automático de equipos.
- Comunicación y seguimiento de incidencias.
- Registro semiautomático de asistencia.
- Asignación de puestos y portátiles personales.
- Gestión de préstamos y traslados de equipos.
- Agente de escritorio para los ordenadores del centro.
- Envío de mensajes y avisos a los equipos.
- Panel de administración para profesores y técnicos.
- Estadísticas para los responsables del centro.
- Seguridad y copias de seguridad.

### Ampliaciones previstas

Si el tiempo disponible lo permite, se podrán incorporar:

- Calendario de exámenes.
- Horarios personalizados.
- Avisos de ausencia del profesorado.
- Cambios de aula.
- Notificaciones educativas.
- Nuevos módulos y servicios.

### Funcionalidades excluidas inicialmente

- Integración con plataformas educativas oficiales.
- Monitorización de dispositivos personales.
- Reconocimiento facial y seguimiento GPS.
- Desarrollo de aplicaciones nativas para Android e iOS.
- Implantación en un centro educativo real sin autorización.

## Escalabilidad

La plataforma tendrá una estructura modular que permitirá incorporar nuevas funcionalidades sin tener que desarrollar nuevamente todo el sistema.

La aplicación será accesible desde navegadores de ordenadores, móviles y tabletas.

## Alcance técnico

Para el desarrollo de AulaIT se prevé utilizar las siguientes tecnologías:

| Tecnología | Finalidad |
| --- | --- |
| Windows 11 | Entorno de desarrollo y pruebas. |
| Debian | Sistema operativo del servidor. |
| Docker | Virtualización mediante contenedores. |
| Docker Compose | Configuración y despliegue de servicios. |
| Python | Desarrollo de la aplicación y del agente de escritorio. |
| FastAPI | Comunicación entre los clientes y el servidor. |
| MariaDB | Gestión y almacenamiento de datos. |
| HTML, CSS y JavaScript | Desarrollo de la interfaz web. |
| Nginx | Servidor web y proxy inverso. |
| PowerShell | Administración y diagnóstico de equipos Windows. |
| Git y GitHub | Control de versiones. |
| MkDocs | Documentación técnica del proyecto. |

## Elección de la plataforma de virtualización

Se propone utilizar Docker porque permite desplegar diferentes servicios mediante contenedores independientes, facilitando su administración, mantenimiento y actualización.

Frente a GNS3, Docker está más orientado al despliegue de aplicaciones y servicios.

Frente a AWS, permite realizar las pruebas localmente sin depender de servicios cloud de pago.

La infraestructura podrá ejecutarse inicialmente en una máquina virtual Linux alojada en un ordenador con Windows 11.

## Alcance temporal

El desarrollo del proyecto se organizará en las siguientes fases:

| Fase | Actividad | Duración estimada |
| --- | --- | --- |
| 1 | Análisis y planificación | 1 semana |
| 2 | Diseño de la infraestructura y base de datos | 1 semana |
| 3 | Instalación y configuración del servidor | 1 semana |
| 4 | Desarrollo de la plataforma web | 3 semanas |
| 5 | Desarrollo del agente de escritorio | 2 semanas |
| 6 | Seguridad, monitorización y copias de seguridad | 1 semana |
| 7 | Pruebas y corrección de errores | 1 semana |
| 8 | Documentación y preparación de la defensa | 2 semanas |

La duración inicial estimada es de 12 semanas. La documentación se actualizará durante todo el desarrollo.

## Entregables

- Documentación técnica del proyecto.
- Diagramas de infraestructura y redes.
- Base de datos.
- Plataforma web AulaIT.
- Agente de escritorio.
- Configuración de los servicios.
- Pruebas de funcionamiento.
- Presentación final del proyecto.

## Recursos necesarios

- Ordenador personal con Windows 11.
- Conexión a Internet.
- Software de virtualización.
- Máquinas virtuales para simular los equipos del centro.
- Herramientas de desarrollo y administración.
- Repositorio de GitHub.

## Presupuesto estimado

| Recurso | Coste adicional |
| --- | ---: |
| Equipamiento informático disponible | 0 € |
| Debian | 0 € |
| Docker Engine | 0 € |
| Herramientas de desarrollo | 0 € |
| Base de datos MariaDB | 0 € |
| GitHub y MkDocs | 0 € |
| Total estimado | 0 € |

Se pretende realizar el proyecto utilizando los recursos disponibles y software gratuito, sin contratar servicios externos de pago.

No se incluyen los costes de electricidad ni posibles ampliaciones de hardware.