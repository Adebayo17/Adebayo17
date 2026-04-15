<div align="center">

# 👋 Hi, I'm Gaël (Adebayo17)

**FPGA & Embedded Systems Engineer**

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adebayo-gael-boya/)
[![Email](https://img.shields.io/badge/-Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:boyaarisgael@gmail.com)

*Transforming complex technical challenges into elegant, efficient hardware-software solutions.*

</div>

---

## 🎯 About Me

I specialize in bridging the gap between custom hardware acceleration and embedded software. With hands-on experience spanning digital signal processing, microcontroller development, and heterogeneous computing, I thrive on designing high-performance, resource-efficient systems.

- 🔭 **Currently working on:** SoC Design for FPGA simulation and ASIC Integration.
- 🌱 **Currently learning:** PCB Design.
- 👯 **Looking to collaborate on:** Open-source FPGA IP cores, RTL Design or RTOS implementations.

---

## 🛠️ Technical Arsenal

* **FPGA & HDL:** Verilog, SystemVerilog, C++ (HLS) | *Xilinx Vivado, Intel Quartus, CatapultC*
* **Embedded Systems:** C, C++, Python, ARM Assembly | *STM32, ARM Cortex-M, RISC-V*
* **OS & Architecture:** FreeRTOS, Bare-metal, Hardware/Software Co-design
* **Protocols & Interfaces:** UART, SPI, I2C, AXI4, DMA
* **Hardware Design:** PCB Schematics & Layout (Future)

---

## 📂 Featured Projects

<div align="center">
  
  ### 🌉 Hardware/Software Co-Design & SoC
  *Projects bridging custom silicon architecture with embedded firmware.*
  
</div>

### 🧩 Custom RISC-V Soft-Core SoC & Firmware Pipeline
*End-to-end design of a 32-bit processor and its software ecosystem.*
* **Tech Stack:** SystemVerilog, C, RISC-V GCC Toolchain, Makefile.
* **Highlights:**
  * Architected a custom pipelined RV32I RISC-V processor core from scratch in RTL.
  * Integrated custom memory controllers and a UART peripheral for standard I/O.
  * Configured a cross-compilation toolchain to compile, link, and execute bare-metal C programs directly on the custom hardware.
* [**[View Repository]**](https://github.com/Adebayo17/MiniSoC_RV32I.git)

### 🖥️ Zynq SoC Hardware-Software Image Processing *(Work in Progress)*
*Heterogeneous computing system bridging an ARM Cortex-A9 and FPGA fabric.*
* **Tech Stack:** C, Verilog, Vitis, Vivado, AXI4-Lite, AXI DMA, FatFs.
* **Highlights:**
  * ARM processor reads `.bmp` images from an SD card and buffers them into DDR3 RAM.
  * Configured an AXI DMA to stream image data via Direct Memory Access to a custom FPGA IP core.
  * Demonstrates high-throughput data movement and CPU-offloading for video processing.
* [**[View Repository]**](#)

<br>

<div align="center">
  
  ### ⚡ FPGA & Digital Logic Design
  *High-performance hardware acceleration and RTL design.*
  
</div>

### 📷 Hardware Sobel Edge Detector & OLED Controller
*Real-time video processing pipeline implemented entirely in hardware logic.*
* **Tech Stack:** Verilog, Xilinx Vivado, AXI4-Stream, SPI, Arty Z7-20.
* **Highlights:**
  * Designed a custom SPI controller to drive a Pmod OLEDrgb display.
  * Implemented a pipelined 3x3 Sobel edge detection filter with dual line-buffers.
  * Achieved ultra-low latency with a 125 MHz clock and zero frame-buffer memory.
* [**[View Repository]**](https://github.com/Adebayo17/fpga_sobel_edge_detection.git)

### 🧠 Hardware-Accelerated Edge AI (CNN on FPGA)
*Implementation of a Convolutional Neural Network for CIFAR-10 using High-Level Synthesis.*
* **Tech Stack:** C++, Python, Mentor Graphics CatapultC, Precision, Xilinx Vivado.
* **Highlights:**
  * Ported a reference Python CNN model to C++ and optimized it for hardware synthesis using fixed-point arithmetic (`ac_fixed`).
  * Used CatapultC for High-Level Synthesis (HLS) to automatically generate RTL from C++ code.
  * Formally verified the hardware design using Precision and deployed the final bitstream via Vivado to achieve hardware-accelerated image classification.
* [**[View Repository]**](https://github.com/Adebayo17/High-Level-Systhesis-CNN-For-Hardware.git)

<br>

<div align="center">
  
  ### 📟 Embedded Systems & Firmware
  *Microcontroller development, RTOS, and low-level drivers.*
  
</div>

### 👁️ ESP32-S3 Edge AI Surveillance Node
*Distributed Edge Computing architecture for real-time video streaming and face detection.*
* **Tech Stack:** C++, FreeRTOS, Python, OpenCV, Wi-Fi, HTTP.
* **Highlights:**
  * Leveraged FreeRTOS for multitasking, managing an embedded HTTP server and hardware heartbeat concurrently.
  * Optimized an OV2640 camera stream using external PSRAM and DMA double-buffering to achieve smooth MJPEG video over Wi-Fi.
  * Created a decoupled Python/OpenCV computer vision node to consume the HTTP stream and perform real-time Haar Cascade face detection.
* [**[View Repository]**](https://github.com/Adebayo17/esp32_smart_iot_camera_node.git)

### ⚙️ STM32 Bare-Metal OLED Display Driver
*Custom hardware driver for the SSD1331 display controller built from scratch.*
* **Tech Stack:** C, STM32CubeIDE, Bare-Metal, SPI, GPIO.
* **Highlights:**
  * Engineered a custom bare-metal initialization sequence and SPI2 data transfer protocol for the Digilent Pmod OLEDrgb.
  * Developed a lightweight 2D graphics engine and 5x7 ASCII bitmap font rendering system without relying on external libraries.
  * Configured USART2 to retarget standard C `printf` output for hardware-level debugging via the ST-LINK Virtual COM port.
* [**[View Repository]**](https://github.com/Adebayo17/stm32_bare_metal_oled_display_driver.git)

### 🌡️ Custom IoT MQTT Sensor Node *(Work in Progress)*
*End-to-end hardware and software design of a custom ESP32 carrier board.*
* **Tech Stack:** KiCad 9, C++, PlatformIO, FSM, MQTT.
* **Highlights:**
  * Designing a custom PCB carrier board in KiCad to integrate an ESP32, DHT11, LDR, and I2C expansion ports.
  * Architecting a non-blocking Finite State Machine (FSM) to handle slow sensor reads without interrupting system execution.
  * Implementing an MQTT client to publish environment telemetry to a cloud broker.
* [**[View Repository]**](#)

---

<div align="center">
  
*Always open to discussing hardware architecture, embedded C, or a good cup of coffee!*

</div>

