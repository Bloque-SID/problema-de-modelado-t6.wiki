# Entidades del problema

Se identificaron las siguientes entidades:

## Suministro
Esta entidad **primaria** representa las herramientas y/o elementos de reparación que pueda usar ReparaTodo para desempeñar su labor de arreglo de dispositivos. Sus atributos son los siguientes:  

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
Esta entidad **primaria** representa los clientes que poseen un dispositivo que requiere de reparaciones. Sus atributos son los siguientes:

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
Esta entidad **principal** representa cada uno de los servicios que ofrece ReparaTodo en su catálogo. Este servicio tiene los siguientes atributos:

- Código del servicio (Clave primaria)
- costo

## Tipo de servicio
Esta entidad *secundaria* complementa la entidad Servicio y representa el tipo de servicio que ofrece el local. Sus atributos son los siguientes:

- Código de tipo de servicio (Clave primaria)
- Nombre del tipo de servicio

## Proveedor:
Esta entidad representa cada una de las empresas que abastecen a ReparaTodo de herramientas y repuestos. Sus atributos son los siguientes:
- NIT de proveedor (Clave primaria)
- Número de cuenta de proveedor
- Dirección de proveedor
- Numero telefónico
- Ciudad

# Resumen de Entidades:
La siguiente tabla resume las entidades y representa sus relaciones con otras entidades mediante la columna "Claves secundarias". De esta forma se completa la información para cada entidad y se estructura el modelo.

| Entidad | Clave primaria | Claves foráneas |
|----------|----------|----------|
| Suministro    |  Código suministro | Código Membresía   |
| Categoría    | Código categoría   | Cell 6   |
| Cliente   | Identificación civil   | Cell 9   |
| Dispositivo| Numero de serie  | Cell 9   |
| Membresía |    | Cell 9   |
| Servicio| Código servicio  | Cell 9   |
| Tipo de Servicio | Código tipo   | Cell 9   |
| Proveedor | NIT   | Cell 9   |




