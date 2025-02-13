# **Modelos y Portocolos de la Red**

## 1. Modelo TCP/IP

Este modelo es la plantilla que nos permite guiarnos en cómo los datos se deben tranmitir desde los dispositivos que usura o se encontraran activos en el hogar de Ana, para que puede abquirir el servisio de Netflix.

### a. Capa Fisica 

La capa es responsable de la transmisión a través del medio fisico,por ende, debemos asegurarnos que las señales lleguen a los disposivitos,para ello hacemos uso de las siguientes tecnologias:

* Cable de cobre
* Cable coaxial 
* Señal inalámbrica

### b. Capa de Enlace de Datos

La capa nos permite proporcionar un direccionamiento fisico (MAC) con el fin de mantener la detección de errores y el contro de acceso en el medio, lo cual, nos permite asegurar que las tramas lleguen al nodo correcto en la red local.Como protocolos usamos el Ethernet (IEEE 802.3).

### c. Capa de Red

En esta capa trabajamos en las direcciones logica IP con el objetivo de determinar las rutas para el envio de paquetes entre la LAN de Ana y los servidores de Netflix en Internet;siento esto muy importante para que nuestra solicitud llegue a su destino y despueste abquirir una respuesta.Tambien como detalle decidimos dejar configurado nuestro router con el protocolo DHCP que nos permite proporcionar automáticamente un host de protocolo de internet (IP) con su dirección IP.

### d. Capa de Transporte

En esta capa solo tenemos conocimiento que permite gestionar las sesiones de comunicación,el control de flujo de datos y asegurar que los segmentos llegen completos y en orden al destino.

### e. Capa de Aplicación

Para la situación trabajada se hace necesario proporcionar interfaces para que las aplicaciones del usuario en este caso Ana interactue con la red para gestionar la comunicación entre dispositivos y servidores;por lo cual se vio la necesidad de usar los siguientes protocolos:

* HTTP
* DNS
* DHCP



