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




