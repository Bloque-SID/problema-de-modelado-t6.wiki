# Caso de estudio: Repara Todo

“Repara Todo” es una empresa de reparación de dispositivos electrónicos (mayormente celulares) que lleva a cabo el registro de sus operaciones mediante el uso del software “Excel” de Microsoft. La empresa está creciendo últimamente y requiere de una base de datos para almacenar la información vinculada a las reparaciones de dispositivos, la compra de repuestos para dispositivos y el inventario de implementos (herramientas, repuestos). La siguiente información alude a la forma en que estos procesos se dan y la información que debe registrarse de cada uno:
 
## Reparaciones de dispositivos (Encargo):
En el momento en el que un cliente llega al local, si se determina que el dispositivo tiene algún arreglo, es necesario guardar ciertos datos personales para mantener contacto con el cliente y tener esta información en cuenta para futuras reparaciones. Se le solicita al cliente: el nombre, apellidos, teléfono, correo electrónico y dirección de domicilio. Además de los datos personales, se registra la fecha y hora en que se deja el dispositivo en el local. De este último se registra la marca, el modelo, número de serie, los datos de las reparaciones que requiere el dispositivo. Se registra, además, el costo total de la reparación y, finalmente, el identificador único de cada reparación.  

## Compra de suministros y herramientas:
Para llevar a cabo las reparaciones por encargo de los dispositivos, se necesitarán herramientas y suministros específicos, como destornilladores, pantallas, pinzas, baterías, etc. La empresa tiene varios proveedores, y, de acuerdo con la tenencia (o no) de los insumos, así mismo se seleccionará algún proveedor en particular para la compra. De cada proveedor se lleva registro de los suministros que proporciona a la empresa (solo aquellos que han sido adquiridos hasta el momento). Adicionalmente, la empresa registra la siguiente información sobre los proveedores: NIT, nombre de empresa proveedora, número de cuenta bancaria para hacer los pagos, dirección, ciudad y teléfono de contacto. El registro de compra de un insumo a un proveedor contiene el NIT de la empresa proveedora, fecha de compra del insumo y el valor total de la compra.
 
## Inventario de herramientas y suministros:
Este inventario se actualiza cuando varía la cantidad de insumos disponibles, ya sea por compras, usos, o desgaste. Luego de recibir los suministros por parte de los proveedores, se guarda de cada insumo: el nombre, código, estado (Buen estado, dañado), descripción, cantidad disponible. Los insumos se catalogan por categorías a criterio de la empresa.

Como incentivo para atraer más clientes, el dueño está pensando en hacer un sistema de sorteo de membresías, las cuales tendrán 4 categorías con distintos beneficios: la membresía de platino le otorga al titular descuentos del 18% en todos los servicios. La membresía de oro le otorga al titular descuentos del 14% en todos sus servicios. La membresía de plata le otorga al titular un descuento del 8% en todos los servicios de ReparaTodo. La membresía de bronce le otorga al titular un descuento del 5%.

El anterior ejemplo es original de los estudiantes
