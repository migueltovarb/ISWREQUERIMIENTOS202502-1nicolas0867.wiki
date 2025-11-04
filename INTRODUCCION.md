# 1.1 Propósito
El presente documento tiene como propósito definir de manera clara y detallada los requerimientos funcionales y no funcionales del sistema denominado “Sistema de Gestión de Reservas de Parqueaderos” (versión 1.0).
Este documento servirá como guía para el equipo de desarrollo, diseñadores, probadores, administradores del sistema y demás partes interesadas, garantizando una comprensión común del alcance, funcionalidades y restricciones del software a desarrollar.
El producto descrito en este documento tiene como objetivo principal automatizar la administración y reserva de espacios de parqueo en diferentes establecimientos, permitiendo la gestión de usuarios, vehículos, reservas, pagos y reportes de manera eficiente y segura.
El alcance de este SRS abarca todo el sistema de software, incluyendo los módulos de:

•	Registro y autenticación de usuarios con roles diferenciados (administrador, usuario, vigilante).

•	Gestión de parqueaderos y espacios de estacionamiento.

•	Control de disponibilidad y reservas en tiempo real.

•	Administración de vehículos, tarifas y pagos digitales.

•	Generación de reportes, auditorías y copias de seguridad.

Este documento no contempla aspectos de hardware o infraestructura física de los parqueaderos, sino exclusivamente los componentes de software necesarios para el funcionamiento del sistema.

# 1.2 Convenciones de Documentos
Este documento de Especificación de Requerimientos de Software (SRS) ha sido elaborado siguiendo las recomendaciones del estándar IEEE 830-1998, utilizado comúnmente para la documentación de requisitos de sistemas de software.
Se emplean las siguientes convenciones tipográficas y estructurales para facilitar la lectura, comprensión y trazabilidad de los requerimientos:

Negrita: se utiliza para resaltar nombres de secciones, entidades del sistema, roles o términos clave.

Cursiva: se emplea para hacer referencia a conceptos, variables o elementos en desarrollo.
Códigos de identificación (RFxx / RNFxx): cada requerimiento funcional y no funcional se numera secuencialmente con un identificador único (por ejemplo, RF01 para requerimientos funcionales y RNF01 para requerimientos no funcionales), lo que permite su fácil referencia durante el desarrollo y las pruebas.

Prioridad de requerimientos: cada requerimiento descrito posee su propia prioridad (Alta, Media o Baja), definida de forma individual y no heredada de los niveles superiores.

Tablas y listas numeradas: se emplean para organizar información detallada y facilitar su interpretación.
Versión del documento: la versión actual corresponde a la v1.0, y toda modificación futura deberá ser registrada en el historial de revisiones al inicio del documento.

Estas convenciones garantizan la coherencia, uniformidad y trazabilidad de la información contenida en el presente documento SRS.
# 1.3 Público Objetivo y Sugerencias de Lectura
El presente documento está destinado a todos los participantes involucrados en el desarrollo, implementación, validación y uso del Sistema de Gestión de Reservas de Parqueaderos.
Su propósito es proporcionar una comprensión común y detallada de las funcionalidades, limitaciones y requerimientos del sistema
Los principales grupos de lectores son:

•	Gerentes de Proyecto: utilizarán este documento para planificar, estimar costos, definir cronogramas y hacer seguimiento al cumplimiento de los requisitos.

•	Equipo de Desarrollo (Programadores y Diseñadores): emplearán este documento como base técnica para implementar las funcionalidades del sistema y garantizar la coherencia con los requerimientos establecidos.

•	Equipo de Pruebas (QA/Testers): usarán los requerimientos funcionales y no funcionales como criterios de validación durante las fases de prueba.

•	Usuarios Finales y Administradores del Sistema: revisarán las secciones generales para comprender las funciones principales, el alcance y las restricciones del producto.

•	Personal de Documentación y Capacitación: consultará este SRS para elaborar manuales, guías y materiales de ayuda para el usuario.
Sugerencias de Lectura
El documento está organizado para una lectura progresiva:
1.	Sección 1 – Introducción: brinda una visión general del producto, su propósito, alcance y convenciones utilizadas.
2.	Sección 2 – Descripción General: presenta el contexto, las funciones principales, clases de usuario y entorno operativo.
3.	Sección 3 – Requisitos de Interfaz Externa: detalla la interacción del sistema con usuarios, hardware y otros programas.
4.	Sección 4 – Características del Sistema: especifica los requerimientos funcionales y sus descripciones detalladas.
5.	Sección 5 – Requisitos No Funcionales: resume las condiciones de rendimiento, seguridad, usabilidad y calidad.
6.	Apéndices: incluyen glosarios, modelos y referencias complementarias.

Se recomienda que los lectores nuevos comiencen con la Sección 1 y 2 para obtener una visión general, mientras que los desarrolladores y probadores pueden centrarse en las secciones 3, 4 y 5.
# 1.4 Alcance del Producto
El Sistema de Gestión de Reservas de Parqueaderos es una aplicación web diseñada para optimizar la administración, reserva y control de espacios de parqueo en diferentes establecimientos o sedes.
Su propósito principal es ofrecer una plataforma moderna, segura y eficiente que permita a los usuarios registrar vehículos, reservar espacios, realizar pagos y recibir confirmaciones automáticas, mientras los administradores y vigilantes pueden gestionar el flujo vehicular, monitorear disponibilidad en tiempo real y generar reportes de control.
Beneficios y Objetivos

•	Automatizar el proceso de reserva y gestión de parqueaderos.

•	Reducir errores humanos en la asignación y control de espacios.

•	Optimizar los ingresos mediante el registro preciso de reservas y pagos.

•	Mejorar la experiencia del usuario, ofreciendo una interfaz intuitiva, accesible y disponible desde cualquier dispositivo.

•	Garantizar la seguridad de la información mediante autenticación y cifrado de datos.

El producto se alinea con los objetivos estratégicos de digitalización y modernización de servicios urbanos, promoviendo el uso eficiente de recursos y la satisfacción de los usuarios.

# 1.5 Referencias
A continuación, se listan los documentos y fuentes de referencia utilizadas en la elaboración de este SRS:
