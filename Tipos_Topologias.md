# Topología de Red Utilizada

Se analizo la problemática propuesta en el laboratorio acerca de la red de Anita Pérez y su familia.
Se opto por una topología tipo estrella, debido a que esta es la mejor para una red LAN de casa que no hará uso de muchos dispositivos.
* El router centraliza la conectividad, permitiendo tanto conexiones por cable como inalámbricas.
* El modem actúa como el enlace con el proveedor de Internet, conectando la red doméstica con la infraestructura global.

![image](https://github.com/user-attachments/assets/8c74c90b-71a8-428f-aac9-ce1174b9a377)

## Elementos de la Red y su Función

### Router (WRT300N)
Este dispositivo actúa como el núcleo de la red doméstica, permitiendo la conexión de dispositivos mediante WiFi y conexión por cable.
- Se configuró con la IP 192.168.0.1, sirviendo como gateway predeterminado para la red local.
- Permite que los dispositivos obtengan sus direcciones IP a través de DHCP.

### Modem (Cable-Modem-PT)
- Se encarga de conectar la red doméstica a Internet a través de un cable coaxial.
- Está conectado a la nube (Cloud-PT), que representa el servicio de Internet.

### Cloud-PT (Internet)
- Simula el servicio de Internet y está conectado al servidor de Netflix (Server-PT).
- Se configuró con una conexión DSL.

## Dispositivos de la Familia

### Computadora de casa (PC-PT)
- Conectada al router mediante un cable de cobre.
- Configurada con DHCP, obteniendo su IP dinámicamente del router.

### Celular de Anita (SMARTPHONE-PT)
- Conectado por WiFi al router.
- También configurado con DHCP, recibiendo automáticamente la dirección IP y DNS.

### Laptop de Anita (Laptop-PT)
- Conectada por WiFi al router.
- También obtiene su configuración de red automáticamente por DHCP.

### Servidor de Netflix (Server-PT)
- Se encuentra en Internet y está configurado con una IP estática (208.67.220.1).
- Usa un servidor DNS 208.67.220.220.
- Tiene servicios HTTP y HTTPS habilitados para simular la conexión con la plataforma de streaming.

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

## Explicación del Flujo de Datos en la Red

### Conexión de dispositivos al router
- La PC de casa se conecta al router mediante cable de cobre.
- La laptop y el celular de Anita se conectan por WiFi.
- Todos los dispositivos obtienen su configuración de red automáticamente a través del servidor DHCP del router.

### Acceso a Internet
1. Cuando un dispositivo, por ejemplo, la laptop de Anita, intenta acceder a Netflix, su solicitud viaja a través del router hacia el modem.
2. El modem reenvía la solicitud a Cloud-PT (Internet).
3. La nube redirige la solicitud al servidor de Netflix, que responde con la página web o el servicio solicitado.

### Respuesta del Servidor
1. El servidor de Netflix procesa la solicitud y envía la respuesta de vuelta a través de la misma ruta, hasta llegar al dispositivo de Anita.
