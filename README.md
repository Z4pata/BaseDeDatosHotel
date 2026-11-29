# Sistema de Base de Datos Hotelera

Proyecto académico desarrollado con **Transact-SQL** y una API REST en **ASP.NET Core**, orientado a la gestión de la operación de hoteles.

## Propósito

Centralizar la información de sedes, habitaciones, huéspedes, reservas, servicios, facturas y pagos en una base de datos relacional ejecutada en **SQL Server**.

## Problema que resuelve

En la hotelería, el manejo manual o disperso de reservas y cobros puede causar habitaciones duplicadas, errores en los pagos, facturación incompleta y poca visibilidad del rendimiento del negocio. Este proyecto organiza esos procesos, mantiene relaciones consistentes entre entidades y facilita consultas sobre disponibilidad, reservas, servicios e ingresos.

## Funcionalidades

- Registro y consulta de huéspedes y sedes.
- Administración de habitaciones y tipos de habitación.
- Creación y control de reservas.
- Contratación de servicios adicionales.
- Generación de facturas y registro de pagos.
- Consultas mediante vistas, funciones, cursores, procedimientos almacenados y triggers.
- Operaciones CRUD a través de una API REST con documentación Swagger.

## Tecnologías

- SQL Server / Transact-SQL
- .NET 10 y ASP.NET Core
- C#
- Swagger / OpenAPI

## Estructura

- `Query.sql`: creación y carga inicial de la base de datos.
- `SQLQuery_Procedimientos_Almacenados_CRUD.sql`: procedimientos almacenados para CRUD.
- `Triggers.sql`: automatizaciones y validaciones.
- `SQLQuery_Funciones_Escalares.sql` y `SQLQuery_Funciones_Tabla.sql`: funciones SQL.
- `Vistas/SQL`: vistas normales e indexadas.
- `Hotel/Hotel.API`: API REST del sistema.
- `Hotel/Hotel.SHARED`: entidades, DTO y modelos compartidos.

## Requisitos

- SQL Server
- .NET 10 SDK

## Instalación y ejecución

1. Ejecutar `Query.sql` en SQL Server para crear la base de datos `Hotel`.
2. Ejecutar los scripts adicionales según la funcionalidad requerida.
3. Verificar que la cadena de conexión de `Hotel/Hotel.API/appsettings.json` corresponda a la instancia local.
4. Desde la carpeta `Hotel`, ejecutar:

```bash
dotnet run --project Hotel.API
```

5. Abrir Swagger desde el entorno de desarrollo para probar los endpoints de la API.
