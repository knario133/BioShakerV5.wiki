# BioShakerV5 – Wiki

## Introducción

BioShakerV5 es el firmware de un agitador de laboratorio basado en un microcontrolador **ESP32**.  Está diseñado para controlar un motor paso a paso que agita muestras a velocidades definidas y ofrece al usuario tanto una interfaz física con pantalla LCD y codificador rotativo como una interfaz web accesible vía Wi‑Fi.  El proyecto está pensado para ser sencillo de compilar y desplegar usando la plataforma **PlatformIO** y proporciona pruebas nativas para su lógica de negocio.

## Características

- **Control de velocidad (RPM):** permite fijar la velocidad de agitación mediante un motor paso a paso.
- **Interfaz de usuario física:** emplea una pantalla LCD y un codificador rotativo con pulsador para navegar por menús y seleccionar opciones.
- **Interfaz web remota:** a través de una red Wi‑Fi el dispositivo expone una página web para monitorizar el estado del agitador y ajustar parámetros remotamente.
- **Conectividad Wi‑Fi flexible:** el ESP32 puede funcionar como punto de acceso (AP) para configuración inicial o conectarse a una red existente (STA) para su uso habitual.

## Estructura del proyecto

El código está dividido en módulos con responsabilidades claras:

| Ruta/Módulo             | Descripción                                                                            |
|------------------------|----------------------------------------------------------------------------------------|
| `src/main.cpp`         | Punto de entrada de la aplicación.                                                     |
| `lib/motor_control`    | Lógica de control del motor paso a paso (dependiente del hardware).                    |
| `lib/ui_manager`       | Administración de la interfaz de usuario (LCD + codificador).                         |
| `lib/wifi_manager`     | Gestión de la conectividad Wi‑Fi y servidor web (dependiente de hardware).            |
| `lib/shared_logic`     | Lógica de negocio reutilizable e independiente del hardware.                           |
| `src/config.h`         | Configuración global del proyecto.                                                     |
| `test/test_native`     | Pruebas unitarias de la lógica de negocio que se ejecutan sin hardware.               |

## Compilación

Para compilar el firmware para **ESP32** se utiliza PlatformIO:

1. **Clona** este repositorio.
2. Abre el proyecto en **Visual Studio Code** con la extensión de PlatformIO.
3. Conecta tu ESP32 mediante USB y haz clic en el botón **“Upload”** de PlatformIO.

Esto generará y cargará el firmware en el microcontrolador.  El archivo `platformio.ini` contiene la configuración de compilación y las bibliotecas necesarias.

## Ejecución de pruebas

El proyecto incluye pruebas nativas para verificar la lógica de negocio sin necesidad de hardware.  Las pruebas requieren **Python 3.11 o superior**.  Para ejecutarlas:

1. Instala la interfaz de línea de comandos de PlatformIO:

   ```sh
   python -m pip install --upgrade platformio
   ```
2. Ejecuta las pruebas nativas desde la raíz del repositorio:

   ```sh
   python -m platformio test -e native
   ```

## Integración continua

El repositorio utiliza **GitHub Actions** para ejecutar automáticamente las pruebas nativas en cada `push` y en cada solicitud de extracción.  El estado de las pruebas se muestra en la pestaña *Actions* de GitHub.

## Manual de Usuario

El manual de usuario explica el funcionamiento básico del dispositivo:

### Encendido

1. Conecta el BioShaker a una fuente de alimentación.
2. La pantalla LCD se encenderá y mostrará el logotipo de BioShaker.

### Interfaz de usuario

La interacción se realiza con un **codificador rotativo**:

- **Girar** el codificador permite navegar por los menús o ajustar valores.
- **Pulsar** el codificador selecciona la opción resaltada o confirma un valor.

### Menú principal

El menú principal incluye las siguientes opciones:

| Opción         | Descripción                                                                   |
|---------------|-------------------------------------------------------------------------------|
| **Ajustar RPM** | Fija la velocidad de agitación deseada.                                      |
| **Detener Motor** | Detiene inmediatamente el motor.                                             |
| **Configurar WiFi** | Configura la conexión Wi‑Fi para control remoto.                          |
| **Idioma**       | Cambia el idioma de la interfaz entre español e inglés.                     |
| **Volver**       | Regresa a la pantalla principal.                                            |

### Conexión WiFi

Para configurar el acceso remoto:

1. En el menú principal, selecciona **Configurar WiFi**.
2. El BioShaker crea un punto de acceso llamado `BioShaker_xxxx`; la contraseña por defecto es `bioshaker`.
3. Conéctate a esta red desde un teléfono o ordenador.
4. Abre un navegador y ve a `192.168.4.1`.
5. Desde la interfaz web resultante, selecciona la red Wi‑Fi local y proporciona su contraseña para conectar el dispositivo a tu red doméstica.

### Interfaz web

Una vez conectado a tu red Wi‑Fi, puedes acceder a la interfaz web del BioShaker introduciendo su dirección IP local en el navegador.  Desde allí es posible:

- Ver el estado actual del agitador (RPM actuales y objetivo).
- Ajustar la velocidad de agitación.
- Detener el motor.

## Contribuciones

Las contribuciones son bienvenidas.  Si deseas proponer mejoras o reportar problemas, abre un **issue** en GitHub y discute tus cambios antes de enviar una solicitud de extracción.  Para contribuir código, asegúrate de ejecutar las pruebas nativas y de que estas pasen exitosamente antes de crear tu *pull request*.
