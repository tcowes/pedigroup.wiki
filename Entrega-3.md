# Casos de uso
![image](https://github.com/tcowes/pedigroup/assets/50001475/536a8c2b-7b4c-4ed0-bd62-a6f0a3ccf9b1)

## Consultar los últimos 5 pedidos de un grupo
* Se llama al comando /historial_de_pedidos desde un grupo
* El bot muestra los últimos 5 pedidos diferenciados por fecha de pedido

## Consultar los últimos 5 pedidos de un usuario en un grupo
* Se llama al comando /historial_de_pedidos desde un chat individual
* Se selecciona el grupo para el que queremos consultar
* El bot muestra los últimos 5 pedidos hechos por ese usuario en ese grupo, diferenciados por fecha de pedido

## Modificar pedidos finalizados
* Se inicia un pedido de comida en un grupo de Telegram.
* Una vez finalizado el pedido individual se puede modificar tanto la cantidad como el producto seleccionado.

## Modificar pedidos individuales en el momento
* Se inicia un pedido de comida en un grupo de Telegram.
* Cada miembro del grupo inicia su pedido individual, seleccionando uno de los restaurantes favoritos del grupo.
* Se puede iterar entre las selecciones para cambiar de restaurante o producto en el momento.

## Ver precio estimado total
* Se inicia un pedido de comida en un grupo de Telegram.
* Cada miembro del grupo inicia su pedido individual, seleccionando uno de los restaurantes favoritos del grupo.
* Se finaliza el pedido de comida en el grupo.
* Se visualiza el precio estimado total, que representa la suma de todos los precios de los productos añadidos con sus cantidades.