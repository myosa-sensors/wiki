---
sidebar_position: 10
---

# Proximity + Distance Sensor

## Introduction

The **MYOSA Proximity + Distance Sensor Module** uses the **VL53L0X**, a compact optical sensor that measures the distance to an object without touching it. It uses STMicroelectronics' Time-of-Flight (ToF) technology and sends readings to the MYOSA motherboard through I2C.

### What is the VL53L0X?

The **VL53L0X** combines an invisible infrared laser, a sensitive detector array and processing electronics in one device.

- **Distance Measurement:** Reports the distance to an object in millimetres.
- **Proximity Detection:** Supports detecting nearby objects and triggering actions when valid distance readings cross a chosen threshold.

It can be used for distance displays, robotics and automation projects. Usable range depends on the target, lighting and measurement settings.

### How the VL53L0X Works

#### Measurement Process

- A 940 nm VCSEL emitter sends infrared light toward an object.
- A SPAD detector array detects the reflected light.
- The sensor determines distance from the light's round-trip travel time.

#### Data Output

- The sensor communicates through **I2C**, providing distance readings in **millimetres**.
- The MYOSA library provides single and continuous readings, range validation and error reporting.

### Key Features of VL53L0X

- **Contactless Ranging:** Measures object distance without physical contact or a moving mechanism.
- **Integrated Optical System:** The emitter, detector and ranging electronics reduce the need for external optics.
- **Ambient-Light Filtering:** Infrared filtering and crosstalk compensation help maintain useful optical signals.
- **Flexible MYOSA Interface:** Supports single and continuous readings, timing control, range validation and error reporting.

### Specifications

- **Sensor:** VL53L0X.
- **Sensing Technology:** Time-of-Flight, with a 940 nm VCSEL emitter and SPAD detector array.
- **Measuring Range:** Up to 2000 mm under suitable target, lighting and configuration conditions.
- **Distance Output:** Millimetres.
- **Communication:** I2C, up to 400 kHz.
- **Default Address:** `0x29` (7-bit), programmable; `0x52` is the corresponding 8-bit write address.
- **Sensor Supply:** 2.6–3.5 V; 2.8 V nominal.
- **Field of View:** 25°.
- **Measurement Timing:** 33 ms default timing budget; 20 ms in the high-speed example profile.
- **Active Current:** 19 mA typical at nominal conditions and default settings; peaks can reach 40 mA.
- **Control Pins:** Active-low XSHUT and open-drain GPIO1 interrupt output.
- **Laser Classification:** Class 1, as specified by STMicroelectronics.
- **Operating Temperature:** −20 °C to +70 °C.
- **Sensor Package:** Optical LGA12; 4.4 × 2.4 × 1.0 mm.
- **MYOSA PCB Version:** 1.0.

### Real-World Applications

- **Digital Distance Display:** Connect the sensor and an OLED or LCD to the MYOSA motherboard. Display the distance to a nearby object in millimetres or centimetres, with a message when a reading is invalid.
- **Obstacle-Avoiding Robot:** Mount the sensor on the front of a small robot. Use valid distance readings to slow down, stop or turn when an obstacle crosses a chosen threshold.
- **Container Fill-Level Indicator:** Mount the sensor above an opaque container holding solid objects. Compare the measured distance with the empty-container distance to estimate fill level and show a near-full indicator.

### Pinout for the MYOSA VL53L0X Module

- **VCC:** Module power supply.
- **GND:** Ground.
- **SCL:** Clock line for I2C communication.
- **SDA:** Data line for I2C communication.

Follow the labels printed on the MYOSA board when connecting the module. The sensor supply specification above describes the VL53L0X IC.

For detailed technical specifications, refer to the **[VL53L0X Datasheet](https://www.st.com/resource/en/datasheet/vl53l0x.pdf)**.

---

## Code Guide

### Library and Sensor Setup

- **Library Name:** `ProximityAndDistance.h`
- **Library Version:** 2.0.0.
- **Class Name:** `ProximityAndDistance`
- **I2C Address of the Sensor:** `0x29` (7-bit).

Initialize the selected `Wire` bus before calling `begin()`, then check the returned success value.

### Code Flow

The following **pseudocode** describes a single-measurement flow using the documented functions. It is not a complete Arduino sketch.

```text
Include ProximityAndDistance.h
Create a ProximityAndDistance sensor object

SETUP:
    Initialize Serial and the selected Wire bus
    Call begin()
    If initialization fails:
        Report status; handle failure before taking readings

LOOP:
    Take a measurement using readDistance(false)
    If the result is -2:
        Report a timeout
    Otherwise, if the result is -1 or isRangeValid() is false:
        Report an invalid or unavailable reading
        Check getRangeStatus() and getLastStatus()
    Otherwise:
        Display or use the distance in millimetres
```

### Step-by-Step Code Explanation

1. **Include the Library:** Include `ProximityAndDistance.h` to access the sensor functions.
2. **Create a Sensor Object:** Use the `ProximityAndDistance` class for communication and measurements.
3. **Initialize Communication:** Start Serial and the selected I2C bus in `setup()`.
4. **Initialize the Sensor:** Call `begin()` and check whether initialization succeeds.
5. **Read and Validate Distance:** Take a measurement, handle errors or timeouts, and check range validity before displaying data or controlling a project.

---

## Available Functions in `ProximityAndDistance.h`

### Class Creation and Initialization Functions

#### Create an Object of the Class

```cpp
ProximityAndDistance sensor;
```

Creates an object for interaction with the sensor.

#### Initialize the Sensor

```cpp
bool begin(bool io2v8 = true);
```

Initializes the sensor. Initialize the selected `Wire` bus first, then check the returned success value.

---

### Distance Retrieval Functions

#### Take a Single Measurement

```cpp
int readDistance(bool print = true);
```

Returns distance in **millimetres**. Call `readDistance(false)` to suppress automatic Serial printing.

- **`-1`:** Error or invalid range.
- **`-2`:** Timeout.

#### Use Continuous Measurements

```cpp
bool startContinuous(uint32_t periodMilliseconds = 0u);
int readDistanceContinuous(bool print = true);
bool stopContinuous(void);
```

Starts repeated ranging, retrieves measurements and stops ranging. Stop continuous mode before changing timing or address settings.

---

### Range Validation Functions

#### Check the Latest Range

```cpp
bool isRangeValid(void) const;
VL53L0X_RANGE_STATUS_t getRangeStatus(void) const;
```

Checks whether the latest result is usable and returns its range-quality status. Validate a reading before displaying it or using it to control an action.

---

### Status and Timeout Functions

#### Get Operation Status

```cpp
PROXIMITY_AND_DISTANCE_STATUS_t getLastStatus(void) const;
```

Reports operation-level conditions such as communication failure, timeout or a missing sensor.

#### Set a Timeout

```cpp
bool setTimeout(uint16_t milliseconds);
```

Bounds how long ranging methods wait for a measurement.

---

## Testing and MYOSA Integration

The VL53L0X module has been connected to the MYOSA motherboard and tested using a few example programs. The sensor operated correctly during these tests.

Integration with the MYOSA library has also been completed and tested successfully. The tested example programs work as expected with the motherboard and library, confirming functional operation within the MYOSA kit.

### Example Code

*Space reserved for the tested Arduino `.ino` example.*

```cpp
// Add the tested ProximityAndDistance Arduino example here.
```

## References

- [VL53L0X Datasheet — STMicroelectronics, DS11555, Revision 6](https://www.st.com/resource/en/datasheet/vl53l0x.pdf)
- **MYOSA `ProximityAndDistance.h` and `library.properties`:** Library version 2.0.0, used for function descriptions and pseudocode.
- **MYOSA VL53L0X Sensor Guide:** Final source document for sensor specifications, applications and completed testing.
