# DentalFlow – Laboratorio Dental Camilo Ayala

Aplicación web académica desarrollada en **C#** con **ASP.NET Core MVC** y **Entity Framework Core**, utilizando **SQLite** como motor de persistencia (base de datos ligera basada en archivos, sin necesidad de instalar servidores adicionales).

## Requisitos

- Windows 10/11, Linux o macOS.
- .NET 10 SDK.
- Visual Studio Code (recomendado) o Visual Studio 2022.
- Extensión C# Dev Kit (recomendado para VS Code).
- **No requiere instalar SQL Server ni LocalDB**. SQLite se incluye como paquete NuGet del proyecto.

## Ejecución

1. Clone el repositorio o descomprima el proyecto y abra la carpeta en Visual Studio Code.
2. Abra la terminal integrada en la carpeta donde está `DentalFlow.csproj`.
3. Compruebe el SDK con `dotnet --version` (debe mostrar una versión 10.x).
4. Ejecute `dotnet restore`.
5. Ejecute `dotnet run`.
6. Abra en el navegador la dirección local que muestra la terminal (por ejemplo, `http://localhost:5000`).

En el primer inicio, la aplicación crea automáticamente el archivo **`DentalFlow.db`** y sus tablas si no existen. También crea un usuario de prueba con las siguientes credenciales:

- **Usuario:** `admin`
- **Contraseña:** `123456`
- **Rol:** Administrador

## Módulos

- **Panel principal**: indicadores, órdenes recientes y **alertas de órdenes próximas a vencer (menos de 48 horas)**.
- **Clientes y pacientes**: registro y eliminación de contactos.
- **Órdenes de trabajo**: creación y eliminación de órdenes.
- **Trazabilidad**: cambio de estado entre Recibido, En proceso, Terminado y Entregado.
- **Gestión financiera**: registro de abonos y cálculo del saldo pendiente, con **validación de que el abono no supere el saldo pendiente**.
- **Reportes**: resumen de órdenes, vencimientos y cartera.
- **Seguridad**: **inicio de sesión con usuario y contraseña** (clase `User` y `AccountController`).

## Estructura

- `Models`: clases de dominio `Contact`, `WorkOrder`, `Payment` y `User`.
- `Data`: contexto de Entity Framework Core (`DentalFlowContext`).
- `Controllers`: lógica de navegación y operaciones de cada módulo, incluyendo `AccountController` para el login.
- `Views`: interfaces Razor MVC, incluyendo `Views/Account/Login.cshtml`.
- `wwwroot/css`: estilos de la aplicación.
- `Program.cs`: configuración, servicios, rutas, creación inicial de la base de datos y creación del usuario de prueba.

## Base de datos (SQLite)

La cadena de conexión se encuentra en `appsettings.json`, bajo `ConnectionStrings:DentalFlowDb`:

```json
"ConnectionStrings": {
  "DentalFlowDb": "Data Source=DentalFlow.db"
}

## Alcance y limitaciones
Esta versión implementa la lógica principal de los cinco módulos y persistencia local en SQL Server LocalDB. No incluye autenticación, roles, despliegue en producción, notificaciones por correo, carga de imágenes ni portal externo para odontólogos. La base se crea con `EnsureCreated`; para evolución de esquemas en versiones posteriores se recomienda incorporar migraciones de EF Core.
