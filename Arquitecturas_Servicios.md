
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
