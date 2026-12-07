# Sistema Molisalud

Sistema web para la gestión de procesos clínicos y administrativos del centro médico Molisalud: horarios médicos, reserva de citas, historia clínica, facturación y reportes administrativos, con acceso según el rol de cada usuario.

Proyecto del curso Ingeniería de Software II – Universidad San Ignacio de Loyola

Este proyecto busca demostrar el dominio de la metodología **RUP** (Rational Unified Process): modelo del negocio, requerimientos, análisis y diseño, e implementación. Además, se intentó incorporar elementos de **ICONIX** y de **AUP** (Agile Unified Process). Ver la sección [Metodología y modelado](#metodología-y-modelado).

**Sistema desplegado:** https://molisalud-is2.onrender.com
(El plan gratuito de Render apaga el sistema cuando no se usa; la primera carga puede tardar hasta 50 segundos.)

## Módulos

| Módulo | Ruta | Qué hace |
| --- | --- | --- |
| Login | `/login` | Inicio y cierre de sesión; guarda el usuario y su rol en la sesión |
| Horarios médicos | `/horarios` | Registrar disponibilidad, asignar turno, publicar y actualizar horarios, con validación de cruces |
| Reserva de cita | `/reservas` | Registrar pacientes y solicitudes, reservar en horarios publicados, confirmar o cancelar citas (30 min) |
| Historia clínica | `/historiaclinica` | Crear historia, registrar triaje, consulta, diagnóstico y receta |
| Facturación | `/facturacion` | Consultar el tarifario, facturar citas atendidas, registrar pago y emitir comprobante |
| Reportes administrativos | `/reportes` | Reporte de citas, ingresos e historias nuevas por periodo, con exportación a CSV |

## Roles

| Rol | Módulos |
| --- | --- |
| Administrador de la clínica | Horarios (publica), Reportes |
| Médico | Horarios (registra disponibilidad), Historia clínica (consulta, diagnóstico, receta) |
| Recepcionista | Horarios (asigna), Reservas, Historia clínica (crea la historia) |
| Enfermero/a | Historia clínica (triaje) |
| Cajero | Facturación |

## Flujo de una atención

1. El **Médico** registra su horario (estado *Disponible*).
2. La **Recepcionista** asigna el turno (*Asignado*).
3. El **Administrador** publica el horario (*Publicado*).
4. La **Recepcionista** registra al paciente, la solicitud y la reserva, y confirma la cita.
5. Se crea la historia clínica del paciente.
6. El **Enfermero/a** registra el triaje (la cita debe estar *Confirmada*).
7. El **Médico** registra la consulta (requiere triaje previo); la cita pasa a *Atendida*. Luego registra diagnóstico y receta.
8. El **Cajero** factura la cita *Atendida*: se registra el pago y se emite el comprobante.
9. El **Administrador** genera el reporte del periodo y lo exporta a CSV.

## Metodología y modelado

El desarrollo siguió **RUP** como metodología principal, organizado por disciplinas:

| Disciplina | Qué se elaboró |
| --- | --- |
| Modelo del negocio | Actores, casos de uso, objetivos, trabajadores y entidades de negocio, actividades y realización |
| Requerimientos | Reglas de negocio, requerimientos funcionales y no funcionales, casos de uso del sistema, especificaciones y prototipos |
| Análisis y diseño | Diagramas de secuencia de análisis y de diseño, modelo conceptual, lógico y físico, diagramas de clases, despliegue y componentes |
| Implementación | Código Java por módulos (beans, DAO, service y controller), JSP y despliegue en Render |

También se intentó aplicar:

- **ICONIX:** los diagramas de secuencia de análisis usan boundaries, controles y entidades, y pasan de los casos de uso al diseño.
- **AUP:** desarrollo por módulos, con entregas incrementales y pruebas en el sistema desplegado.

Los modelos se hicieron en **StarUML** y están en la carpeta [`docs/`](docs/):

- `Sistema_Molisalud_v22.mdj`: modelo completo (se abre con StarUML).
- Diagramas exportados (imágenes o PDF) para verlos sin instalar nada.

> Nota: el modelo no refleja algunos ajustes hechos solo en el código, como el prefijo `molisalud.` en los paquetes y el contenido de los beans (getters, setters y constructores).

## Arquitectura

Aplicación web monolítica en capas, con patrón MVC (Model 2) y DAO:

```
JSP (presentación) → Servlet (controlador) → Service (negocio) → DAO (persistencia) → PostgreSQL
                                   Beans: transportan los datos entre capas
```

Cada módulo es un paquete `molisalud.<modulo>` con cuatro subpaquetes:

- `beans`: clases que solo transportan datos (atributos privados, getters y setters).
- `dao`: consultas SQL con JDBC (`PreparedStatement`, `try-with-resources`, transacciones donde corresponde).
- `service`: reglas del negocio y validaciones (interfaz `I...Service` más su implementación).
- `controller`: servlets que validan sesión y rol, y delegan al servicio.

`molisalud.util.ConexionBD` abre las conexiones leyendo la configuración desde variables de entorno.

## Tecnologías

- Java 11, Servlets 4.0 (`javax.servlet`), JSP
- Maven (empaquetado WAR, `finalName` ROOT)
- Apache Tomcat 9
- PostgreSQL (driver `org.postgresql:postgresql` 42.7.3)
- Docker (compilación en dos etapas) y Render (despliegue)

## Estructura del proyecto

```
molisalud-app/
├── Dockerfile
├── pom.xml
├── molisalud_schema.sql          # esquema de la base de datos
├── docs/                         # modelo StarUML (.mdj) y diagramas exportados
└── src/main/
    ├── java/molisalud/
    │   ├── util/ConexionBD.java
    │   ├── login/ horarios/ reserva/ historiaclinica/ facturacion/ reportes/
    │   │   └── beans/ dao/ service/ controller/
    └── webapp/
        ├── index.jsp  login.jsp  inicio.jsp
        ├── horarios.jsp  reservas.jsp  historiaclinica.jsp  facturacion.jsp  reportes.jsp
        └── WEB-INF/jspf/util.jspf  # función esc() para escapar HTML
```

## Configuración

La conexión a la base de datos se configura con variables de entorno. No se guarda ninguna clave en el código.

| Variable | Uso |
| --- | --- |
| `DATABASE_URL` | Formato de Render: `postgres://usuario:clave@host:5432/base` (se usa la *Internal Database URL*) |
| `DB_URL`, `DB_USER`, `DB_PASSWORD` | Alternativa para ejecución local: `jdbc:postgresql://localhost:5432/base` |
| `PORT` | Puerto HTTP (Render lo define; por defecto 8080) |

## Instalación y ejecución

### Base de datos

1. Crear una base PostgreSQL.
2. Ejecutar `molisalud_schema.sql` una sola vez (crea las 14 tablas).
3. Cargar los datos de prueba (ver más abajo).

### En local

Requiere Java 11, Maven y Tomcat 9 (o Docker).

```bash
export DB_URL=jdbc:postgresql://localhost:5432/molisalud
export DB_USER=postgres
export DB_PASSWORD=su_clave
mvn clean package
# copiar target/ROOT.war a webapps/ de Tomcat 9 y abrir http://localhost:8080
```

### Con Docker

```bash
docker build -t molisalud .
docker run -p 8080:8080 -e DATABASE_URL=postgres://usuario:clave@host:5432/base molisalud
```

### Despliegue en Render

1. Crear un **PostgreSQL** en Render y ejecutar el esquema (por ejemplo con DBeaver, usando la *External Database URL*).
2. Crear un **Web Service** con el repositorio de GitHub y el entorno **Docker** (el `Dockerfile` ya compila y despliega).
3. Agregar la variable `DATABASE_URL` con la *Internal Database URL*.
4. Cada `commit` en GitHub dispara un nuevo despliegue automático.

## Datos de prueba

Usuarios (solo para pruebas):

| Usuario | Contraseña | Rol |
| --- | --- | --- |
| admin | admin123 | Administrador de la clínica |
| medico1 | medico123 | Médico |
| recepcion1 | recep123 | Recepcionista |
| enfermera1 | enfer123 | Enfermero/a |
| cajero1 | cajero123 | Cajero |

Datos previos: médicos Ana Torres (1, Medicina general) y Luis Rojas (2, Pediatría); servicios del tarifario *Consulta médica general* (S/ 80.00), *Consulta pediátrica* (S/ 100.00) y *Control de seguimiento* (S/ 50.00), con IGV incluido.

Scripts: `datos_prueba_horarios.sql`, `datos_prueba_historia.sql` y `datos_prueba_facturacion.sql`. El usuario `admin` se crea con:

```sql
INSERT INTO Usuario(nombreUsuario, "contraseña", rol)
VALUES ('admin', 'admin123', 'Administrador de la clínica');
```

## Reglas principales

- Solo los horarios *Publicados* se pueden reservar.
- Las citas duran 30 minutos y la fecha debe coincidir con el día de la semana del horario.
- Un médico no puede tener horarios ni citas que se crucen.
- El triaje exige cita *Confirmada*; la consulta exige además un triaje previo.
- Solo se factura una cita *Atendida*, una sola vez. El pago y el comprobante se guardan en una misma transacción.

## Limitaciones conocidas

- Las contraseñas se guardan sin cifrar (solo para pruebas).
- No hay pantallas para crear usuarios, médicos ni servicios del tarifario; se cargan por SQL.
- La pantalla de historia clínica lista la historia y los triajes; consultas, diagnósticos y recetas se registran, pero no se listan.
- No incluye anulación de comprobantes, conexión con un POS real ni recordatorios automáticos.
- En el plan gratuito de Render el sistema se duerme y la base de datos gratuita vence a los 30 días.
