# Pruebas unitarias de sensores y actuadores

Antes de juntar todo, se debe probar cada componente por separado. Una prueba que mueve o lee *un* componente, para confirmar que quedó bien
conectado y que responde antes de mezclarlo con lo demás. Si algo falla, así sabemos
cuál pieza es. Todo va sobre la **ESP32** en el **Arduino IDE (C++)**.

---

## 1.1 Sensor ultrasónico HC-SR04

El HC-SR04 mide distancias con sonido. El código le manda un pulso corto por el pin
TRIG; el sensor suelta un chillido inaudible y espera a que el eco rebote en el
obstáculo y vuelva. El pin ECHO se queda en alto justo el tiempo que dura ese viaje de
ida y vuelta, y `pulseIn()` mide ese tiempo. Como el sonido va a una velocidad
conocida, con ese tiempo se saca la distancia; se divide entre 2 porque el tiempo
medido es el de ir y volver.

```cpp
// Prueba del sensor ultrasonico HC-SR04
#define TRIG 5
#define ECHO 18

void setup() {
  Serial.begin(115200);
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
}

void loop() {
  // mandar el pulso de disparo
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  // medir cuanto tarda en volver el eco
  long t = pulseIn(ECHO, HIGH);
  float dist = t * 0.0343 / 2;   // pasar el tiempo a cm

  Serial.print(dist);
  Serial.println(" cm");
  delay(300);
}
```

Para ver que sirve, se abre el Monitor Serial del Arduino IDE (115200 baudios): debe ir
mostrando la distancia y cambiar cuando uno acerca o aleja la mano del sensor.

> El pin ECHO del HC-SR04 saca 5 V y la ESP32 trabaja a 3.3 V.
> Conviene bajar esa señal con un divisor de voltaje (1 kΩ y 2 kΩ) antes de
> entrar al pin ECHO, para no exigir de más la entrada de la ESP32 y evitar quemarla.

---

## 1.2 Buzzer (aviso de obstáculo bajo)

El buzzer es el que avisa cuando el sensor de abajo ve un obstáculo cerca del piso.
Esta prueba solo lo hace sonar de forma intermitente para confirmar que suena. Es para
un buzzer activo, que suena con solo ponerle el pin en alto.

```cpp
// Prueba del buzzer
#define BUZZER 4

void setup() {
  pinMode(BUZZER, OUTPUT);
}

void loop() {
  digitalWrite(BUZZER, HIGH);  // suena
  delay(200);
  digitalWrite(BUZZER, LOW);   // calla
  delay(800);
}
```

El pin en `HIGH` lo prende y en `LOW` lo apaga; los `delay()` marcan el ritmo del
pitido (0.2 s sonando, 0.8 s callado).

---

## 1.3 Motor de vibración (uno solo)

Esta prueba mueve un motor de vibración. Sirve igual para el motor del mango del bastón
y para cada motor del chaleco. Sin embargo, el pin de la ESP32 no alimenta el motor
directo, porque el motor pide más corriente de la que da un pin. El pin controla un
transistor (el 2N2222) y ese es el que le pasa la corriente al motor. Desde el código
no cambia nada: se pone el pin en alto y el motor vibra.

```cpp
// Prueba de un motor de vibracion (va con transistor)
#define MOTOR 25

void setup() {
  pinMode(MOTOR, OUTPUT);
}

void loop() {
  digitalWrite(MOTOR, HIGH);  // vibra
  delay(500);
  digitalWrite(MOTOR, LOW);
  delay(1000);
}
```

---

## 1.4 Los dos motores del chaleco

Esta prueba revisa que los dos motores del chaleco funcionen por separado: primero
vibra el izquierdo y luego el derecho, uno a la vez. Así podemos asegurarnos de que cada motor
está en su pin correcto y que no se prenden juntos por error.

```cpp
// Prueba de los dos motores del chaleco, uno por uno
#define MOTOR_IZQ 25
#define MOTOR_DER 26

void setup() {
  pinMode(MOTOR_IZQ, OUTPUT);
  pinMode(MOTOR_DER, OUTPUT);
}

void loop() {
  digitalWrite(MOTOR_IZQ, HIGH);  // lado izquierdo
  delay(600);
  digitalWrite(MOTOR_IZQ, LOW);
  delay(600);

  digitalWrite(MOTOR_DER, HIGH);  // lado derecho
  delay(600);
  digitalWrite(MOTOR_DER, LOW);
  delay(600);
}
```
## 2 Diagramas de flujo solución
los diagramas de flujo permiten visualizar el proceso de forma general para lograr entender el paso a paso
para el cumplimiento del objetivo
### 2.1 diagrama de flujo bastón
![alt](url)
<img width="473" height="452" alt="Diagramas_flujo-Flujo del baston drawio" src="https://github.com/user-attachments/assets/3c8c2e1e-2ad1-416c-b6f5-d90b87eb9b3d" />


### 2.2 diagrama de flujo chaleco 


