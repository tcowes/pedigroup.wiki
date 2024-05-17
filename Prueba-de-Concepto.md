# Casos de uso
![image](https://github.com/tcowes/pedigroup/assets/102646749/88b0b134-2289-4306-a622-4ce9909904f5)

# Armar un pedido de comida
* Un usuario desde un grupo de Telegram le manda un mensaje al bot para armar un pedido.
* El bot indica a los usuarios como tienen que hacer para registrar los pedidos individuales.
* Cada usuario realiza su pedido al bot.
* Una vez el bot recibe todos los pedidos, vuelve al chat del grupo para visualizar el pedido completo.

# Diagrama de arquitectura
                              |              BACKEND                |
![image](https://github.com/tcowes/pedigroup/assets/102646749/91489c1c-c2b0-4f54-87b2-eb1563eaa42e)

**Telegram Bot API:**
Es la API de Telegram. Con ella interactuamos y obtenemos los datos necesarios para cargar los pedidos de los usuarios de Telegram que usan nuestra aplicación.

**Empanada:**
Es la clase de modelo utilizada en esta interacción como producto que se puede pedir.

**run_telegram_bot:**
Es el conector entre la API de Telegram y nuestro back.
En este archivo se declaran las formas en que el usuario puede interactuar con el bot y como debe responder el mismo, además de realizar en el backend las tareas necesarias durante el proceso. 

# PPT
[Link](https://docs.google.com/presentation/d/1TFgV80BizUeNQxE8Irb-NFehaomz2Yd4ZnArHCiJxzk/edit#slide=id.g1f543c64803_0_156) a la presentación