# Casos de uso
![image](https://github.com/tcowes/pedigroup/assets/50001475/a13f2dfa-1e64-46b2-8460-7e75976ba75b)

## Visualizar la cantidad total de productos pedidos en un pedido grupal
* Se inicia un pedido de comida en un grupo de Telegram.
* Cada miembro del grupo inicia su pedido individual, seleccionando uno de los restaurantes favoritos del grupo.
* Se finaliza el pedido de comida en el grupo.
* Se visualiza la cantidad total de productos pedidos por todos los usuarios.

## Cancelar pedido individual en curso
* Se inicia un pedido de comida en un grupo de Telegram.
* Cada miembro del grupo inicia su pedido individual, desplegando las opciones de restaurantes favoritos del grupo.
* El usuario puede arrepentirse de realizar el pedido y cancelar en cualquiera de las tres etapas de selección: Restaurant, Producto, Cantidad.

## Cancelar pedido individual ya realizado
* Se inicia un pedido de comida en un grupo de Telegram.
* Cada miembro del grupo inicia su pedido individual, desplegando las opciones de restaurantes favoritos del grupo.
* El usuario realiza un pedido de un producto de un restaurant.
* El usuario se arrepiente del pedido realizado y en lugar de modificarlo, lo cancela.

## Visualizar la cantidad total de productos y el precio estimado de un pedido individual
* Se inicia un pedido de comida en un grupo de Telegram.
* Una vez finalizado el pedido individual se visualiza la cantidad de productos pedida y el precio estimado para que cada usuario sepa cuanto puede llegar a gastar.

##
## Testing e2e
Para poder ejecutar las pruebas de testing con Telegram se debe añadir un chromedriver.exe en la carpeta /test_e2e (o modificar la linea 9 del archivo test_e2e.py para que use su navegador favorito, por ejemplo firefox), el mismo debe ser la versión actual del navegador que se tenga instalado en el equipo.

Para ver la versión actual del navegador se debe ir al apartado Configuración > Acerca de Chrome, se debería ver la siguiente información.

![image](https://github.com/tcowes/pedigroup/assets/102646749/c416c404-db5d-4db6-b3be-315d2fcfde23)

Se recomienda tener actualizado con la versión actual y descargar el driver de la misma desde la siguiente página https://googlechromelabs.github.io/chrome-for-testing/

En el apartado Stable buscar el driver de su Sistema Operativo.

![image](https://github.com/tcowes/pedigroup/assets/102646749/fa3346cf-d7b0-454d-b277-7fe0ba8d59ef)

Pararse dentro de /src y levantar el servidor de Django:
```python manage.py runserver```

Levantar el bot en una terminal separada:
```python manage.py run_telegram_bot```

Una vez se cuenta con el archivo, y con el servidor de Django y el bot levantados, pararse dentro de /test_e2e y ejecutar el comando ```python test_e2e.py```, se deberá loguear manualmente a una cuenta de Telegram durante el proceso y estar en el grupo PediTest, el cual es el utilizado durante las pruebas.