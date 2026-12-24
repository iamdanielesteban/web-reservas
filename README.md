# Web Reservas

## Resumen

**Web Reservas** es una aplicación web para gestionar reservas y citas en línea.

El objetivo del proyecto es permitir que los clientes consulten horarios disponibles y reserven una cita, mientras que los administradores puedan gestionar servicios, disponibilidad y reservas desde una interfaz centralizada.

> Estado actual: repositorio inicial. La implementación todavía no está creada; el stack recomendado está documentado en la sección «Tecnologías».

## Objetivos del producto

- Permitir reservar citas desde una interfaz web sencilla y adaptable.
- Mostrar únicamente horarios reales disponibles.
- Evitar reservas duplicadas o superpuestas.
- Administrar servicios, duración, horarios y profesionales.
- Proporcionar confirmación y recordatorios de citas.
- Separar correctamente los permisos de clientes y administradores.
- Preparar la aplicación para producción con datos persistentes, autenticación y pruebas.

## Funcionalidades previstas

### Cliente

- Consultar servicios disponibles.
- Elegir una fecha y una hora disponible.
- Introducir los datos necesarios para la reserva.
- Confirmar la cita.
- Consultar o cancelar una reserva mediante su enlace o cuenta.
- Recibir confirmaciones y recordatorios.

### Administración

- Crear, editar y desactivar servicios.
- Configurar duración, precio y datos requeridos por servicio.
- Gestionar profesionales o recursos, si aplica.
- Definir horarios de atención y periodos bloqueados.
- Ver reservas por día, semana o mes.
- Crear, modificar o cancelar reservas manualmente.
- Gestionar estados como pendiente, confirmada, completada y cancelada.

## Reglas de negocio iniciales

Las siguientes reglas deben considerarse requisitos base y deben implementarse con validación tanto en el frontend como en el backend:

1. Una reserva solo puede existir dentro del horario disponible.
2. Una reserva no puede solaparse con otra reserva activa del mismo recurso.
3. Las cancelaciones deben respetar una política configurable.
4. Los horarios deben representarse y almacenarse con zona horaria explícita.
5. Las citas eliminadas deben conservarse o auditarse según la política de datos.
6. Los campos de reserva deben validarse antes de persistirlos.
7. Las operaciones críticas deben impedir condiciones de carrera.
8. Las acciones administrativas deben requerir autorización.

## Modelo de datos orientativo

La estructura exacta deberá adaptarse a la implementación elegida. Como punto de partida se pueden considerar las siguientes entidades:

| Entidad | Responsabilidad |
| --- | --- |
| `Service` | Servicio reservable, duración y configuración |
| `Professional` o `Resource` | Persona o recurso que atiende la reserva |
| `Availability` | Horario recurrente de atención |
| `BlockedPeriod` | Periodos no disponibles |
| `Booking` | Reserva realizada por un cliente |
| `Customer` | Datos de contacto y historial del cliente |
| `User` | Cuenta con acceso administrativo |

Los estados iniciales sugeridos para una reserva son:

- `pending`
- `confirmed`
- `completed`
- `cancelled`

## Arquitectura recomendada

Se recomienda comenzar con una arquitectura modular y mantener separadas estas responsabilidades:

- Interfaz de usuario.
- Lógica de reservas y validación de disponibilidad.
- Persistencia y migraciones de datos.
- Autenticación y autorización.
- Servicios de correo o notificaciones.
- Pruebas unitarias, de integración y end-to-end.

La implementación puede comenzar como una aplicación monolítica. No es necesario introducir microservicios ni infraestructura distribuida en la fase inicial.

## Requisitos no funcionales

- Diseño responsive y accesible.
- Validación clara de errores en formularios.
- Protección frente a entradas inválidas y reservas duplicadas.
- Datos sensibles tratados mediante variables de entorno.
- Registros de errores sin exponer información privada.
- Compatibilidad con zona horaria del negocio y del usuario.
- Pruebas automatizadas para disponibilidad, reservas y permisos.
- Configuración reproducible para desarrollo y producción.

## Tecnologías

Stack recomendado para la primera versión:

| Área | Tecnología | Motivo |
| --- | --- | --- |
| Frontend | Angular + TypeScript | Aprovecha la experiencia existente y ofrece una estructura adecuada para una aplicación con vistas de cliente y administración. |
| Backend | Python + FastAPI | API tipada, validación integrada con Pydantic y documentación OpenAPI automática. |
| Base de datos | PostgreSQL | Base de datos relacional sólida, adecuada para horarios, disponibilidad y reservas con integridad transaccional. |
| Acceso a datos | SQLAlchemy 2 + Alembic | ORM para Python y migraciones versionadas para el esquema de la base de datos. |
| Autenticación | Supabase Auth | Evita implementar y mantener desde cero el almacenamiento de contraseñas y los flujos de autenticación. El backend debe verificar los JWT recibidos antes de autorizar operaciones. |
| Pruebas frontend | Herramientas de pruebas soportadas por Angular CLI y Playwright para end-to-end | Pruebas unitarias/de componentes integradas con Angular y flujos principales en navegador. |
| Pruebas backend | pytest + HTTPX | Pruebas unitarias y de API para reglas de negocio, validaciones y permisos. |
| Despliegue inicial | Angular como sitio estático, FastAPI como servicio web y Supabase para PostgreSQL/Auth | Separación sencilla de responsabilidades, con servicios administrados y sin mantener servidores de base de datos propios. |

Supabase se recomienda para acelerar el inicio porque reúne PostgreSQL y autenticación gestionada. El backend seguirá siendo responsable de las reglas de negocio y de validar cada operación; no se debe confiar únicamente en las comprobaciones de la interfaz. Si el proyecto requiere más adelante reducir dependencia de un proveedor, PostgreSQL y FastAPI permiten migrar la autenticación a un proveedor compatible o gestionarla en el backend.

Las citas de clientes podrán reservarse inicialmente sin crear una cuenta. La autenticación se requerirá para el área administrativa; una cuenta o enlace seguro para que el cliente consulte o cancele una cita puede añadirse según la política de producto.

## Puesta en marcha

Cuando se cree la aplicación, se recomienda organizar el repositorio con carpetas separadas para el frontend y el backend, por ejemplo `frontend/` y `backend/`. Los comandos definitivos dependerán de los archivos generados por Angular CLI y del gestor de dependencias Python seleccionado. El flujo local deberá incluir:

```text
1. Configurar las variables locales a partir de los archivos .env.example.
2. Instalar las dependencias de frontend y backend.
3. Aplicar las migraciones de Alembic a la base de datos de desarrollo.
4. Iniciar FastAPI y Angular en sus respectivos servidores de desarrollo.
```

No se deben versionar archivos `.env` con valores reales. Documentar los comandos exactos cuando el esqueleto de la aplicación esté creado.

## Variables de entorno

No se deben incluir secretos ni credenciales en el repositorio.

Variables previstas (los nombres exactos se definirán al implementar):

```dotenv
DATABASE_URL=
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_JWT_ISSUER=
SUPABASE_JWKS_URL=
FRONTEND_URL=
```

La clave pública/anon de Supabase puede utilizarse en el cliente según las políticas configuradas, pero nunca debe exponerse una clave `service_role` en Angular. Los secretos de backend deben mantenerse únicamente en el entorno del servidor. El backend debe validar firma, emisor, audiencia y expiración de los JWT según la configuración del proyecto.

## Convenciones de desarrollo

- Mantener cambios pequeños y orientados a una responsabilidad.
- Escribir código legible, con nombres descriptivos en inglés.
- Mantener la interfaz y los textos públicos en español o internacionalizar desde el inicio.
- Documentar decisiones técnicas relevantes.
- Añadir pruebas junto a cada funcionalidad nueva.
- Evitar datos de prueba o credenciales reales en el código.
- Ejecutar formato, comprobación de tipos y pruebas antes de entregar cambios.
- Actualizar este README cuando cambien los requisitos o el proceso de instalación.

## Pruebas

La estrategia de pruebas debe cubrir como mínimo:

- Cálculo y filtrado de disponibilidad.
- Prevención de solapamientos.
- Creación y cancelación de reservas.
- Permisos de cliente y administrador.
- Validación de datos de entrada.
- Compatibilidad responsive en los principales tamaños de pantalla.
- Migraciones y persistencia.

## Flujo Git sugerido

- Trabajar en ramas descriptivas por funcionalidad.
- Mantener `main` como rama estable.
- Revisar cambios antes de fusionarlos.
- Usar mensajes de commit claros y en presente.

## Seguridad

- Nunca versionar secretos.
- Hashar contraseñas con algoritmos adecuados.
- Usar HTTPS en producción.
- Validar y sanitizar datos de entrada.
- Aplicar autorización en el servidor, no solo en la interfaz.
- Configurar límites de solicitudes si la aplicación es pública.
- Revisar accesos administrativos y datos personales.

## Entregables mínimos de la primera versión

1. Inicialización del stack recomendado.
2. Base de datos y modelo inicial.
3. Creación de servicios y horarios.
4. Consulta de disponibilidad.
5. Creación y cancelación de reservas.
6. Interfaz responsive.
7. Separación básica de permisos.
8. Validaciones y pruebas principales.
9. Instrucciones completas de instalación y ejecución.

## Instrucciones para asistentes de IA

Cuando Claude participe en el desarrollo de este repositorio debe seguir estas pautas:

- Leer primero este README y explorar la estructura existente antes de modificar archivos.
- Respetar las convenciones del proyecto una vez estén definidas.
- Implementar funcionalidades completas, incluyendo validación, persistencia y pruebas.
- Utilizar el stack recomendado en la sección «Tecnologías» salvo que el usuario indique lo contrario; explicar cualquier cambio relevante antes de aplicarlo.
- Evitar cambios sin relación con la tarea solicitada.
- Mantener la compatibilidad con la API y los datos existentes.
- Ejecutar la prueba más pequeña y relevante después de cada cambio.
- Actualizar documentación e instrucciones de ejecución cuando sea necesario.
- No crear archivos de documentación adicionales para decisiones menores.
- Informar claramente qué archivos cambió y cómo verificar el resultado.
