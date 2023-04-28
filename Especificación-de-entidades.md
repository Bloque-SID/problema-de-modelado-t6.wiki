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

- Identificación
- Dirección de domicilio
- Nombre completo
- Teléfono
- Email

## Dispositivo
Esta entidad débil representa el dispositivo que posee el cliente que asiste al local por una avería. Sus atributos son los siguientes:

- Número de serie
- Modelo de dispositivo
- Marca de dispositivo
- Averías

## Membresías
Esta entidad débil representa el tipo de membresía que tiene un cliente. Esta membresía no puede ser comprada, por lo que no tiene un valor de costo. Por ende su único atributo (el cual varía entre Oro, Plata, Bronce) es:
- Tipo de membresía.

## Servicio
Esta entidad **principal** representa cada uno de los servicios que ofrece ReparaTodo en su catálogo. Este servicio tiene los siguientes atributos:

- Id del servicio (Clave primaria)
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

#Resumen de Entidades:


