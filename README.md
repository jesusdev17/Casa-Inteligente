# 🏠 Casa Inteligente

Maqueta de una casa de dos pisos controlada por un **ESP32**, con monitoreo y control remoto desde una **página web** sincronizada en tiempo real mediante **Firebase Realtime Database**.

> Proyecto de Ingeniería de Sistemas · Universidad César Vallejo

---

## ✨ Características

- **Maqueta interactiva en vivo**: SVG de dos pisos con las 4 habitaciones, el color del LED de cada una, animaciones (puerta abriendo, humo, ondas del zumbador, presencia en el baño) y lecturas en tiempo real.
- **Control remoto**: luces de sala, cocina, dormitorio y baño, además de la puerta principal (servomotor SG90).
- **Modo automático**: el dormitorio se enciende al oscurecer (LDR), el baño al detectar presencia (PIR, con retención de 10 s) y la puerta se abre automáticamente si hay humo.
- **Alarma de humo resiliente (doble núcleo)**: la lectura de sensores y la alarma local (zumbador + LED rojo) corren en el **núcleo 1**, mientras la conexión WiFi/Firebase corre en el **núcleo 0**; la alarma sigue funcionando aunque se pierda el WiFi.
- **Protección contra falsos positivos**: histéresis en humo (`150`) y luz (`100`), promedio de 8 muestras ADC y calentamiento inicial del MQ-2 (`60 s`).
- **Control de alarma desde la web**: banner de alerta, botón para **silenciar** el zumbador (mientras el LED rojo sigue parpadeando), **probar alarma** (`3 s`) y alerta sonora opcional en el navegador (Web Audio API).
- **Escenas rápidas**: *Llegué a casa*, *Buenas noches*, *Salir de casa* y *Todo encendido*.
- **Calibración remota**: umbrales de humo y de oscuridad ajustables desde la web sin reprogramar el ESP32.
- **Historial y bitácora**: gráficos con Chart.js (temperatura/humedad y humo/luz) y registro de eventos (`alerta`, `ok`, `puerta`, `modo`, `test`, `info`).
- **Estado de conexión**: detecta cuándo la maqueta lleva más de `15 s` sin enviar datos, muestra señal WiFi (`RSSI`) y tiempo activo (`uptime`).
- **Interfaz adaptable**: tema claro/oscuro persistido en `localStorage`, diseño responsivo y soporte de `prefers-reduced-motion`.

---

## 🧰 Tecnologías

| Parte | Tecnología |
|-------|------------|
| Microcontrolador | ESP32 DevKit (placa de 38 pines) |
| Firmware | Arduino C++ · FreeRTOS (dual-core) · `DHTesp` · `ArduinoJson v7` · `ESP32Servo` |
| Nube | Firebase Realtime Database + Autenticación anónima (API REST sobre HTTPS con `refreshToken`) |
| Web | HTML5, CSS3 y JavaScript (ES6+) · Firebase JS SDK `10.12.2` (compat) · Chart.js `4.4.1` · Google Fonts (`Inter`) |

---

## 📁 Estructura del repositorio

```text
Casa-Inteligente/
├── index.html             # Estructura de la interfaz y símbolos SVG reutilizables
├── styles.css             # Estilos, temas claro/oscuro y animaciones
├── app.js                 # Lógica web: Firebase, controles, escenas, gráficos y bitácora
├── casa-inteligente.ino   # Firmware v2 del ESP32 (sensores, alarma local y sync REST)
├── .gitignore             # Archivos ignorados (compilados, secretos, IDE y SO)
└── README.md              # Documentación del proyecto
```

> **Nota para Arduino IDE**: el IDE exige que el sketch esté dentro de una carpeta con el mismo nombre que el archivo `.ino` (por ejemplo, `casa-inteligente/casa-inteligente.ino`). Si lo abres desde Arduino IDE, copia o mueve el archivo a una carpeta con ese nombre.

---

## 🔌 Componentes y pines

| Componente | Habitación | Pin ESP32 | Notas |
|------------|-----------|-----------|-------|
| LED amarillo | Sala | `GPIO 27` | Siempre manual |
| LED verde | Cocina | `GPIO 33` | Siempre manual |
| LED naranja | Dormitorio | `GPIO 25` | Manual o automático por oscuridad (LDR) |
| LED azul | Baño | `GPIO 32` | Manual o automático por presencia (PIR) |
| LED rojo (alerta) | Cocina | `GPIO 26` | Parpadea 300 ms ON / 300 ms OFF con humo |
| Sensor PIR HC-SR501 | Baño | `GPIO 14` | Retención de luz por 10 s (`BANO_HOLD_MS`) |
| Sensor MQ-2 | Cocina | `GPIO 34` | **Divisor de tensión 10 kΩ + 10 kΩ** |
| Sensor DHT22 | Dormitorio | `GPIO 4` | Lectura cada `2.5 s` |
| Módulo LDR | Dormitorio | `GPIO 35` | ADC 12 bits (0–4095) |
| Servomotor SG90 (puerta) | Sala | `GPIO 18` | `0°` cerrada / `90°` abierta |
| Zumbador activo | Cocina | `GPIO 23` | Suena junto al LED rojo (300 ms ON / 300 ms OFF) |

- **Alimentación recomendada**: cargador de **5 V / 2 A** (y opcionalmente un capacitor de 470 µF si el servo provoca reinicios).
- **LEDs**: cada uno con una resistencia de **220 Ω**.
- **Seguridad eléctrica**: el MQ-2 se alimenta a 5 V, por lo que su salida analógica **debe pasar por el divisor de tensión** antes de conectarse a `GPIO 34` (el ESP32 solo tolera `3.3 V`).

---

## 🚀 Puesta en marcha

### 1. Configurar Firebase

1. Crea un proyecto en [console.firebase.google.com](https://console.firebase.google.com).
2. Ve a **Realtime Database** → **Crear base de datos**.
3. Ve a **Authentication** → **Método de acceso** → habilita **Anónimo**.
4. En **Realtime Database → Reglas**, publica:

```json
{
  "rules": {
    "casa": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

5. Si usas tu propio proyecto de Firebase, actualiza:
   - `DB_URL` y `API_KEY` en [casa-inteligente.ino](casa-inteligente.ino).
   - `firebaseConfig` al inicio de [app.js](app.js).

### 2. Cargar el firmware en el ESP32

1. Desde el Gestor de librerías del IDE de Arduino, instala:
   - **DHT sensor library for ESPx** (`DHTesp`)
   - **ArduinoJson** (`v7`)
   - **ESP32Servo**
2. Abre `casa-inteligente.ino` (dentro de una carpeta `casa-inteligente/` si usas Arduino IDE) y configura tu red WiFi:

```cpp
const char* WIFI_SSID = "***";      // <-- cambia por tu red
const char* WIFI_PASS = "***";     // <-- y su contraseña
```

3. Selecciona la placa **ESP32 Dev Module**, sube el sketch y abre el monitor serie a **115200 baudios**.
4. Espera ~`60 s` tras encender la placa: es el periodo de calentamiento del MQ-2 durante el cual no se dispara la alarma.

### 3. Ejecutar la página web

Sirve los archivos desde un servidor estático (no abras `index.html` con doble clic `file://`, porque la autenticación de Firebase requiere origen HTTP/HTTPS):

- **VS Code**: extensión *Live Server* → *Open with Live Server*.
- **GitHub Pages**: *Settings → Pages → Deploy from a branch → `main` / `/ (root)`*.
- **Firebase Hosting**: `firebase init hosting` y `firebase deploy`.

Si publicas la web en un dominio propio o GitHub Pages, añádelo en *Firebase → Authentication → Configuración → Dominios autorizados*.

---

## 🗄️ Estructura de datos en Firebase

```text
casa/
├── control/      # La web escribe, el ESP32 lee cada 1.5 s
├── estado/       # El ESP32 actualiza (PATCH) cada 2 s, la web lee
├── historial/    # El ESP32 agrega (POST) un registro cada 30 s (web lee últimos 120)
└── eventos/      # Bitácora enviada por el ESP32 (web lee últimos 25)
```

### `casa/control`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `sala`, `cocina`, `dormitorio`, `bano` | `bool` | Enciende o apaga cada luz (en modo auto se ignoran dormitorio y baño) |
| `puerta` | `bool` | `true` = abierta (`90°`), `false` = cerrada (`0°`) |
| `modo_auto` | `bool` | Activa la automatización |
| `silenciar` | `bool` | Silencia el zumbador durante una alerta (el ESP32 lo reinicia al despejarse el humo) |
| `test_alarma` | `bool` | Prueba zumbador y LED rojo durante `3 s` (el ESP32 lo reinicia automáticamente) |
| `umbral_humo` | `int` | Umbral del MQ-2 (por defecto `1800`; firmware restringe a `200–4000`, web `300–4000`) |
| `umbral_oscuro` | `int` | Umbral del LDR (por defecto `3700`; firmware restringe a `200–4000`, web `300–4000`) |

### `casa/estado`

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `temperatura`, `humedad` | `number` | Lecturas del DHT22 (°C y % HR) |
| `humo`, `luz_ambiente` | `int` | Promedio ADC (0–4095) del MQ-2 y LDR |
| `oscuro`, `alerta_humo`, `calentando`, `presencia_bano` | `bool` | Estados calculados por el ESP32 |
| `luz_sala`, `luz_cocina`, `luz_dormitorio`, `luz_bano` | `bool` | Estado real de cada LED |
| `puerta_abierta`, `zumbador_activo`, `silenciada`, `modo_auto` | `bool` | Estado actual de actuadores y modo |
| `umbral_humo`, `umbral_oscuro` | `int` | Umbrales activos en el ESP32 |
| `rssi` | `int` | Potencia de señal WiFi en dBm |
| `uptime_s` | `int` | Segundos encendido desde el último reinicio |
| `ultimo_ping` | `timestamp` | Hora del servidor Firebase (`.sv: "timestamp"`) |
| `ventilador` | `bool` | Se conserva por compatibilidad (equivale a `alerta_humo`) |

### `casa/historial` y `casa/eventos`

- **`casa/historial/{id}`**: `temperatura`, `humedad`, `humo`, `luz_ambiente`, `alerta_humo`, `presencia_bano`, `ventilador`, `timestamp`.
- **`casa/eventos/{id}`**: `tipo` (`alerta`, `ok`, `puerta`, `modo`, `test`, `info`), `msg` y `ts`.

---

## 🧠 Lógica de control y tiempos

| Salida | Modo manual | Modo automático |
|--------|-------------|-----------------|
| LED sala y cocina | Web | Web (siempre manual) |
| LED dormitorio | Web | Se enciende si `oscuro` es verdadero (histéresis `±100`) |
| LED baño | Web | Se enciende si hay presencia (`10 s` de retención) |
| Puerta (servo) | Web | Se abre sola si hay `alerta_humo` |
| Zumbador y LED rojo | Pitan 300 ms ON / 300 ms OFF con humo | Igual (siempre activos por seguridad) |

Principales intervalos en `casa-inteligente.ino`:
- Sensores (MQ-2, LDR, PIR): `100 ms`
- DHT22: `2.5 s`
- Lectura de `control`: `1.5 s`
- Subida de `estado`: `2 s`
- Guardado de `historial`: `30 s`
- Renovación del token de Firebase: `50 min`

---

## 🛠️ Solución de problemas

| Síntoma | Posible causa / solución |
|---------|--------------------------|
| *"Sin permiso para leer"* en la web | Reglas no publicadas o autenticación anónima desactivada en Firebase |
| *"Maqueta sin señal"* | El ESP32 perdió WiFi o falló la autenticación (revisa el monitor serie) |
| El humo siempre marca valores altos | Verifica el divisor de tensión `10 kΩ + 10 kΩ`, espera los `60 s` de calentamiento o ajusta el umbral en *Calibración* |
| El dormitorio se enciende al revés | Cambia `OSCURO_ES_MAYOR` a `false` en `casa-inteligente.ino` |
| El ESP32 se reinicia al mover el servo | Falta de corriente: usa fuente de `5 V / 2 A` (o externa para el servo) y un capacitor de `470 µF` |
| Error al iniciar sesión en la web | Abre el proyecto desde un servidor HTTP/HTTPS (Live Server, GitHub Pages, Hosting), no con `file://` |

---

## 🔒 Seguridad

- **No subas credenciales de WiFi** al repositorio (mantén `WIFI_SSID` y `WIFI_PASS` con valores de ejemplo como `"***"`).
- La `apiKey` de Firebase en apps web es pública por diseño; la seguridad real depende de las **reglas de Realtime Database** y de la autenticación.
- Con autenticación anónima, cualquier usuario que acceda a la URL puede controlar la maqueta. Para un despliegue real, usa autenticación con correo/contraseña y reglas por usuario.
- En el ESP32 se usa `cliDB.setInsecure()` y `cli.setInsecure()` para simplificar la conexión TLS en entorno académico; en producción conviene cargar el certificado raíz (CA) correspondiente.

---

## 📄 Licencia

Proyecto académico. Puedes usarlo y adaptarlo citando la fuente.
