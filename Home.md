# BioShakerV5 – Wiki

Bienvenido a la documentación oficial del **BioShakerV5**.  Aquí encontrarás guías de uso para el usuario final, instrucciones de conexión a la red y una visión general de la arquitectura interna del firmware.  Todas las secciones están escritas en español.

## Introducción

El BioShaker es un dispositivo basado en ESP32 diseñado para agitar muestras a una velocidad constante.  El sistema dispone de una pantalla LCD y un **encoder rotativo** para la interacción local y permite el control remoto a través de una interfaz web.  La arquitectura del firmware se ha implementado siguiendo un enfoque modular con **FreeRTOS**, lo que permite que cada subsistema (interfaz de usuario, control del motor y servidor web) funcione de forma independiente【895969059124239†L15-L34】.  A continuación encontrarás toda la información necesaria para poner en marcha y sacar el máximo provecho a tu BioShaker.

## Estructura del Proyecto

El código fuente del BioShaker se divide en varios módulos, cada uno con responsabilidades bien definidas【895969059124239†L15-L34】.  La siguiente tabla resume los módulos principales:

| Módulo                           | Responsabilidad principal                                           |
|---------------------------------|---------------------------------------------------------------------|
| **`src/main.cpp`**              | Punto de entrada de la aplicación; inicializa los módulos y crea las tareas de FreeRTOS. |
| **`lib/motor_control`**         | Control del motor paso a paso (generación de pulsos, rampa de aceleración, lectura de RPM objetivo)【895969059124239†L15-L34】. |
| **`lib/ui_manager`**            | Gestión de la interfaz de usuario (máquina de estados para la LCD y manejo del encoder)【895969059124239†L15-L34】. |
| **`lib/wifi_manager`**          | Implementa el servidor web y gestiona la conexión Wi‑Fi (modo AP y modo STA)【895969059124239†L60-L82】. |
| **`lib/shared_logic`**          | Define variables y funciones compartidas entre módulos; utiliza un mutex (`rpmMutex`) para proteger las variables compartidas `targetRpm` y `currentRpm`【895969059124239†L60-L82】. |

### Concurrencia

El firmware usa **FreeRTOS** para ejecutar múltiples tareas: una tarea controla el motor y otra gestiona la interfaz de usuario.  Ambas tareas acceden a variables compartidas (`targetRpm` y `currentRpm`) protegidas por un mutex llamado `rpmMutex`【895969059124239†L60-L82】.  Este mecanismo garantiza que la velocidad del motor pueda actualizarse de forma segura desde la interfaz de usuario o la interfaz web sin producir condiciones de carrera.

## Guía de Inicio Rápido

Empieza a usar tu BioShaker en unos pocos minutos siguiendo estos pasos【775936090742157†L5-L29】:

1. **Conecta y enciende**: enchufa el cable de alimentación.  La pantalla LCD se encenderá y mostrará un mensaje de bienvenida.
2. **Ajusta la velocidad**: gira la rueda del encoder para navegar por los menús y pulsa el botón para seleccionar.  En la opción **“Ajustar RPM”**, gira la rueda para fijar la velocidad deseada y pulsa de nuevo para confirmar【775936090742157†L14-L27】.
3. **Detén el motor**: desde el menú selecciona **“Detener Motor”** y pulsa el botón.  El motor se detendrá inmediatamente【775936090742157†L29-L36】.

Para funciones más avanzadas (como conectar el dispositivo a una red Wi‑Fi) consulta las secciones siguientes.

## Manual de Usuario

Esta sección detalla todas las opciones disponibles tanto en la interfaz física como en la interfaz web【106671337621120†L0-L33】.

### Interfaz Física (LCD y Encoder)

La pantalla principal muestra el estado del dispositivo: en la línea superior se indica el modo de conexión (AP o STA) y, en la inferior, las RPM actuales y el objetivo.  Para abrir el menú, pulsa el botón del encoder; gira la rueda para navegar y vuelve a pulsar para seleccionar【106671337621120†L9-L17】.

Las opciones del menú son:

* **Ajustar RPM**: permite fijar la velocidad de agitación【106671337621120†L13-L15】.
* **Detener Motor**: detiene inmediatamente el motor【106671337621120†L13-L15】.
* **Configurar WiFi / Desconectar WiFi**: conecta el BioShaker a una red guardada o desconéctalo de la red actual【106671337621120†L15-L16】.
* **Idioma**: cambia el idioma entre español e inglés【106671337621120†L17-L18】.
* **Volver**: cierra el menú y regresa a la pantalla principal【106671337621120†L17-L18】.

### Interfaz Web

Una vez que el BioShaker esté conectado a tu red (ver sección siguiente), introduce la dirección IP del dispositivo en un navegador web【106671337621120†L20-L24】.  La interfaz web ofrece tres vistas según el estado de la conexión:

* **Modo Conectado (STA)**: muestra las RPM en tiempo real, el modo de conexión y la IP.  También incluye controles para modificar la velocidad y detener el motor.

  ![Interfaz Web – Conectado](https://raw.githubusercontent.com/knario133/BioShakerV5/main/docs/screenshots/web-ui-connected.png)

* **Modo de Configuración (AP)**: cuando el dispositivo no está conectado a ninguna red, entra en modo AP y la interfaz muestra “MODO AP” parpadeando【106671337621120†L35-L40】.

  ![Interfaz Web – Modo AP](https://raw.githubusercontent.com/knario133/BioShakerV5/main/docs/screenshots/web-ui-ap-mode.png)

* **Estado Desconectado**: si el navegador no logra comunicarse con el dispositivo (por ejemplo, fuera de rango), verás un mensaje de advertencia【106671337621120†L45-L48】.

  ![Interfaz Web – Desconectado](https://raw.githubusercontent.com/knario133/BioShakerV5/main/docs/screenshots/web-ui-disconnected.png)

#### Controles disponibles

* **Slider de velocidad y campo numérico**: permiten seleccionar las RPM deseadas【106671337621120†L53-L56】.
* **Botón “Modificar Velocidad”**: envía la nueva velocidad al BioShaker【106671337621120†L53-L55】.
* **Botón “Detener Motor”**: detiene el motor【106671337621120†L53-L55】.
* **Botón “Configurar Conexión WIFI”**: abre la página para seleccionar y guardar una red Wi‑Fi【106671337621120†L53-L56】.

## Conexión a la Red Wi‑Fi

Para controlar tu BioShaker desde cualquier dispositivo en la misma red, sigue esta guía【117222827877243†L16-L37】:

1. **Activa el modo de configuración**: si el BioShaker no se conecta automáticamente a una red guardada, entrará en modo AP de forma automática; también puedes activarlo desde el menú seleccionando **“Configurar WiFi”**【117222827877243†L5-L15】.
2. **Conéctate al punto de acceso**: busca redes Wi‑Fi disponibles y conecta tu dispositivo a **`BioShaker_XXXX`** usando la contraseña `bioshaker`【117222827877243†L16-L23】.
3. **Accede a la interfaz web**: abre un navegador web e introduce `192.168.4.1`【117222827877243†L23-L27】.
4. **Configura tu red**: en la página “Configurar Conexión WIFI” selecciona tu red, introduce la contraseña y guarda los cambios【117222827877243†L29-L35】.  El BioShaker se reiniciará y se conectará a la red indicada.  La pantalla LCD mostrará la nueva dirección IP【117222827877243†L36-L38】.

## Solución de Problemas (FAQ)

Respuestas a los problemas más comunes【673604692089822†L0-L31】:

* **La pantalla LCD no se enciende**: comprueba que el cable de alimentación esté bien conectado【673604692089822†L4-L8】.
* **El motor no gira**: asegúrate de que el valor de RPM no sea cero; también puedes detener el motor desde el menú y volver a fijar las RPM【673604692089822†L9-L13】.
* **No puedes conectarte a la red del BioShaker (Modo AP)**: la contraseña correcta es `bioshaker`【673604692089822†L15-L18】.
* **El BioShaker no se conecta a tu red Wi‑Fi**: verifica que la contraseña sea correcta y que el dispositivo esté dentro del rango del router【673604692089822†L20-L24】.
* **La interfaz web muestra “ESP32 no accesible”**: significa que el navegador no puede comunicarse con el BioShaker; asegúrete de estar conectado a la misma red que el dispositivo【673604692089822†L26-L30】.

Si tu problema no está en esta lista, ponte en contacto con el desarrollador para obtener asistencia adicional【673604692089822†L29-L31】.

## Resumen de la Arquitectura del Firmware

El firmware del BioShaker está diseñado de forma modular y multitarea【895969059124239†L15-L34】.  Los módulos se comunican a través de variables compartidas protegidas por un mutex (`rpmMutex`) y se ejecutan en tareas independientes para la interfaz de usuario y el control del motor【895969059124239†L60-L82】.  El servidor web expone una API REST con endpoints como:

* **`/status`** – devuelve el estado actual del dispositivo.
* **`/rpm`** – permite consultar y modificar la velocidad de agitación.
* **`/stop`** – detiene el motor【895969059124239†L60-L82】.
* **`/scan`** – devuelve un listado de redes Wi‑Fi disponibles【895969059124239†L60-L82】.
* **`/saveWifi`** – guarda las credenciales de una red Wi‑Fi y reinicia el dispositivo para conectarse【895969059124239†L60-L82】.

La estructura modular facilita el mantenimiento y la incorporación de nuevas funcionalidades; si deseas modificar o ampliar el firmware, consulta el archivo [`ARQUITECTURA.md`](https://github.com/knario133/BioShakerV5/blob/main/docs/ARQUITECTURA.md) en el repositorio【895969059124239†L15-L34】.

## Compilación y Pruebas

Para compilar el firmware, utiliza [PlatformIO](https://platformio.org/) dentro de VS Code.  Clona el repositorio, abre el proyecto en VS Code y ejecuta el comando `Build`.  Se generará el binario listo para flashear en el ESP32.  Los tests se encuentran en el directorio `tests/`; puedes ejecutarlos mediante `pio test` o integrarlos en tu flujo de CI.

## Contribuciones

¡Las contribuciones son bienvenidas!  Si encuentras un fallo o deseas añadir una nueva funcionalidad, abre un *issue* o un *pull request* en GitHub.  Asegúrate de seguir las normas de estilo existentes y de aportar una descripción clara de los cambios propuestos.  Para orientación adicional consulta el archivo `CONTRIBUTING.md` si está disponible.
