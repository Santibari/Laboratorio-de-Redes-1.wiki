# **Modelos y Portocolos de la Red**

## 1. Modelo TCP/IP

Este modelo es la plantilla que nos permite guiarnos en cómo los datos se deben tranmitir desde los dispositivos que usura o se encontraran activos en el hogar de Ana, para que puede abquirir el servisio de Netflix.

### a. Capa Fisica 

La capa es responsable de la transmisión a través del medio fisico,por ende, debemos asegurarnos que las señales lleguen a los disposivitos,para ello hacemos uso de las siguientes tecnologias:

* Cable de cobre (Ethernet): para conectar dispositivos como la computadora de casa al router con una conexión estable.
* Cable coaxial: para la comunicación entre el modem y el proveedor de Internet.
* WiFi (Señal inalámbrica): permitiendo la conexión de dispositivos móviles, como el celular y la laptop de Anita.

### b. Capa de Enlace de Datos

En esta capa, se trabaja con la dirección física (MAC) para gestionar el acceso a la red y detectar posibles errores en la transmisión de datos. Se emplean los siguientes estándares y protocolos:

* IEEE 802.3 (Ethernet): para las conexiones por cable.
* IEEE 802.11 (WiFi): para conexiones inalámbricas.

Estos protocolos garantizan que los datos sean enviados de forma estructurada y lleguen correctamente a cada dispositivo de la red local.

### c. Capa de Red

En esta capa se manejan las direcciones IP y el enrutamiento de paquetes, asegurando que los datos viajen entre la red local y los servidores de Netflix en Internet. Se implementaron:

* Direcciones IP asignadas dinámicamente con DHCP, facilitando la configuración de la red sin intervención manual.
* El router como puerta de enlace predeterminada (192.168.0.1), permitiendo la comunicación entre los dispositivos locales y el exterior.
* Manejo de rutas para la correcta entrega de los paquetes, asegurando que las solicitudes de acceso a Netflix lleguen a su destino y las respuestas sean devueltas de manera eficiente.


### d. Capa de Transporte

Esta capa es fundamental para la gestión de sesiones de comunicación y el control de flujo de datos. Se encarga de:

* Garantizar que los segmentos lleguen completos y en el orden correcto.
* Administrar la transmisión de datos sin pérdida de información.
* Proveer confiabilidad en la comunicación entre dispositivos locales y servidores externos.

Se utilizan protocolos como TCP (Transmission Control Protocol) para la transmisión de datos confiable y UDP (User Datagram Protocol) en aplicaciones donde la velocidad es prioritaria, como la reproducción en streaming.

### e. Capa de Aplicación

La capa de aplicación permite la interacción directa de los usuarios con la red a través de distintos servicios. En este caso, se han configurado los siguientes protocolos clave:

* HTTP/HTTPS: para la visualización de contenido web, como el acceso a Netflix.
* DNS: para la resolución de nombres de dominio, permitiendo que los dispositivos traduzcan "netflix.com" en su dirección IP real.
* DHCP: para la asignación automática de direcciones IP a los dispositivos de la red.

Estos protocolos garantizan que Anita y su familia puedan acceder a Internet de manera transparente, automatizada y sin conflictos de red.

## Configuraciones Clave en los Dispositivos

### 1. Configuración del Router (WRT300N)
- IP del router: 192.168.0.1
- Máscara de subred: 255.255.255.0
- Configurado como Gateway predeterminado para los dispositivos locales.

### 2. Configuración del Modem (Cable-Modem-PT)
- Enlace entre la red local y el proveedor de Internet.
- Conexión coaxial con el proveedor de servicios de Internet representado por Cloud-PT.

### 3. Configuración de los dispositivos de Anita
#### PC-PT y Laptop-PT:
- Obtienen la IP dinámicamente por DHCP (192.168.0.X).
- Gateway predeterminado: 192.168.0.1.
- DNS: 208.67.220.220.

#### Celular de Anita (SMARTPHONE-PT):
- Se conecta al router mediante WiFi.
- Usa la misma configuración DHCP.

### 4. Configuración del Servidor de Netflix
- IP Estática: 208.67.220.1.
- Gateway: 208.67.220.1.
- Servidor DNS: 208.67.220.220.
- Servicios HTTP y HTTPS habilitados, lo que permite el acceso a páginas web.

