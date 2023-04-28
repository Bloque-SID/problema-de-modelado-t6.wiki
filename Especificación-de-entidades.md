# Entidades del problema

Se identificaron las siguientes entidades:

## Suministro
Esta entidad **primaria** representa las herramientas y/o elementos de reparación que pueda usar ReparaTodo para desempeñar su labor de arreglo de dispositivos. Los suministros se clasifican por categorías. Sus atributos son los siguientes:  

- Código  (Clave primaria)
- Descripción  
- Cantidad disponible  
- Nombre  
- Estado  

## Categoría

Esta entidad *secundaria* representa la clasificación que la empresa hace de sus herramientas y/o repuestos para dispositivos. Por ejemplo podría haber una categoría de insumos llamada "Repuestos para celulares". Sus atributos son los siguientes:
- Código de categoría (Clave primaria)
- Nombre de categoría
- Descripción

## Cliente
Esta entidad **primaria** representa los clientes que poseen un dispositivo que requiere de reparaciones. Los clientes poseen al menos un dispositivo y pueden poseer una membresía. Los clientes solicitan servicios. Sus atributos son los siguientes:

- Identificación (Clave primaria)
- Dirección de domicilio
- Nombre completo
- Teléfono
- Email

## Dispositivo
Esta entidad débil representa el dispositivo que posee el cliente que asiste al local por una avería. Sus atributos son los siguientes:

- Número de serie (Clave primaria)
- Modelo de dispositivo
- Marca de dispositivo
- Averías

## Membresía
Esta entidad débil representa el tipo de membresía que tiene un cliente. Esta membresía no puede ser comprada, por lo que no tiene un valor de costo. Por ende su único atributo (el cual varía entre Oro, Plata, Bronce) es:
- Tipo de membresía.

## Servicio
Esta entidad **principal** representa cada uno de los servicios que ofrece ReparaTodo en su catálogo. Los servicios tienen un tipo y usan herramientas o repuestos. Este servicio tiene los siguientes atributos:

- Código del servicio (Clave primaria)
- costo

## Tipo de servicio
Esta entidad *secundaria* complementa la entidad Servicio y representa el tipo de servicio que ofrece el local. Sus atributos son los siguientes:

- Código de tipo de servicio (Clave primaria)
- Nombre del tipo de servicio

## Proveedor:
Esta entidad **primaria** representa cada una de las empresas que abastecen a ReparaTodo de herramientas y/o repuestos. Los proveedores abastecen el inventario de herramientas y/o repuestos. Sus atributos son los siguientes:
- NIT de proveedor (Clave primaria)
- Número de cuenta de proveedor
- Dirección de proveedor
- Numero telefónico
- Ciudad

# Resumen de Entidades:
La siguiente tabla resume las entidades y representa sus relaciones con otras entidades mediante la columna "Entidades de relación". De esta forma se completa la información para cada entidad y se estructura el modelo.

| Entidad | Clave primaria | Entidades de relación |
|----------|----------|----------|
| Suministro    |  Código suministro | Categoría, Proveedor, Servicio   |
| Categoría    | Código categoría   | Suministro   |
| Cliente   | Identificación civil   | Membresía, Dispositivo, Servicio  |
| Dispositivo| Numero de serie  | Cliente   |
| Membresía |    | Cliente   |
| Servicio| Código servicio  | Tipo Servicio, Cliente, Suministro  |
| Tipo de Servicio | Código tipo   | Servicio  |
| Proveedor | NIT   | Suministro  |

# Convención de manejo de atributos
- Los códigos de registro que no dependen de factores externos son de tipo CHAR(3), su estructura será números de 3 dígitos en orden ascendente.
- Los números telefónicos son de tipo CHAR(10)
- Los atributos de texto tipo párrafo (Tales como descripción, averías, estado, etc) son de tipo VARCHAR(255)
- Los atributos de texto tipo frase (Tales como nombre, dirección, ciudad, etc) son de tipo VARCHAR(100)
- Los atributos numéricos que pueden ser decimales (como el precio, por ejemplo= son de tipo NUMERIC(9,2)
- Los atributos numéricos no decimales (como alguna cantidad) son de tipo NUMERIC(9,0)
- Los atributos de fechas son de tipo DATE.

De modo que el resumen de atributos es el siguiente:

| Atributo | Entidad | Tipo de dato |
|----------|----------|----------|
| Descripción    | Suministro   | VARCHAR(255)  |
| Cantidad disponible    | Suministro  | NUMERIC(9,0)   |
| Nombre   | Suministro   | VARCHAR(100)   |
| Estado | Suministro   | VARCHAR(255)   |
| Nombre Categoría | Categoría | VARCHAR(100)   |
| Descripción | Categoría | VARCHAR(255)   |
| Código | Categoría | CHAR(3)   |
| Identificación | Cliente| CHAR(10)   |
| Dirección de domicilio | Cliente | VARCHAR(255)   |
| Nombre completo | Cliente | VARCHAR(100)   |
| Teléfono | Cliente | VARCHAR(10)   |
| Email | Cliente | VARCHAR(255)   |
| Modelo | Dispositivo | VARCHAR(100)   |
| Marca | Dispositivo | VARCHAR(100)   |
| Averías | Dispositivo | VARCHAR(255)   |
| Tipo membresía | Membresía | VARCHAR(255)   |
| Código | Servicio | CHAR(10)   |
| Costo | Servicio| NUMERIC(9,2)   |
| Código | Tipo servicio| CHAR(3)   |
| Nombre | Tipo servicio| VARCHAR(100)   |
| NIT | Proveedor | CHAR(10)   |
| Numero Cuenta| Proveedor | CHAR(20)   |
| Dirección | Proveedor | VARCHAR(100)   |
| Ciudad | Proveedor | VARCHAR(100)   |
| Teléfono | Proveedor | VARCHAR(10)   |


