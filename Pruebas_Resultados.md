# **Pruebas y Resultados**

## **1. Desafíos Iniciales y Planificación**
El desarrollo de la red para la familia de Anita Pérez presentó diversos retos desde su fase inicial. Como equipo, la primera dificultad radicó en la **definición de la topología de red** más adecuada para garantizar una comunicación eficiente entre los dispositivos domésticos y los servicios en línea. Durante la **primera reunión de trabajo**, se evaluaron distintas configuraciones, considerando tanto **el número de dispositivos como los servicios requeridos**.

Inicialmente, se planteó una solución con **dos servidores independientes**:
- **Servidor DNS**, encargado de la resolución de nombres de dominio.
- **Servidor Web**, que simularía el acceso a Netflix.

Sin embargo, tras una evaluación técnica y operativa, identificamos que esta configuración **aumentaba la complejidad de la red** y la gestión de los servicios. Como resultado, en la **segunda reunión**, decidimos **unificar ambos servicios en un solo servidor**, simplificando así la arquitectura sin comprometer la funcionalidad.

## **2. Definición de Direccionamiento IP y Protocolos**
En la **tercera reunión**, se definieron las **direcciones IP de los dispositivos** y los **protocolos de comunicación**. Se optó por un **esquema de direccionamiento dinámico** utilizando **DHCP**, lo que permitió que los dispositivos obtuvieran su configuración de red de manera automática. Además, se estableció la siguiente estructura:

- **Router (Gateway Predeterminado):** `192.168.0.1`
- **Rango de IPs asignadas por DHCP:** `192.168.0.100 - 192.168.0.200`
- **Servidor (Netflix.com):** `208.67.220.1`
- **Servidor DNS:** `208.67.220.220`
- **Protocolos Implementados:**
  - **TCP/IP:** Base de la comunicación en la red.
  - **HTTP/HTTPS:** Para acceso a la web de Netflix.
  - **DNS:** Resolución de nombres de dominio.
  - **Ethernet y WiFi:** Conexión por cable e inalámbrica.

## **3. Principales Problemas y Soluciones**
### **3.1 Conectividad entre el Servidor y los Dispositivos**
Uno de los mayores desafíos fue lograr que los dispositivos de la red local **se conectaran correctamente al servidor de Netflix**. Inicialmente, experimentamos fallos en la comunicación debido a la configuración del servidor y a errores en la asignación de direcciones IP. Para resolverlo:
- Se verificó la configuración del **servidor web y DNS** para asegurar que respondiera correctamente a las peticiones de los dispositivos.
- Se ajustaron las reglas de **enrutamiento en el router** para que el tráfico saliera correctamente hacia el servidor.
- Se realizó una serie de pruebas de conectividad, como **pings y trazas de ruta**, para identificar puntos de falla en la transmisión de paquetes.

### **3.2 Desarrollo de la Web de Ejemplo**
Otro reto significativo fue la creación del **sitio web de prueba de Netflix**, ya que no contábamos con una referencia clara sobre cómo diseñarlo. entonces se decidió optimizar este trabajo:
- **Se investigaron soluciones automatizadas** que permitieran generar una web funcional de manera más rápida.
- Se decidió **utilizar una Inteligencia Artificial** para generar un sitio web de prueba basado en la interfaz de Netflix.
- Finalmente, la IA proporcionó una versión optimizada del sitio, lo que permitió validar la funcionalidad del servidor y probar la comunicación desde los dispositivos de la red.

## **4. Validación y Pruebas Finales**
Para asegurar el correcto funcionamiento de la red, se realizaron diversas pruebas de conectividad y servicios:

### **4.1 Pruebas de Red**
- Se utilizó el comando `ping` para comprobar la **conectividad entre los dispositivos y el servidor**.
- Se revisaron las **tablas de enrutamiento** del router para verificar la correcta transmisión de paquetes.

### **4.2 Pruebas de Servicios**
- Se accedió al servidor web desde diferentes dispositivos para confirmar que la página de prueba de Netflix cargaba correctamente.
- Se probó el servicio **DNS**, verificando que la resolución del dominio `netflix.com` funcionara sin errores.

## **5. Conclusión**
Tras la implementación y pruebas realizadas, se logró diseñar una red funcional y optimizada para la familia de Anita Pérez. A pesar de los desafíos iniciales en la **planificación de la topología**, la **gestión de servidores** y la **configuración de conectividad**, se alcanzó una solución eficiente, aplicando:

- **Un enfoque iterativo de trabajo en equipo** con tres reuniones clave.
- **Pruebas técnicas para validar la conectividad y servicios**.
- **Optimización mediante herramientas de automatización**, como IA para la creación del sitio web de prueba.

Finalmente, la red diseñada permite a los dispositivos del hogar **navegar en Internet de manera estable y acceder sin problemas a servicios en línea como Netflix**. Este proceso no solo fortaleció el conocimiento técnico del equipo, sino que también demostró la importancia de la investigación y el trabajo colaborativo en la resolución de problemas de red. 