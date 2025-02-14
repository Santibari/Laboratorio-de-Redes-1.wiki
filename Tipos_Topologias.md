# Topología de Red Utilizada

Se analizo la problemática propuesta en el laboratorio acerca de la red de Anita Pérez y su familia.
Se opto por una topología tipo estrella, debido a que esta es la mejor para una red LAN de casa que no hará uso de muchos dispositivos.
* El router centraliza la conectividad, permitiendo tanto conexiones por cable como inalámbricas.
* El modem actúa como el enlace con el proveedor de Internet, conectando la red doméstica con la infraestructura global.

![image](https://github.com/user-attachments/assets/8c74c90b-71a8-428f-aac9-ce1174b9a377)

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



### c. Tipos de Redes

* LAN - Se hace uso del router con el objetivo de crear una red doméstica que interconecta los dispositivos locales en este caso son : PC, Laptop, Smartphone.
* WLAN - Se usa para tener a disposición una tecnologia inalámbrica (Wi-Fi).