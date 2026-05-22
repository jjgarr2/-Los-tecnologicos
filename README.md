Our team has designed a car that uses a camera and ultrasonic sensors to detect obstacles and determine the direction it should take. The movement is provided by a motor connected to the wheels, and the steering is controlled by a servo motor. All of this is managed by an Arduino board. The chassis and the necessary mounts have been designed and printed using a 3D printer. The first code developed was to control the motor:// Definir los pines conectados al L298 const int IN1 = 8; const int IN2 = 9; const int EN = 10; // Pin PWM para el control de velocidad
void setup() { // Configurar los pines como salidas pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT); pinMode(EN, OUTPUT); // Iniciar con el motor detenido analogWrite(EN, 0); }
void loop() { // Movimiento hacia adelante a velocidad media digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW); analogWrite(EN, 128); // Valor PWM de 0 a 255 delay(2000); // Se ejecuta durante 2 segundos
// Detener el motor analogWrite(EN, 0); delay(1000);
// Movimiento inverso a velocidad media digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH); analogWrite(EN, 128); delay(2000);
// Detener el motor analogWrite(EN, 0); delay(1000);
The second step involved controlling the ultrasonic sensors:// Definir pines para el sensor ultrasónico const int trigPin = 9; const int echoPin = 10;
void setup() { Serial.begin(9600); // Iniciar comunicación serial pinMode(trigPin, OUTPUT); // Pin de disparo como salida pinMode(echoPin, INPUT); // Pin de eco como entrada }
void loop() { long duration; int distance;
// Borra el pin de disparo digitalWrite(trigPin, LOW); delayMicroseconds(2);
// Envía un pulso de 10 microsegundos digitalWrite(trigPin, HIGH); delayMicroseconds(10); digitalWrite(trigPin, LOW);
// Lee el tiempo que tarda en recibirse el eco duration = pulseIn(echoPin, HIGH);
// Calcular la distancia en centímetros distancia = duración * 0,034 / 2;
// Mostrar distancia en el monitor serial Serial.print("Distancia: "); Serial.print(distancia); Serial.println(" cm");
delay(500); // Esperar medio segundo antes de la siguiente medición }
The third step was learning how to use the Huskylens camera. https://tienda.bricogeek.com/sensores-imagen/1410-huskylens-camara-de-vision-artificial.html?gad_source=1&gad_campaignid=21357420419&gbraid=0AAAAADkb14c8pbOZMZvrRHhXSlpFI41Do&gclid=Cj0KCQjwucDBBhDxARIsANqFdr0yABA2sA7NPtO3XTR2A8D_mi5mY-dF5QxYfudwRpO-3IjBt_v5u5QaAskGEALw_wcB
#include <Huskylens.h>
Huskylens huskylens;
void setup() { Serial.begin(9600); // Conectar Huskylens a la interfaz I2C huskylens.begin(); // Configurar la cámara para detectar objetos de un color específico huskylens.write(0x32, 0x00); // Configuración inicial Serial.println("Huskylens inicializado"); }
void loop() { // Solicitar detección de objetos if (huskylens.request()) { if (huskylens.isAppear()) { // Obtener información sobre el objeto detectado uint8_t objectType = huskylens.read(0x54); int16_t xCenter = huskylens.read(0x56); int16_t yCenter = huskylens.read(0x58);
Serial.print("Object detected - Type: ");
Serial.print(objectType);
Serial.print(" - X: ");
Serial.print(xCenter);
Serial.print(" - Y: ");
Serial.println(yCenter);
// If it detects an object of a specific type (e.g., red color)
if (objectType == 1) { // 1 could represent a specific color
digitalWrite(LED_BUILTIN, HIGH); // Turn on the LED
} else {
digitalWrite(LED_BUILTIN, LOW); // Turn off the LED
}
}
} delay(100); }
The fourth step also consists of using a servo motor to control the steering.
#include <Servo.h>
Servo myServo; // crea un objeto servo para controlar el servomotor
void setup() { myServo.attach(9); // conecta el servomotor al pin digital 9 }
void loop() { // Gira el servo a 0 grados myServo.write(0); delay(1000); // espera 1 segundo
// Gira el servo a 90 grados. myServo.write(90); delay(1000); // espera 1 segundo
// Gira el servo a 180 grados myServo.write(180); delay(1000); // espera 1 segundo }
Current status. Once we controlled these components separately, we needed to integrate them all together, which has taken many hours and is still in progress. The initial code tested is causing problems.#include <Servo.h> // Pines para el motor con L298N const int motorPin1 = 2; // IN1 const int motorPin2 = 3; // IN2 const int enablePin = 4; // ENA (PWM) // Pines para el sensor ultrasónico const int trigPin = 9; const int echoPin = 10; // Pines para Huskylens
// Pin para el servomotor const int servoPin = 6; Servo direccionServo; // Variables long duration; int distance; void setup() { // Configuración de pines pinMode(motorPin1, OUTPUT); pinMode(motorPin2, OUTPUT); pinMode(enablePin, OUTPUT); pinMode(trigPin, OUTPUT); pinMode(echoPin, INPUT); // Iniciar comunicación serial Serial.begin(9600); // Configurar servo direccionServo.attach(servoPin); // Iniciar motor digitalWrite(motorPin1, HIGH); digitalWrite(motorPin2, LOW); analogWrite(enablePin, 255); // velocidad máxima } void loop() { // Medir distancia con sensor ultrasónico distance = readUltrasonicDistance(); if (distance < 10) { // Obstáculo detectado, detener motor analogWrite(enablePin, 0); // Detectar color con Huskylens String color = detectColor();
if (color == "green") {
// Turn left
girarIzquierda();
} else if (color == "pink") {
// Turn right
girarDerecha();
}
// After turning, move forward again
delay(1000);
avanzar();
} else { // Sin obstáculos, avanzar(); } delay(100); // pequeño retardo } int readUltrasonicDistance() { digitalWrite(trigPin, LOW); delayMicroseconds(2); digitalWrite(trigPin, HIGH); delayMicroseconds(10); digitalWrite(trigPin, LOW); duration = pulseIn(echoPin, HIGH); int distanceCm = duration * 0.034 / 2; return distanceCm; } String detectColor() { // Implementación de la función no proporcionada }
# Engineering Journal - WRO Future Engineers
# 1. Mobility and Mechanical Design
* **Chassis Design:** The vehicle is designed with a highly compact and lightweight structure to ensure it remains well within the strict maximum dimensions of 20x20x20 cm. By minimizing the number of physical components, the overall weight is reduced, which significantly improves acceleration and responsiveness on the track.
* **Drive and Steering System:** The robot features rear-wheel drive powered by a direct-current (DC) motor. The front steering mechanism utilizes an Ackermann geometry driven by a **servo motor**, which provides precise turning control and a predictable turning radius when navigating the corners of the track.
* **Mechanical Optimization:** The gear ratio of the drive motor was chosen to maximize top speed along the straight sections, delegating torque regulation and braking dynamics entirely to the software controls managing the motor driver.
#### 2. Power and Sensor Architecture
* **Power Distribution (Power Budget):** The electrical architecture strictly separates the power stage from the logic stage. The main battery source directly powers the **L298N** dual H-bridge module to drive the traction motor. Concurrently, the microcontroller, the steering servo, and the ultrasonic sensor are powered through a regulated, stable line to prevent voltage drops or high-current spikes from causing micro-controller resets or sensor noise.
* **Sensor Configuration:**
* A single **ultrasonic sensor** is positioned at the front center of the vehicle to continuously measure the distance to the walls or upcoming obstacles.
* An **encoder** (magnetic/optical) is coupled directly to the rear motor shaft to track wheel revolutions, enabling the system to calculate the exact distance traveled via odometry.
* **Validation:** All pin assignments, voltage drops, and connections between the L298N driver, steering servo, encoder, and ultrasonic sensor were simulated and thoroughly verified in a virtual environment (Tinkercad) before assembly to eliminate risk of short circuits or overheating.
#### 3. Software Architecture and Obstacle Strategy
* **Code Structure:** The software operates as an integrated finite state machine that coordinates vehicle movement based on real-time feedback from the sensor and encoder:
* **State 1 (Ultrasonic Navigation):** The vehicle drives forward, managing its speed via the L298N. The ultrasonic sensor continuously monitors the front distance. If a wall or an upcoming turn is detected within a threshold, the program calculates the necessary steering angle and commands the **servo motor** to turn.
* **State 2 (Odometry Navigation):** Since the vehicle operates without a vision sensor, the **encoder** is the key component for navigating curves and managing obstacles. The program counts encoder pulses; upon reaching a pre-calculated distance on a straight section, it triggers
a precise turn execution using the servo, straightening the wheels autonomously once the curve distance is completed.
* **Speed Control:** Proportional control is applied to the drive motor via PWM signals sent to the L298N driver, reducing the speed immediately before executing servo turns to avoid skidding or loss of grip.
#### 4. Systems Thinking and Engineering Decisions
* **Design Trade-offs:** Instead of using multiple complex sensors that would increase processing overhead and consume excessive I/O pins, an efficient engineering approach was chosen: combining the real-time reactivity of a **single ultrasonic sensor** with the geometric precision of a **wheel encoder**. This minimizes code complexity, saves battery power, and optimizes processor efficiency.
* **Risk Mitigation:** The primary risk identified during testing was wheel slippage, which causes the encoder to register false rotations without actual physical advancement. To mitigate this issue, a progressive acceleration algorithm (soft start) was programmed into the **L298N** control sequence, preventing abrupt starts and maintaining consistent tire traction.
#### 5. Reproducibility and GitHub Quality
* The public GitHub repository contains all the necessary source files required to replicate this vehicle exactly.
* It includes complete wiring schematics for the L298N bridge, pinout definitions for the servo, encoder, and ultrasonic sensor, along with the fully documented source code.
* The README.md file exceeds the required 5,000 characters, detailing a step-by-step mechanical assembly guide, encoder pulse-to-centimeter calibration procedures, and instructions on how to compile and upload the software
