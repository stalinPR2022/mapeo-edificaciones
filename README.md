# Mapeo de edificaciones

**Prototipo funcional de arquitectura** para registrar edificaciones, ubicar sus coordenadas geográficas, actualizar estados de inspección y permitir que un supervisor observe los cambios mediante WebSockets.

Proyecto académico de **Ingeniería de Software (IGF115)**, Universidad de El Salvador, ciclo II/2026. Se desarrolló con una metodología **iterativa e incremental**.

> **Alcance:** este repositorio contiene un prototipo de demostración de arquitectura. No está preparado ni endurecido para uso en producción.

## Funcionalidades

- Inicio y cierre de sesión con usuarios de prueba y roles **inspector** y **supervisor**.
- Registro de edificaciones con nombre, tipo, dirección, descripción opcional y ubicación seleccionada en un mapa.
- Consulta de edificaciones en un listado y un mapa interactivo.
- Actualización del estado de inspección (**Pendiente**, **En proceso** o **Completada**) y de las observaciones.
- Vista de supervisión de solo lectura, con marcadores y detalles actualizados automáticamente.
- Difusión de eventos mediante **Laravel Reverb** y **Laravel Echo** en un canal privado reservado para supervisores.
- Sincronización al recuperarse una conexión WebSocket interrumpida.

## Tecnologías

| Componente | Tecnología |
| --- | --- |
| Backend y aplicación web | Laravel 13, PHP 8.5 |
| Vistas e interfaz | Blade, Bootstrap, JavaScript, Vite |
| Base de datos | PostgreSQL 17 |
| Mapas | Leaflet 1.9.4 y OpenStreetMap |
| WebSockets | Laravel Reverb y Laravel Echo |
| Entorno local utilizado | Laravel Herd en Windows |
| Versionamiento | Git y GitHub |

Las versiones indicadas corresponden al entorno utilizado durante el desarrollo; para instalarlo en otra máquina también deben respetarse las versiones compatibles con `composer.lock` y `package-lock.json`.

## Requisitos previos

- Windows 10/11 y **Laravel Herd** en ejecución, o un entorno equivalente compatible con Laravel.
- PHP y Composer disponibles desde la terminal.
- PostgreSQL en ejecución y credenciales de una cuenta con permisos sobre la base de datos.
- Node.js y npm.
- Git para clonar el repositorio.
- Acceso a Internet para recursos externos y las teselas de OpenStreetMap.

## Instalación local

Los comandos siguientes se ejecutan en **PowerShell**, salvo que se indique lo contrario.

### 1. Obtener el código

Desde la página de este repositorio, copiá su dirección en **Code → HTTPS** y ejecutá:

```powershell
git clone <URL-HTTPS-DEL-REPOSITORIO>
cd mapeo-edificaciones
```

Si descargaste un ZIP, extraelo y abrí una terminal en la carpeta que contiene `artisan`.

### 2. Instalar dependencias

```powershell
composer install
npm ci
```

Si no existe `package-lock.json`, utilizá `npm install` en lugar de `npm ci`.

### 3. Crear y configurar el entorno

```powershell
Copy-Item .env.example .env
php artisan key:generate
```

Editá `.env` y ajustá los valores locales. Ejemplo para PostgreSQL:

```dotenv
APP_NAME="Mapeo de Edificaciones"
APP_URL=http://mapeo-edificaciones.test

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=mapeo_edificaciones
DB_USERNAME=postgres
DB_PASSWORD=TU_PASSWORD_LOCAL
```

**Importante:** `TU_PASSWORD_LOCAL` es un ejemplo, no una contraseña válida. Utilizá la contraseña real configurada en tu equipo y no publiques tu archivo `.env`.

### 4. Crear la base de datos y sus tablas

En PostgreSQL (por ejemplo, usando pgAdmin), creá una base de datos vacía llamada `mapeo_edificaciones`. Luego ejecutá, desde la carpeta del proyecto:

```powershell
php artisan migrate
php artisan db:seed --class=UsuarioSeeder
```

El seeder prepara las cuentas de prueba del inspector y del supervisor. **Revisá sus credenciales definidas en el seeder antes de iniciar sesión y cambialas si fuera necesario.** No se incluyen contraseñas en este documento.

> **Precaución:** estos pasos están destinados a una base de datos de instalación nueva. No ejecutes migraciones destructivas ni restablezcas una base con información que quieras conservar.

### 5. Configurar WebSockets con Laravel Reverb

El proyecto utiliza el driver `reverb` para broadcasting. En `.env` verificá la siguiente configuración de ejemplo:

```dotenv
BROADCAST_CONNECTION=reverb

REVERB_APP_ID=ID_LOCAL_REVERB
REVERB_APP_KEY=CLAVE_LOCAL_REVERB
REVERB_APP_SECRET=SECRETO_LOCAL_REVERB
REVERB_HOST=127.0.0.1
REVERB_PORT=8080
REVERB_SCHEME=http

VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

Los valores `ID_LOCAL_REVERB`, `CLAVE_LOCAL_REVERB` y `SECRETO_LOCAL_REVERB` **son marcadores de posición**: debés sustituirlos por identificadores y claves reales generados para el entorno. Deben coincidir con los utilizados por la configuración de Reverb. **No copies literalmente esos marcadores como credenciales.**

En este prototipo se utiliza una instancia local de Reverb, sin Redis ni workers de colas adicionales. La transmisión inmediata de eventos se implementa con `ShouldBroadcastNow`.

Después de modificar variables de configuración, podés limpiar la caché:

```powershell
php artisan config:clear
```

### 6. Compilar los recursos frontend

```powershell
npm run build
```

Como alternativa para desarrollo, puede ejecutarse `npm run dev` en una terminal independiente. La compilación debe usar la misma configuración pública `VITE_REVERB_*` que empleará el navegador.

## Ejecución

1. Abrí **Laravel Herd** y asegurate de que el proyecto esté registrado en Herd, de modo que su dominio local funcione. Durante el desarrollo se usó `http://mapeo-edificaciones.test`. En otra máquina, configurá el dominio apropiado o utilizá un servidor Laravel local equivalente.
2. Confirmá que **PostgreSQL** esté iniciado.
3. En otra terminal, iniciá **Laravel Reverb**:

   ```powershell
   php artisan reverb:start --host=127.0.0.1 --port=8080
   ```

4. Abrí la aplicación en el navegador e iniciá sesión con las cuentas creadas mediante `UsuarioSeeder`.
5. Para demostrar ambos roles, utilizá **dos sesiones independientes** (por ejemplo, una ventana normal para el inspector y otra privada para el supervisor).

Reverb debe permanecer ejecutándose durante la demostración de actualizaciones en tiempo real.

## Arquitectura y flujo de actualización

El prototipo mantiene una arquitectura lógica de **presentación, aplicación y persistencia**, con Reverb como servicio de comunicación adicional.

1. El **inspector** registra una edificación o cambia su estado u observación.
2. Laravel valida los datos y guarda la modificación en **PostgreSQL**.
3. La aplicación emite el evento **`EdificacionActualizada`**.
4. **Laravel Reverb** distribuye la notificación por el canal privado **`supervision.edificaciones`**.
5. **Laravel Echo** recibe el evento en el navegador del supervisor.
6. La vista consulta **`/supervision/datos`** y actualiza mapa, listado y detalles mediante JavaScript y Leaflet, sin recargar la página.

La vista también consulta los datos al cargar inicialmente y al recuperar una conexión interrumpida. **No realiza polling periódico cada cinco segundos.** La consulta HTTP posterior a cada evento sigue siendo parte del mecanismo actual.

La autorización del canal está restringida a usuarios autenticados, activos y con rol de supervisor. Si Reverb se interrumpe, los inspectores pueden seguir guardando cambios; el supervisor recupera los datos cuando se restablece la conexión.

## Verificación y pruebas

Verificaciones rápidas del entorno:

```powershell
php artisan --version
php artisan db:show
php artisan channel:list
php artisan route:list --path=supervision
```

Pruebas automatizadas de autorización del canal privado:

```powershell
php artisan test --filter=AutorizacionCanalSupervisionTest
```

En las verificaciones del proyecto, este conjunto obtuvo **2 pruebas aprobadas y 10 aserciones satisfactorias**. Para ejecutar el conjunto completo de pruebas automatizadas disponible en el repositorio:

```powershell
php artisan test
```

> El entorno de pruebas automatizadas puede utilizar una base de datos distinta de PostgreSQL. No confundas sus resultados con la base de datos local utilizada por la demostración.

Durante los cinco incrementos se documentaron **75 pruebas funcionales aprobadas**. En la fase final se reportaron **4 verificaciones de integración** y **5 pruebas de aceptación** satisfactorias. Estos resultados se refieren a los escenarios evaluados, incluidas versiones previas del prototipo; no constituyen una certificación para producción.

## Problemas frecuentes

| Síntoma | Comprobación recomendada |
| --- | --- |
| Error de conexión a la base de datos | Revisar servicio PostgreSQL y parámetros `DB_*` en `.env` |
| Error de clave de aplicación | Verificar `APP_KEY`; ejecutar `php artisan key:generate` solo en una instalación nueva |
| La página abre, pero no carga el mapa | Revisar la conexión a Internet y los recursos de OpenStreetMap |
| Supervisor indica «Reconectando...» | Verificar que Reverb esté activo y que puerto, host y claves coincidan |
| Error al compilar JavaScript | Revisar `npm ci`/`npm install`, versión de Node.js y variables `VITE_REVERB_*` |
| El supervisor no recibe eventos | Revisar sesión y rol, canal `supervision.edificaciones` y consola del navegador |

## Alcance y limitaciones

- Es un **prototipo académico**, no un sistema desplegado para producción.
- No incluye registro público ni administración avanzada de usuarios.
- No mantiene un historial completo de inspecciones; conserva el estado actual y la fecha del último cambio de estado.
- No incorpora edición general de todos los datos de una edificación después de crearla.
- La supervisión es de **solo lectura**.
- No utiliza infraestructura WebSocket distribuida, Redis ni mecanismos avanzados de escalabilidad.
- Los mapas externos requieren disponibilidad del servicio y conexión a Internet.

## Desarrollo incremental

| Incremento | Entrega funcional |
| --- | --- |
| 1 | Autenticación, mapa y registro básico de edificaciones |
| 2 | Ubicación geográfica y consulta |
| 3 | Seguimiento de inspecciones y observaciones |
| 4 | Vista de supervisión con consultas periódicas (versión inicial) |
| 5 | Sustitución del polling por WebSockets con Reverb y Echo |

El quinto incremento respondió a la observación docente sobre la necesidad de una actualización en tiempo real basada en eventos, evitando las consultas continuas del mecanismo inicial.

---

**Universidad de El Salvador** · Facultad de Ingeniería y Arquitectura · Ingeniería de Software (IGF115) · Ciclo II/2026.
