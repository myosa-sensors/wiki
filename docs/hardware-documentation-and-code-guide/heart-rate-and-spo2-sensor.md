---
sidebar_position: 9
---

# Heart Rate + SpO₂ Sensor

## Introduction

The **MYOSA Heart Rate + SpO₂ Sensor Module** uses the **MAX30100**, an optical sensor that supports heart-rate monitoring and estimated blood oxygen saturation measurement. It communicates with the MYOSA motherboard through I2C and can be used for learning, live displays and sensor-data projects.

### What is the MAX30100?

The **MAX30100** combines red and infrared LEDs, a photodetector and a high-performance analog front end in one compact device. These components capture optical signals that software processes to estimate:

- **Heart Rate:** The number of heartbeats per minute, expressed in BPM.
- **SpO₂:** Estimated blood oxygen saturation, expressed as a percentage.

### Sensor Board Images

![Front view of the MYOSA MAX30100 Heart Rate and SpO₂ sensor board](./images/max30100/sensor-front.png)

*Front view of the MYOSA MAX30100 module.*

![Back view of the MYOSA MAX30100 Heart Rate and SpO₂ sensor board](./images/max30100/sensor-back.png)

*Back view of the MYOSA MAX30100 module.*

### How the MAX30100 Works

#### Measurement Process

- When a finger is placed over the sensing window, the red and infrared LEDs illuminate the tissue.
- Pulsating blood changes the amount of light absorbed, producing variations in the reflected light detected by the sensor.
- Software uses these variations to identify the pulse waveform and estimate heart rate. Comparing the red and infrared signals supports SpO₂ estimation.

#### Data Output

- The MAX30100 sends red and infrared optical samples through **I2C**.
- The MYOSA library processes these samples to provide heart rate in **BPM** and estimated SpO₂ as a **percentage**.

![MAX30100 connected to the MYOSA motherboard and OLED display during a fingertip measurement](./images/max30100/working-setup.png)

*MAX30100 connected to the MYOSA motherboard and OLED display during testing.*

### Key Features of MAX30100

- **Combined Optical Sensing:** Red and infrared channels support pulse detection and oxygen-saturation estimation.
- **Ambient-Light Cancellation:** Integrated circuitry helps reduce interference from surrounding light.
- **Signal Quality:** A high signal-to-noise ratio supports improved measurement quality and resilience to motion artefacts.
- **Configurable Operation:** LED brightness, sampling settings and software shutdown support different acquisition and power needs.
- **MYOSA Library Support:** Provides processed readings, raw optical samples, finger detection and status reporting.

### Specifications

- **Sensor IC:** MAX30100.
- **Optical Wavelengths:** Typically 660 nm for red light and 880 nm for infrared light.
- **Communication:** I2C, supporting clock speeds up to 400 kHz.
- **I2C Address:** `0x57` (7-bit address).
- **Interrupt Output:** INT pin.
- **Power Supply:** The product listing specifies a 3.3 V module supply. The MAX30100 IC uses nominal 1.8 V core and 3.3 V LED supplies.
- **Sampling Rate:** Selectable settings from 50 to 1,000 samples per second.
- **ADC Resolution:** 13–16 bits, depending on the selected pulse width.
- **LED Pulse Width:** Selectable settings from 200 to 1,600 µs. Supported sampling-rate and pulse-width combinations are interdependent.
- **LED Drive Current:** Programmable up to approximately 50 mA per LED.
- **FIFO Capacity:** 16 samples.
- **Power Management:** Low-power operation and software-controlled shutdown.
- **Operating Temperature:** −40 °C to +85 °C.
- **MYOSA PCB Module Version:** 1.0.

### Real-World Applications

- **Fingertip Heart-Rate and SpO₂ Display:** Connect the MAX30100 and an OLED or LCD to the MYOSA motherboard. Display heart rate and estimated SpO₂ when a finger is placed on the sensor.
- **Live Pulse-Waveform Viewer:** Display the optical pulse waveform to explore how finger placement, movement and filtering affect the signal.
- **Heart-Rate Data Logger:** Record heart-rate readings over time to observe trends and compare measurements during classroom experiments.

### Pinout for the MYOSA MAX30100 Module

- **VCC:** Module power supply.
- **GND:** Ground.
- **SCL:** Clock line for I2C communication.
- **SDA:** Data line for I2C communication.

Follow the labels printed on the board when making connections.

### Circuit Diagram

![MAX30100 sensor-module circuit diagram](./images/max30100/circuit-diagram.png)

*MAX30100 sensor-module circuit diagram, reproduced from the final sensor guide.*

For detailed technical specifications, refer to the **[MAX30100 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/max30100.pdf)**.

---

## Code Guide

### Library and Sensor Setup

- **Library Name:** `HeartRateAndSpO2.h`
- **Class Name:** `HeartRateAndSpO2`
- **I2C Address of the Sensor:** `0x57`

Initialize the selected `Wire` bus before initializing the sensor. The library uses combined heart-rate and SpO₂ mode by default.

### Code Flow

The following **pseudocode** describes the measurement sequence. It is not a complete Arduino sketch.

```text
Include HeartRateAndSpO2.h
Create a HeartRateAndSpO2 sensor object

SETUP:
    Initialize Serial and the selected Wire bus
    Call begin()
    If initialization fails:
        Report status; handle failure before taking readings

LOOP:
    Call update() frequently
    If a finger is detected and the reading is valid:
        Retrieve heart rate and estimated SpO2
        Display or record the readings
    Otherwise:
        Display an unavailable-reading message
        Check the latest status when needed
```

### Step-by-Step Code Explanation

1. **Include the Library:** Add `HeartRateAndSpO2.h` to access the sensor interface.
2. **Create a Sensor Object:** Use the `HeartRateAndSpO2` class to manage communication and readings.
3. **Initialize Communication:** Start Serial and I2C communication in `setup()`.
4. **Initialize the Sensor:** Call `begin()` and check whether initialization succeeds.
5. **Process Incoming Samples:** Call `update()` frequently inside `loop()`.
6. **Validate and Display Readings:** Check finger detection and reading validity before presenting heart rate and estimated SpO₂.

---

## Available Functions in `HeartRateAndSpO2.h`

The following functions provide the sensor's public interface for a basic measurement loop.

### Class Creation and Initialization Functions

#### Create an Object of the Class

```cpp
HeartRateAndSpO2 sensor;
```

Creates an object for sensor interaction, using the default `Wire` bus and I2C address `0x57`.

#### Initialize the Sensor

```cpp
bool begin(HEART_RATE_AND_SPO2_MODE_t mode = HEART_RATE_AND_SPO2_MODE_SPO2_HR);
```

Initializes the sensor, using combined heart-rate and SpO₂ mode by default. Initialize the selected `Wire` bus first. The function returns `true` if initialization succeeds.

---

### Processing Sensor Samples

#### Update the Sensor

```cpp
bool update(void);
```

Processes incoming samples and updates readings. Call this function frequently inside `loop()`.

A `false` result accompanied by `HEART_RATE_AND_SPO2_NO_DATA` is normal between samples and does not, by itself, indicate a sensor failure.

---

### Heart-Rate and SpO₂ Retrieval Functions

#### Get Heart Rate

```cpp
float getHeartRate(bool print = true) const;
```

Returns the cached heart rate in **BPM**. Unavailable or stale readings return `NAN`.

#### Get Estimated SpO₂

```cpp
float getSpO2(bool print = true) const;
```

Returns the cached estimated blood oxygen saturation as a **percentage**. Unavailable or stale readings return `NAN`.

Passing `false`, as in `getHeartRate(false)` and `getSpO2(false)`, disables automatic Serial output.

---

### Finger Detection and Reading Validity

#### Check Finger Presence

```cpp
bool isFingerDetected(void) const;
```

Checks whether a finger is detected over the sensing window.

#### Check Reading Validity

```cpp
bool isReadingValid(void) const;
```

Checks whether the library considers the latest reading usable. Check finger presence and reading validity before displaying or recording measurements.

---

### Sensor Status

#### Get the Latest Status

```cpp
HEART_RATE_AND_SPO2_STATUS_t getLastStatus(void) const;
```

Reports the latest status, helping identify conditions such as a missing sensor, an I2C communication error or an uninitialized device.

---

## Testing and MYOSA Integration

The MYOSA team connected the MAX30100 module to the MYOSA motherboard and tested it with a few example programs. The module operated correctly during these checks and has been integrated with the MYOSA library.

These results demonstrate functional integration. The documented tests do not include a reference-device comparison or numerical accuracy results. The library uses an approximate SpO₂ calibration that requires validation for the actual module.

### Example Code

*Space reserved for the tested Arduino `.ino` example.*

```cpp
// Add the tested HeartRateAndSpO2 Arduino example here.
```

---

## References

- [MAX30100 Datasheet — Analog Devices](https://www.analog.com/media/en/technical-documentation/data-sheets/max30100.pdf)
- [MAX30100 Product Overview — Analog Devices](https://www.analog.com/en/products/max30100.html)
- [MAX30100 Sensor Module — Robu.in](https://robu.in/product/max30100-pulse-oximeter-heart-rate-sensor-module/)
- **MYOSA `HeartRateAndSpO2.h`:** Library interface used for the function descriptions and code flow.
- **MYOSA MAX30100 Sensor Guide:** Final source document for board photographs, the working setup, circuit diagram, testing information and PCB module version.
