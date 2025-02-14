# Red Diseñada

De acuerdo con la problemática planteada, se ha diseñado e implementado una red doméstica que permite la conexión de Anita Pérez y su familia a Netflix mediante la simulación en CISCO Packet Tracer. Esta red está compuesta por diferentes elementos de red, organizados en nodos terminales y nodos intermedios, garantizando una comunicación eficiente y estable. La imagen de la red se encuentra a continuación: 

![image](https://github.com/user-attachments/assets/19cbf52b-57f2-4e7a-ae20-3e4ad824395d)


# **Elementos de la Red**
## 1. Componentes Físicos
### a. Nodos Terminales
Los nodos terminales representan los dispositivos finales que una persona o familia utilizaría en su hogar para conectarse a internet y acceder a servicios en línea. En este caso, se han seleccionado los siguientes:

* Smartphone (Celular de Anita) – Permite la conexión a la red a través de Wi-Fi 
* PC (Computadora de la casa) – Dispositivo de escritorio utilizado para acceder a internet 
* Laptop (Computadora de Anita) – Ordenador portátil que se conecta a la red mediante Wi-Fi 
### b. Nodos Intermedios

Los nodos intermedios permiten la comunicación entre los dispositivos terminales y la red externa (internet). En este diseño, se han utilizado los siguientes:

* Router – Dispositivo encargado de gestionar y dirigir el tráfico de datos dentro de la red local, además de permitir la conexión con internet.
* Módem – Convierte señales digitales en analógicas y viceversa, facilitando la conexión de la red doméstica con el proveedor de servicios de internet

### c. Medios de Transmición

* Cable Cobre Directo - Utilizado entre la PC y el reouter, asi como entre el router y el módem con el objetivo de proporcionar conectividad entre los nodos.
* Cable Coaxial - Se hace uso como medio de transmisión entre el módemy la red del proveedor (Cloud-PT) el cual ofrece un enlace fisico.
* Wi-fi o WLAN - Lo usamos para la Lapto y el Smartphone para tener accesibilidad a la navegación con internet.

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




