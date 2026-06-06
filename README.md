# Sistema POS

Sistema de punto de venta desarrollado en **C#**, **Windows Forms** y **MySQL** para la gestión de productos, clientes, empleados y ventas. Implementa transacciones, procedimientos almacenados, triggers, auditoría de cambios y generación de reportes.

**Proyecto desarrollado con el objetivo de aplicar conceptos de desarrollo de software y bases de datos relacionales en un escenario similar al de un sistema comercial real.**

<p align="center">
  <img src="assets/realizar-venta.jpg" width="800">
</p>

## Problema

Los pequeños negocios requieren administrar inventario, clientes y ventas de manera confiable, garantizando la integridad de la información y facilitando la generación de reportes.

Sistema POS integra estas funcionalidades en una aplicación de escritorio con persistencia en MySQL y mecanismos para mantener la consistencia de los datos.

## Características principales

- Gestión de clientes mediante operaciones CRUD.
- Gestión de productos con validaciones de stock.
- Gestión de empleados y autenticación mediante usuario y contraseña.
- Registro de ventas con múltiples productos.
- Cálculo automático de subtotal, impuestos y total.
- Generación automática de tickets en archivos de texto.
- Reportes de ventas por:
  - Rango de fechas.
  - Empleado.
  - Mes y año.
  - Trimestre.
- Auditoría automática de operaciones sobre ventas mediante triggers.
- Validaciones de integridad directamente en la base de datos.
- Generación de datos de prueba mediante procedimientos almacenados.

## Tecnologías

- C#
- Windows Forms
- MySQL
- ADO.NET
- SQL

## Arquitectura

- Separación entre lógica de negocio y presentación.
- Persistencia mediante MySQL.
- Acceso a datos utilizando ADO.NET.
- Uso de transacciones para garantizar consistencia.

## Características técnicas destacadas

- Uso de **transacciones** para asegurar operaciones atómicas durante el registro de ventas.
- Implementación de **Stored Procedures** para operaciones sobre la base de datos.
- Uso de **Triggers** para:
  - Validación de inventario.
  - Actualización automática de stock.
  - Auditoría de modificaciones.
- Creación de **Views** para generación de reportes.
- Definición de **Functions** SQL para consultas auxiliares.
- Validaciones tanto en la aplicación como en la base de datos.

## Requisitos previos

- Windows.
- Visual Studio.
- .NET Framework compatible con el proyecto.
- Servidor MySQL.

## Instalación y configuración

Clonar el repositorio:

```bash
git clone https://github.com/juanla7979/SistemaPOS.git
cd SistemaPOS
```

Configurar la base de datos:

- Crear la base de datos en MySQL.
- Ejecutar el script SQL incluido en el proyecto para generar tablas, vistas, procedimientos almacenados, funciones y triggers.
- Configurar la cadena de conexión en el proyecto.

Compilar y ejecutar desde Visual Studio.

## Capturas

| Ventas | Productos |
|----------|----------|
| ![](assets/registro-venta.jpg) | ![](assets/gestion-productos.jpg) |

| Diagrama BD | Tickets |
|----------|----------|
| ![](assets/diagrama-bd.jpg) | ![](assets/ticket.jpg) |
