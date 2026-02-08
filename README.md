# 🌡️ CODTECH Internship – Task 1

## Temperature Monitoring and Push Button Counter Using Arduino

### Internship Program: **CODTECH**

**Task:** Use a temperature sensor to read and display temperature data on an LCD or Serial Monitor
**Additional Instruction:** Push Button Counter
**Deliverables:** Circuit Design, Source Code, and Output Demonstration

---

## 📌 Project Description

This project demonstrates the use of an **Arduino Uno** to interface a **temperature sensor (LM35)** and display real-time temperature values on a **16×2 LCD display**.
A **push button** is also implemented to act as a **counter**, incrementing its value every time the button is pressed.

The project fulfills all requirements specified in **CODTECH Internship Task-1**.

---

## 🎯 Objectives

* Read ambient temperature using a temperature sensor
* Display temperature values on a 16×2 LCD
* Implement a push button counter
* Demonstrate basic Arduino interfacing and LCD control

---

## 🔧 Hardware Components

| Component                         | Quantity    |
| --------------------------------- | ----------- |
| Arduino Uno                       | 1           |
| LM35 Temperature Sensor           | 1           |
| 16×2 LCD Display                  | 1           |
| Push Button                       | 1           |
| 10kΩ Resistor                     | 1           |
| 10kΩ Potentiometer (LCD Contrast) | 1           |
| Breadboard                        | 1           |
| Jumper Wires                      | As required |

---

## 🔌 Circuit Connections

### LM35 Temperature Sensor

* **VCC** → 5V (Arduino)
* **GND** → GND (Arduino)
* **OUT** → A0 (Arduino)

### Push Button

* One terminal → Digital Pin **8**
* Other terminal → **5V**
* **10kΩ resistor** between Pin 8 and **GND** (pull-down resistor)

### LCD (16×2)

| LCD Pin | Arduino Pin   |
| ------- | ------------- |
| RS      | 7             |
| EN      | 6             |
| D4      | 5             |
| D5      | 4             |
| D6      | 3             |
| D7      | 2             |
| RW      | GND           |
| VSS     | GND           |
| VDD     | 5V            |
| V0      | Potentiometer |

---

## 🧠 Working Principle

* The **LM35 sensor** outputs an analog voltage proportional to temperature.
* Arduino reads this voltage through analog pin A0 and converts it into temperature (°C).
* Temperature data is displayed on the **first row of the LCD**.
* A **push button** is monitored using a digital pin.
* Each button press increments a counter value.
* The counter value is displayed on the **second row of the LCD**.

---

## 💻 Arduino Source Code

```cpp
#include <LiquidCrystal.h>

LiquidCrystal lcd(7, 6, 5, 4, 3, 2);

int tempPin = A0;
int buttonPin = 8;
int buttonState = 0;
int lastButtonState = 0;
int count = 0;

void setup() {
  pinMode(buttonPin, INPUT);
  lcd.begin(16, 2);
  lcd.print("Temp & Counter");
}

void loop() {
  // Read temperature
  int sensorValue = analogRead(tempPin);
  float voltage = sensorValue * (5.0 / 1023.0);
  float temperature = voltage * 100;

  // Display temperature
  lcd.setCursor(0, 0);
  lcd.print("Temp: ");
  lcd.print(temperature);
  lcd.print(" C ");

  // Read push button
  buttonState = digitalRead(buttonPin);

  if (buttonState == HIGH && lastButtonState == LOW) {
    count++;
    delay(200); // debounce delay
  }
  lastButtonState = buttonState;

  // Display counter
  lcd.setCursor(0, 1);
  lcd.print("Count: ");
  lcd.print(count);
  lcd.print("   ");

  delay(500);
}
```
## 🔌 Circuit Diagram
![Circuit Diagram](https://github.com/radhikasatavkar12-tech/Task1/blob/main/task%201.png)
---

## 📟 Output Demonstration

### LCD Output

```
Temp: 28.9 C
Count: 4
```

* Temperature updates in real time
* Counter increases with every button press

## 📟 Output Demonstration
![LCD Output](https://github.com/radhikasatavkar12-tech/Task1/blob/main/task%201%20output.png)

---

## ✅ Task Completion Checklist

✔ Temperature sensor interfaced
✔ LCD display implemented
✔ Push button counter implemented
✔ Circuit design completed
✔ Output demonstrated

---

## 🏁 Conclusion

This project successfully demonstrates temperature sensing and user interaction using Arduino.
It meets all the requirements of **CODTECH Internship Task-1** and showcases fundamental embedded system concepts such as sensor interfacing, LCD control, and digital input handling.

---
