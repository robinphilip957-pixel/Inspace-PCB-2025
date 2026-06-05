# InSpace PCB - Flight Computer
<p align="center">
  <img src="https://github.com/user-attachments/assets/REPLACE_WITH_YOUR_IMAGE_1" alt="Photo 1" height="300"/> &nbsp;&nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/REPLACE_WITH_YOUR_IMAGE_2" alt="Photo 2" height="300"/>
</p>

This is a custom flight computer fully designed and developed in EasyEDA for the CanSat competition organised by IN-SPACe (Indian National Space Promotion and Authorisation Centre) 2025.

The board is equipped with a redundant IMU suite, barometric pressure sensor, NavIC GPS, XBee wireless telemetry, onboard data logging via SD card and external flash, a real-time clock, 3 servo motor channels driven by an L298N motor driver, a passive buzzer, and an auto-programmer circuit for seamless firmware flashing. ESP32-WROOM-32U was the chosen microcontroller due to its versatile peripheral support, integrated Wi-Fi/Bluetooth, and prior familiarity with the ESP32 family ICs.



## Component ICs Used
- ESP32-WROOM-32U (Microcontroller — Xtensa LX6 Dual-Core, Wi-Fi + Bluetooth)
- SmartElexIMU × 2 (MPU6050-based 6-Axis IMU — Accelerometer + Gyroscope)
- BMP280 (Barometric Pressure and Temperature Sensor)
- DS3231 (Real Time Clock)
- BharatPi NavIC GPS Module (NAVIC/GNSS — UART)
- XBee (Wireless Telemetry Module)
- W25Q128JVSIQTR (128Mbit External SPI Flash)
- FT232RL (USB to UART — Auto Programmer)
- L298N (Motor Driver — 3 Servo Channels)
- WS2812B (Addressable RGB LED)



## Pinout and Address

**_Communication Interface:_**
| **SDA** | **SCL** | **MOSI** | **MISO** | **SCK** |
| ------- | ------- | -------- | -------- | ------- |
| IO21    | IO22    | IO23     | IO19     | IO18    |


**_I2C Peripheral Addresses:_**
| **SmartElexIMU (×2)** | **BMP280** | **DS3231 RTC** |
| :-------------------: | :--------: | :------------: |
| 0x68 / 0x69           | 0x76       | 0x68           |

> ⚠️ DS3231 and MPU6050 share the default 0x68 address. One IMU's AD0 pin is pulled high to resolve the conflict, shifting it to 0x69.


**_SPI Peripherals:_**

| **W25Q128 (Flash)** | **GPIO** | **SD Card** | **GPIO** | **XBee** | **GPIO** |
|:-------------------:|:--------:|:-----------:|:--------:|:--------:|:--------:|
|         SCK         |  IO18    |     SCK     |  IO18    |   SCK    |  IO18    |
|        MISO         |  IO19    |    MISO     |  IO19    |   MISO   |  IO19    |
|        MOSI         |  IO23    |    MOSI     |  IO23    |   MOSI   |  IO23    |
|         CS          |  IO15    |     CS      |  IO5     |    CS    |  IO[X]   |


**_UART Peripherals:_**

_NavIC GPS (BharatPi):_
| **GPS TX → ESP RX** | **GPS RX → ESP TX** |
|:-------------------:|:-------------------:|
|        IO16         |        IO17         |

_FT232RL (Auto Programmer / Debug UART):_
| **TX** | **RX** |
|:------:|:------:|
| TXD0   | RXD0   |


**_Servo Pinout (via L298N):_**
| **Servo Channel** | **GPIO** |
|:-----------------:|:--------:|
|      SERVO_1      |  IO[X]   |
|      SERVO_2      |  IO26    |
|      SERVO_3      |  IO27    |


**_General Pinout:_**
| **Passive Buzzer** | **Battery Voltage ADC** | **WS2812B DIN** |
|:-----------------:|:-----------------------:|:---------------:|
|      IO[X]        |        IO34 / IO35      |     IO[X]       |




## References
A lot of references and design recommendations were adopted from multiple sources. Key references are listed below.
- [ESP32-WROOM-32U Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf)
- [ESP32 Hardware Design Guidelines](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-devkitc.html)
- [BMP280 Datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmp280-ds001.pdf)
- [DS3231 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/DS3231.pdf)
- [W25Q128 Datasheet](https://www.winbond.com/resource-files/w25q128jv%20dth%20revf%2003272018%20plus.pdf)
- [FT232RL Datasheet](https://ftdichip.com/wp-content/uploads/2020/08/DS_FT232R.pdf)
- [L298N Motor Driver Datasheet](https://www.st.com/resource/en/datasheet/l298.pdf)
- [BharatPi NavIC GPS Documentation](https://bharatpi.net)
- [GreatScott YouTube](https://www.youtube.com/@greatscottlab)
- [Robert Feranec YouTube](https://www.youtube.com/@RobertFeranec_) (Highly Recommended)
- [Phill's Lab YouTube](https://www.youtube.com/watch?v=_Hfzq1QES-Q) (Highly Recommended)