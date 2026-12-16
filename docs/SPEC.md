# Especificación Técnica: Sensor de Aparcamiento con Zephyr RTOS

## 1. Resumen del Sistema
El sistema implementa un sensor de aparcamiento por ultrasonido/infrarrojo basado en el microcontrolador RP2040 (Raspberry Pi Pico H) y Zephyr RTOS. 
Mide la distancia periódicamente mediante un sensor de infrarrojos analógico Sharp GP2Y0A21YK0F, filtra la señal para eliminar ruido y emite alertas sonoras a través de un buzzer activo, variando la frecuencia de intermitencia según la proximidad del obstáculo. La consola de depuración opera sobre USB CDC ACM.

---

## 2. Requisitos de Hardware y Pinout

### 2.1 Placa de Desarrollo
- **Modelo:** Raspberry Pi Pico H (RP2040)
- **Target Zephyr:** `rpi_pico`

### 2.2 Conexiones del Sensor (Sharp GP2Y0A21YK0F)
- **VCC:** Conectado a `VBUS` (Pin 40 - 5V DC). *Nota: El sensor requiere mínimo 4.5V para operar correctamente.*
- **GND:** Conectado a `GND` (Pin 38 o Pin 3).
- **Vo (Salida Analógica):** Conectada a `GPIO26` / `ADC0` (Pin 31).

### 2.3 Conexiones del Actuador (Buzzer Activo)
- **Positivo (+):** Conectado a `GPIO15` (Pin 20).
- **Negativo (-):** Conectado a `GND` (Pin 18 o Pin 23).

---

## 3. Estructura del Proyecto

El proyecto sigue una estructura limpia de aplicación Zephyr sin directorio `boards/`:

```
.
├── README.md
├── docs/
│   ├── SPEC.md
│   └── TASKS.md
└── app/
    ├── CMakeLists.txt
    ├── prj.conf
    ├── app.overlay
    └── src/
        └── main.c
```

---

## 4. Configuración de DeviceTree (`app/app.overlay`)

El archivo `app/app.overlay` define la asignación de pines y hardware:

```dts
/ {
    zephyr,user {
        io-channels = <&adc 0>;
    };

    buzzers {
        compatible = "gpio-leds";
        buzzer_active: buzzer_0 {
            gpios = <&gpio0 15 GPIO_ACTIVE_HIGH>;
            label = "Buzzer Activo de Alerta";
        };
    };

    aliases {
        buzzer = &buzzer_active;
    };
};

&adc {
    #address-cells = <1>;
    #size-cells = <0>;
    status = "okay";

    channel@0 {
        reg = <0>;
        zephyr,gain = "ADC_GAIN_1";
        zephyr,reference = "ADC_REF_INTERNAL";
        zephyr,acquisition-time = <ADC_ACQ_TIME_DEFAULT>;
        zephyr,resolution = <12>;
    };
};
```

---

## 5. Configuración del Kernel (`app/prj.conf`)

Configuración de subsistemas de Zephyr RTOS:

```ini
# Drivers de Periféricos
CONFIG_GPIO=y
CONFIG_ADC=y
CONFIG_ADC_ASYNC=n

# Consola de Depuración USB CDC ACM
CONFIG_USB_DEVICE_STACK=y
CONFIG_USB_DEVICE_PRODUCT="Pico Parking Sensor"
CONFIG_CONSOLE=y
CONFIG_UART_CONSOLE=y
CONFIG_SERIAL=y

# Subsistema de Logging
CONFIG_LOG=y
CONFIG_LOG_MODE_IMMEDIATE=y
CONFIG_CBPRINTF_FP_SUPPORT=y
```

---

## 6. Adquisición y Procesamiento de la Señal

### 6.1 Muestreo y Filtrado
- **Período de muestreo:** 100 ms (10 Hz).
- **Filtro de señal:** Media móvil (Moving Average Filter) con una ventana de $N = 8$ muestras para estabilizar el voltaje del ADC y suavizar picos de ruido.

### 6.2 Modelo Matemático de Conversión (ADC -> Distancia)
1. **Resolución ADC:** 12 bits ($0 - 4095$), voltaje de referencia $V_{ref} = 3.3\text{V}$.
2. **Cálculo de Tensión:**
   $$V_{adc} = \frac{\text{ADC}_{raw} \times 3.3}{4095.0}$$
3. **Ecuación del Sensor Sharp GP2Y0A21YK0F (10 cm a 80 cm):**
   $$d(\text{cm}) = \frac{27.86}{V_{adc} - 0.1}$$
4. **Acotación (Clamping):** Los valores calculados se acotan estrictamente entre $10\text{ cm}$ y $80\text{ cm}$.

---

## 7. Zonas de Alerta y Comportamiento del Buzzer

La lógica de control del buzzer activo ajusta la cadencia de encendido/apagado en función de la distancia filtrada:

| Zona | Rango de Distancia | Estado del Buzzer | Frecuencia / Cadencia |
| :--- | :--- | :--- | :--- |
| **0 (Fuera de Rango)** | $> 50\text{ cm}$ | Apagado (OFF) | Silencio continuo |
| **1 (Lejana)** | $30\text{ cm} \le d \le 50\text{ cm}$ | Intermitente Lento | 2 Hz (250 ms ON / 250 ms OFF) |
| **2 (Cercana)** | $10\text{ cm} \le d < 30\text{ cm}$ | Intermitente Rápido | 5 Hz (100 ms ON / 100 ms OFF) |
| **3 (Crítica)** | $< 10\text{ cm}$ | Encendido (ON) | Sonido continuo |

---

## 8. Arquitectura de Software (`main.c`)

1. **Inicialización:**
   - Habilitación del stack USB CDC ACM para depuración por serie.
   - Verificación e inicialización del periférico ADC y canal 0.
   - Verificación e inicialización del dispositivo GPIO para el buzzer.
2. **Bucle de Control Principal:**
   - Adquisición periódica mediante `k_sleep(K_MSEC(100))` o `k_timer`.
   - Inserción de la muestra en el búfer de media móvil.
   - Cálculo de la distancia estimada en cm.
   - Evaluación de la zona de alerta y actualización del estado del buzzer.
   - Emisión de logs por consola con la lectura raw, voltaje, distancia calculada y zona actual.

---

## 9. Compilación y Flasheo

Desde la raíz del repositorio, la aplicación se compila mediante West:

```bash
west build -b rpi_pico app
```

Para flashear el binario generado (`build/zephyr/zephyr.uf2`) a la Raspberry Pi Pico:
1. Mantener presionado el botón `BOOTSEL` mientras se conecta el cable USB.
2. Copiar `build/zephyr/zephyr.uf2` a la unidad de almacenamiento masivo `RPI-RP2`.
