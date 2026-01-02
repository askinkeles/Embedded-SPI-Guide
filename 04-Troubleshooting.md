<div align="center">

| [![](https://img.shields.io/badge/🏠_Home-333?style=for-the-badge)](./README.md) | [![](https://img.shields.io/badge/Dil-Türkçe-red?style=for-the-badge&logo=turkey&logoColor=white)](./04-Sorun-Giderme.md) |
| :---: | :---: |

</div>

---

# ⚠️ Chapter 4: SPI Troubleshooting

SPI works perfectly on the desk, but can turn into a nightmare when it enters the real world (where cables get longer and motors start spinning). This chapter explains how to hunt down invisible errors like a detective.

---

## 4.1 Software Traps

### 1. Bit Shifting Issue
* **Symptom:** You expect `0x55` (01010101) but receive `0xAA` (10101010) or `0x2A` (00101010). The data looks like it has been shifted left or right by 1 bit.
* **Cause:** Wrong **CPHA** (Clock Phase) setting. The Master might be reading on the falling edge while the Slave is pushing on the rising edge.
* **Solution:** Change the Mode (e.g., try Mode 3 instead of Mode 0). Check the "Timing Diagram" in the datasheet again.

### 2. Garbage Data
* **Symptom:** Random, meaningless numbers are received.
* **Cause:** The Master and Slave **GND** lines might not be connected, or the **CS** pin is not managed correctly.
* **Solution:** Measure GND continuity with a multimeter. Use a Logic Analyzer to ensure the CS pin stays LOW throughout the data flow.

---

## 4.2 Hardware Traps

### 1. Crosstalk 🔊
SPI is high-speed (MHz). If the SCK (Clock) cable is wrapped around or too close to the MISO (Data) cable, the clock signal can jump onto the data line.
* **Result:** "Ghost" bits appear on the MISO line that don't exist.
* **Solution:** Separate the cables. If possible, put a GND wire between them (Signal-GND-Signal). If using a Ribbon cable, arrange it as `GND-SCK-GND-MOSI-GND-MISO`.

### 2. Reflection and Ringing 🔔
* **Symptom:** You see sharp spikes (overshoot) on the edges instead of a square wave on the oscilloscope.
* **Cause:** Impedance mismatch and lack of series resistors.
* **Solution:** Add a **33Ω series resistor** to the Master outputs (SCK, MOSI). Shorten the cable.

---

## 4.3 Advanced Analysis: Using a Logic Analyzer 🕵️‍♂️

Just like in I2C, you shouldn't fly blind in SPI. A $10 Logic Analyzer and **PulseView** software are lifesavers.

### What to Look For?
1.  **CS Signal:** Does it drop *before* data transfer starts? Does it stay LOW until the transfer ends? (If it rises early, data is cut off).
2.  **Clock Stability:** Is the clock signal clean, or is it noisy?
3.  **Collision:** Do MISO and MOSI change at the same time? (You can spot CPOL/CPHA mismatch here).

---

## ✅ Troubleshooting Decision Tree (Flowchart)

```mermaid
graph TD
    A["System Not Working"] --> B{"Is Wiring Correct?"}
    
    B -- No --> B1["Check Pins\n(MOSI->MOSI / MISO->MISO)"]
    B -- Yes --> C{"Is GND Common?"}
    
    C -- No --> C1["Connect GND Lines!"]
    C -- Yes --> D{"Is Data Consistent?"}
    
    D -- No (Random) --> E{"Is Cable Too Long?"}
    E -- Yes --> E1["Lower Speed or\nAdd Series Resistor"]
    E -- No --> F["Connect Logic Analyzer"]
    
    D -- Yes (But Wrong) --> G{"Is Bit Shifted?"}
    G -- Yes --> H["Change SPI Mode\n(CPOL/CPHA)"]
    G -- No --> I["Check Endianness (MSB/LSB)"]
    
    style A fill:#ffcdd2,stroke:#b71c1c
    style H fill:#fff9c4,stroke:#fbc02d
    style F fill:#bbdefb,stroke:#0d47a1
```

---

## 🛠 Tools Used

The analyses and solutions in this guide have been tested with the following equipment:

* **Hardware:**
    * **Logic Analyzer:** Saleae Logic 8 (or LHT00SU1 Clone).
    * **Oscilloscope:** Rigol DS1054Z (For signal integrity and Ringing analysis).
    * **MCU:** ESP32-WROOM-32 DevKit V1.
* **Software:**
    * **PulseView (Sigrok):** Open source protocol analysis.
    * **VS Code + PlatformIO:** Development environment.

---

## 🏁 Conclusion

Congratulations! 🎓 You have completed the **Embedded SPI Communication Guide**.
You are no longer just someone who calls a library, but an engineer who masters the physics of the line, chases signals with an oscilloscope, and approaches the question "Why doesn't it work?" methodically.

*Feel free to send a PR (Pull Request) to improve this guide!*

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/←_Back-gray?style=for-the-badge)](./03-Integration.md) | [![](https://img.shields.io/badge/🏠_Home-333?style=for-the-badge)](./README.md) |
| :---: | :---: |
| **Chapter 3: Integration** | **Back to Menu** |

</div>