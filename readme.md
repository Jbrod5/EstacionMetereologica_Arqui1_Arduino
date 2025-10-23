# PARTE 1: INSTALACIÓN DE LA PLACA NODEMCU (ESP8266)

El Arduino IDE no incluye soporte nativo para el ESP8266. Debes añadirlo manualmente.

## 1. Añadir el Gestor de URLs Adicionales:

- Ve a Archivo -> Preferencias.

- En el campo "URLs Adicionales de Gestor de Tarjetas", pega la siguiente URL:
http://arduino.esp8266.com/stable/package_esp8266com_index.json

- Si ya tienes otras URLs, sepáralas con una coma (o puedes usar el icono de la ventana al lado del campo).

## 2. Instalar el Core ESP8266:

- Ve a Herramientas -> Placa -> Gestor de Tarjetas...

- En la barra de búsqueda, escribe "esp8266".

- Busca la entrada "esp8266" de "ESP8266 Community".

- Haz clic en el botón "Instalar".

## 3. Seleccionar la Placa NodeMCU:

Una vez instalado, ve a Herramientas -> Placa y selecciona: "NodeMCU 1.0 (ESP-12E Module)".

# PARTE 2: INSTALACIÓN MANUAL DE LIBRERÍAS

Las siguientes librerías deben ser instaladas a través del Gestor de Librerías de Arduino IDE:

## 1. Abrir el Gestor de Librerías:

- Ve a Programa -> Incluir Librería -> Administrar Bibliotecas...

## 2. Librerías Requeridas:

### - 2.1  Para el NodeMCU (Gateway):

- PubSubClient: Necesaria para la comunicación MQTT con Ubidots. (Instala la versión de Nick O'Leary).

- ESP8266WiFi y SoftwareSerial son provistas por el core del ESP8266 que se instaló en la Parte 1.

## - 2.2 Para el Arduino Mega (Sensor Hub):

- DHTStable: Necesaria para la lectura de los sensores de temperatura y humedad. (Instala la versión de Rui Azevedo).

- SoftwareSerial y avr/pgmspace ya vienen incluidas en el IDE o son parte del core AVR.

## - 2.3 Pasos de Instalación:

Busca el nombre de cada librería (PubSubClient y DHTStable) y haz clic en "Instalar".