# Digital--Dice-Using-Ardiuno

---

## 🛠 Components Required

* Arduino Uno
* Vibration Sensor *(SW-420)* **or** Touch Sensor *(TTP223)*
* 0.96" OLED Display *(I2C SSD1306)*
* Buzzer
* Breadboard
* Jumper Wires
* USB Cable
* 220Ω Resistor *(optional for buzzer)*

---

## 🔌 Circuit Connections

### 1️⃣ OLED Display (I2C)

| OLED Pin | Arduino UNO |
| -------- | ----------- |
| VCC      | 5V          |
| GND      | GND         |
| SDA      | A4          |
| SCL      | A5          |

---

### 2️⃣ Vibration Sensor (SW-420) *(If using vibration sensor)*

| Sensor Pin | Arduino UNO |
| ---------- | ----------- |
| VCC        | 5V          |
| GND        | GND         |
| DO         | Pin 2       |

**OR**

### Touch Sensor (TTP223) *(If using touch sensor)*

| Sensor Pin | Arduino UNO |
| ---------- | ----------- |
| VCC        | 5V          |
| GND        | GND         |
| OUT        | Pin 2       |

---

### 3️⃣ Buzzer Connection

| Buzzer Pin   | Arduino UNO |
| ------------ | ----------- |
| Positive (+) | Pin 8       |
| Negative (-) | GND         |

---

## ⚡ Working Principle

1. Arduino continuously monitors the **Vibration Sensor / Touch Sensor**.
2. When the sensor is triggered:

   * Dice rolling animation starts on OLED.
   * Arduino generates a **random number from 1 to 6**.
   * OLED displays the dice result.
   * Buzzer gives a short beep sound.
3. The result acts like a digital dice roll.

---

## 🎯 Features

✅ Shake or touch to roll dice
✅ Random number generation (1–6)
✅ OLED displays dice result
✅ Short buzzer sound on each roll

---

## ⭐ Bonus Features

* OLED Dice Face Graphics
* Rolling Animation before result
* Store and display last 3 dice rolls

---

## 📟 OLED Display Example

```text
🎲 DIGITAL DICE

Rolling...

Result : 5
```

---

## 🖼 Circuit Diagram

Upload your circuit image inside the repository and replace the file name below.

```text
Circuit Diagram
```

Example:

```md
![Circuit Diagram](circuit_diagram.jpg)
```

---

## 📸 Project Output
## Rolling animatiion 
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/b5655068-75ca-4ad6-b7c5-12fd38ef40e3" />
##Final output
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/89e3560e-c9e3-4ba5-b4fc-11361b987673" />
## 💻 Source Code

Paste your Arduino code here

**OR**

Mention:

```cpp
The complete Arduino sketch is available in Digital_Dice.ino
```

---

## 📚 Concepts Used

* Random Number Generation
* Digital Input Reading
* Sensor Interfacing
* OLED Display Communication (I2C)
* Buzzer Control
* Arduino Programming

---

## 🚀 Future Improvements

* Multiplayer dice mode
* Dice roll history tracking
* Better OLED animations
* Wireless dice using ESP32

---

This project demonstrates how sensors, OLED displays, and random number generation can be combined to create an interactive **Digital Dice Simulation using Arduino UNO**.

---

You can copy this directly as **README.md** for your GitHub repo.

