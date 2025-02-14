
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

## Funcionamiento del DNS y DHCP en la Red
### DHCP (Protocolo de Configuración Dinámica de Host)
El router WRT300N actúa como servidor DHCP, asignando automáticamente direcciones IP a los dispositivos conectados en la red local. Al momento de la conexión, cada dispositivo envía una solicitud DHCP, a la cual el router responde con una oferta de IP dentro del rango disponible. Además de la IP, el router también proporciona la dirección de la puerta de enlace (192.168.0.1) y la dirección de un servidor DNS.

Los dispositivos en la red doméstica, como la Computadora de casa, el Celular de Anita y la Laptop de Anita, están configurados para obtener su configuración de red mediante DHCP, lo que facilita la administración sin necesidad de configurar direcciones IP manualmente.

### DNS (Sistema de Nombres de Dominio)
El DNS es el servicio encargado de traducir nombres de dominio en direcciones IP. En esta red, el router WRT300N asigna a los dispositivos la dirección de un servidor DNS, permitiéndoles resolver nombres como www.netflix.com a una dirección IP real.

El servidor de Netflix, tiene un DNS configurado en 208.67.220.220, lo que le permite resolver nombres de dominio correctamente.

Cuando un usuario en la red doméstica intenta acceder a un sitio web, el dispositivo consulta al servidor DNS para obtener la dirección IP correspondiente, permitiendo la comunicación con servidores externos en Internet.
