🚑 Arduino Ambulance Alert System

📌 Project Overview
A beginner Arduino project that simulates an ambulance alert system using alternating LEDs and buzzer outputs.

The system is activated using a push button. It alternates between two LEDs and gradually changes their brightness using PWM.

⚙️ Components Used
- Arduino Uno
- 2 LEDs
- 2 Buzzers
- Push Button
- Breadboard
- Jumper Wires
- Current-limiting resistors (as required by the circuit)

🔌 Pin Configuration

| Component | Arduino Pin |
|---|---|
| LED 1 | 9 |
| LED 2 | 10 |
| Buzzer 1 | 3 |
| Buzzer 2 | 5 |
| Push Button | 13 |

💻 Working Principle
1. The Arduino waits for a button press.
2. Once pressed, the system activates.
3. The first LED gradually increases and decreases in brightness.
4. The buzzer outputs alternate during the LED transitions.
5. The next activation switches to the other LED.

🧠 Concepts Learned
- Arduino digital inputs and outputs
- PWM (Pulse Width Modulation)
- AnalogWrite()
- For loops
- Conditional statements
- Ternary operators
- Push button interfacing

📷 Circuit Images

 Actual Circuit
![Ambulance Project](images/breadboard-setup)
![Ambulance Project](images/breadboard-setup-2)

🎥 Project Demonstration

## 📸 Circuit & Tinkercad
* **Tinkercad Circuit:** ![Tinkercad Circuit](images/tinkercad-circuit.png)
* **Hardware Setup:** ![Breadboard Setup](images/breadboard-setup-1.jpg)

## 🎥 Working Demos
* **Tinkercad Simulation:** [Watch Tinkercad Demo](Demo-Videos/tinkercad-demo.mp4)
* **Real-Life Prototype:** [Watch Working Demo](Demo-Videos/Working-demo.mp4)

🚀 Future Improvements
- Add a more realistic siren sound.
- Implement button debouncing.
- Add more advanced flashing patterns.
- Explore sensor-based emergency alert systems.

---
**Project Type:** Beginner Arduino / Embedded Systems  
**Created as part of my robotics learning journey.**

This project is published my linkedin profile "(https://www.linkedin.com/in/dinesh-pithal-863621435/) "
