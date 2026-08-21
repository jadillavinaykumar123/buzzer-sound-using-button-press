# 🔔 Buzzer on Button Press using Arduino

A simple Arduino project where a **buzzer turns ON when a push button is pressed** and turns OFF when the button is released.

## 📌 Project Overview

This beginner-friendly project demonstrates how to use a **push button as an input** and a **buzzer as an output** with an Arduino Uno.

When the button is pressed, the Arduino detects the input and activates the buzzer.

## 🧰 Components Required

* Arduino Uno
* Push button
* Buzzer
* Breadboard
* Jumper wires
* USB cable

> **Note:** This project uses Arduino's internal `INPUT_PULLUP` resistor, so an external 10kΩ resistor is not required.

## 🔌 Circuit Connections

| Component               | Arduino Pin |
| ----------------------- | ----------- |
| Push button — one leg   | D2          |
| Push button — other leg | GND         |
| Buzzer +                | D8          |
| Buzzer −                | GND         |

### Wiring

```text
Arduino UNO

D2  ─────────── Push Button ─────────── GND

D8  ─────────── Buzzer (+)

GND ─────────── Buzzer (−)
```

## 💻 Arduino Code

```cpp
const int buttonPin = 2;
const int buzzerPin = 8;

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  if (digitalRead(buttonPin) == LOW) {
    tone(buzzerPin, 1000);   // Buzzer ON
  } 
  else {
    noTone(buzzerPin);       // Buzzer OFF
  }
}
```

## ⚙️ How It Works

1. The push button is connected to **digital pin D2**.
2. `INPUT_PULLUP` enables Arduino's internal pull-up resistor.
3. When the button is **not pressed**, D2 reads `HIGH`.
4. When the button is **pressed**, D2 is connected to GND and reads `LOW`.
5. The Arduino detects `LOW` and generates a **1000 Hz tone** on D8.
6. When the button is released, the buzzer stops.

## 🎯 Project Features

* Simple beginner Arduino project
* Button input detection
* Buzzer output control
* Uses internal pull-up resistor
* Easy to build on a breadboard

## 📁 Project Structure

```text
Buzzer-On-Button-Press/
│
├── Buzzer_On_Button_Press.ino
├── circuit-diagram.png
└── README.md
```

## 🚀 Applications

This basic concept can be used for:

* 🔔 Doorbells
* 🚨 Alarm systems
* 🎮 Simple Arduino games
* 🔘 Button-controlled alerts
* 🚪 Security systems
* 🏆 Quiz buzzers

## 📸 Project Diagram

Add your circuit diagram to the repository and name it:

```text
circuit-diagram.png
```

Then display it in the README using:

```markdown
![Buzzer on Button Press Circuit](circuit-diagram.png)
```

## 🧑‍💻 Author

**Arduino Beginner Project**

⭐ If you found this project useful, consider giving the repository a **star**!
