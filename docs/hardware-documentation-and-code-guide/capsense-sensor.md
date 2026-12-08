---
sidebar_position: 11
---

# CapSense Sensor

## Introduction

The **MYOSA CapSense Sensor Module** is an educational PCB that converts capacitance changes around an insulated sensing comb into frequency. An **LM358B oscillator** and a **CH32V003 counter** provide raw readings over I2C for student experiments and calibration.

### What is MYOSA CapSense?

CapSense uses a mask-covered interdigitated comb to respond to changes in the material around its sensing area. It supports liquid detection, material comparison and soil-response experiments.

- **Frequency Measurement:** Reports the oscillator frequency in hertz (Hz).
- **Measurement Diagnostics:** Provides status flags and a sequence counter to help identify usable readings.

The module does not automatically convert readings into moisture percentage or capacitance in picofarads (pF).

### How MYOSA CapSense Works

#### Measurement Process

- Changes around the sensing comb affect its capacitance and the LM358B oscillator frequency.
- The CH32V003 counts oscillator edges over a 100 ms window using its internal clock.
- The motherboard reads the frequency and diagnostic information through I2C.

#### Data Output

- An 8-byte frame contains frequency in Hz, the counting window, status flags and a sequence number.
- The output changes in 10 Hz count steps. This is resolution, not guaranteed accuracy.
- No automatic smoothing is applied. Frequency depends on the resistor, environment and internal clock.

### Key Features of MYOSA CapSense

- **Insulated Sensing Comb:** A one-sided interdigitated comb under green solder mask supports capacitive sensing experiments.
- **Raw Measurements:** Frequency readings remain available for student-designed calibration, thresholds and optional filtering.
- **Measurement Diagnostics:** Status and sequence information help detect faults and stale readings.
- **Internal Clock:** The CH32V003 operates without an external crystal.

### Specifications

- **Supply and Logic:** 3.3 V; common ground with the MYOSA motherboard.
- **Communication:** I2C at 100 kHz.
- **I2C Address:** `0x2A` (7-bit), for firmware 1.0.0.
- **Output Frame:** 8 bytes.
- **Counting Window:** 100 ms.
- **Frequency Resolution:** 10 Hz count steps.
- **Board Dimensions:** 45 × 45 mm.
- **Allocated Sensing Area:** 45 × 30 mm.
- **PCB Construction:** 1.6 mm thick, two layers.
- **Prototype Resistor:** R4 = 680 kΩ.
- **Measured Dry Capacitance:** 120–130 pF on the prototype.

A 1 MHz sensor range has not been validated.

### Real-World Applications

- **Liquid-Detection Experiment:** Compare dry and wet readings and choose a threshold using measurements from the actual setup.
- **Material-Comparison Project:** Record the frequency response with different materials around the sensing comb and compare the results.
- **Soil-Response Experiment:** Observe how readings change with soil conditions and develop a calibration from reference measurements.

Calibrate using references from the actual mounting and repeat wet/dry tests. Optional averaging adds delay, so retain the raw readings. Immerse only the comb; keep electronics and connectors dry. Long-term immersion is not qualified.

### Pinout for the MYOSA CapSense Module

- **3V3:** 3.3 V supply.
- **GND:** Common ground with the motherboard.
- **SDA:** I2C data line; ESP32 GPIO21 in the supplied example.
- **SCL:** I2C clock line; ESP32 GPIO22 in the supplied example.

For component details, refer to the **[LM358B Datasheet](https://www.ti.com/lit/ds/symlink/lm358b.pdf)** and **[WCH CH32V003 Reference](https://www.wch-ic.com/products/CH32V003.html)**.

---

## Code Guide

### Library and Sensor Setup

- **Library Name:** `CapSense.h`
- **Class Name:** `CapSense`
- **I2C Address of the Sensor:** `0x2A` (`0x2Au` in the library).
- **Board Firmware:** `MYOSA_CAP` version 1.0.0.

Install CapSense with the MYOSA libraries. Connect 3V3, GND, SDA and SCL, then initialize the selected `Wire` bus before calling `begin()`.

### Code Flow

```cpp
#include <CapSense.h>
CapSense capSense;
uint32_t previousPrint = 0;

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);
  Wire.setClock(100000);
  Wire.setTimeOut(50);
  if (!capSense.begin())
    Serial.println("CapSense unavailable; retrying");
}

void loop() {
  capSense.update();
  if (uint32_t(millis() - previousPrint) >= 200) {
    previousPrint = millis();
    capSense.getFrequency();
  }
  delay(1);
}
```

### Step-by-Step Code Explanation

1. **Include the Library:** Include `CapSense.h` and create a `CapSense` object.
2. **Initialize Communication:** Start Serial at 115200 baud and I2C on GPIO21/GPIO22 at 100 kHz, with a 50 ms bus timeout.
3. **Initialize the Sensor:** Call `begin()` to check a protocol frame. A successful result does not guarantee a valid frequency.
4. **Service the Sensor:** Call `update()` frequently. It polls at most every 100 ms and retries failures.
5. **Display the Reading:** Call `getFrequency()` every 200 ms to print the cached frequency or status. This display interval does not change the CH32 counting window.

---

## Available Functions in `CapSense.h`

### Class Creation and Initialization Functions

#### Create an Object of the Class

```cpp
CapSense capSense;
```

Creates an object for interaction with the module.

#### Initialize the Sensor

```cpp
bool begin();
```

Checks a protocol frame. A return value of `true` does not guarantee a valid frequency.

#### Check Connection Status

```cpp
bool ping();
```

Returns `true` for an I2C acknowledgement, without validating the frequency.

---

### Measurement Update Functions

#### Update the Sensor

```cpp
bool update();
```

Call frequently in `loop()`. Polls at most every 100 ms, retries failures and returns `true` when the sequence changes.

#### Read a Frame

```cpp
bool read();
```

Forces one I2C transaction. Returns `true` for a well-formed frame, even if the sensor reports a fault.

---

### Frequency Retrieval Functions

#### Get Frequency

```cpp
float getFrequency(bool print = true) const;
```

Returns cached frequency in Hz, or `NAN` if the reading is missing, faulty or stale. The default prints Hz/status; pass `false` for silent operation. Check `isfinite(value)` before using a returned value.

#### Check Reading Validity

```cpp
bool isReadingValid() const;
```

Returns `true` only for a fresh, ready measurement with no sensor fault.

#### Get Raw Frequency

```cpp
uint32_t getRawFrequency() const;
```

Returns cached integer Hz. Check validity first because the value may be old.

---

### Diagnostic Functions

#### Get Frame Diagnostics

```cpp
uint8_t getStatusFlags() const;
uint8_t getSequence() const;
uint16_t getWindowMilliseconds() const;
```

- **`getStatusFlags()`:** Returns the last frame's flags.
- **`getSequence()`:** Returns the last frame's sequence number, which wraps from 255 to 0.
- **`getWindowMilliseconds()`:** Returns the counting window in milliseconds: 100 ms in firmware 1.0.0.

#### Get Host Status

```cpp
CapSenseStatus getLastStatus() const;
const char *getStatusText() const;
```

`getLastStatus()` reports startup, I2C/frame error, no signal, over-range, clock fault or stale status. An unchanged sequence is stale after 1000 ms. `getStatusText()` returns readable status text for Serial output or diagnostics.

---

## Advanced Features

### I2C Frame and Status

Read 8 bytes without a register-pointer write. Multi-byte values are little-endian.

- **Bytes 0–3:** `uint32` frequency in Hz.
- **Bytes 4–5:** `uint16` counting window in milliseconds.
- **Byte 6:** Status flags.
- **Byte 7:** Sequence number.

The status bits are:

- **`0x01`:** `READY`.
- **`0x02`:** `NO_EDGES`.
- **`0x04`:** `ABOVE_DESIGN_MAX`.
- **`0x08`:** `CLOCK_ERROR`.

A flag value of `0x03` therefore reports no signal. The 10 MHz flag threshold is a firmware diagnostic, not validated LM358B bandwidth.

### Using the MYOSA Master

MYOSA 2.1.0 uses `myosa.Cs`: `beginSensors()` initializes it, `update()` services it and `printCapSense()` displays Serial/OLED readings. Keep `update()` running frequently. Display and network refresh do not alter the CH32 counting window.

- **Wi-Fi:** Field 80 shows Hz or unavailable.
- **BLE:** Sends integer-text Hz through characteristic `beb5483e-36e1-4688-b7f5-ea07361b2b80` in service `4fafc201-1fb5-459e-8fcc-c5c9c33191b5`. Existing UUIDs remain unchanged.

Invalid readings are not notified over BLE; clients must track freshness.

### Example Code

See the **[10_CapSense_Demo example](https://github.com/myosa-sensors/arduino-libraries/blob/main/MYOSA/examples/%231_LearningBasics/10_CapSense_Demo/10_CapSense_Demo.ino)** for getting started.

---

## Testing

One prototype dry–water–dry cycle gave mean frequencies of **23.473 kHz in air**, **4.910 kHz submerged** and **23.622 kHz after drying**, with two minutes of measurements in each condition.

These are prototype results, not calibration constants. Repeat measurements and calibration using the actual mounting and materials.

## References

- [MYOSA CapSense Library](https://github.com/myosa-sensors/arduino-libraries/tree/main/CapSense)
- [10_CapSense_Demo Example](https://github.com/myosa-sensors/arduino-libraries/blob/main/MYOSA/examples/%231_LearningBasics/10_CapSense_Demo/10_CapSense_Demo.ino)
- [LM358B Datasheet — Texas Instruments](https://www.ti.com/lit/ds/symlink/lm358b.pdf)
- [CH32V003 — WCH](https://www.wch-ic.com/products/CH32V003.html)
- **MYOSA CapSense Sensor Guide:** Final source document for board specifications, prototype measurements, code and integration details.
