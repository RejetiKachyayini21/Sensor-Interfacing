# Sensor-Interfacing
This project demonstrates an Automatic Light Control System using Arduino UNO and an LDR sensor. The LDR senses surrounding light intensity and automatically controls an LED. During darkness, the LED turns ON, and in bright light it turns OFF. The circuit was simulated in Tinkercad and sensor values were monitored using the Serial Monitor.
# Automatic Light Control System using LDR Sensor

## Overview

This project demonstrates an Automatic Light Control System using Arduino UNO and an LDR (Light Dependent Resistor) sensor. The system automatically turns ON an LED during darkness and turns it OFF in bright light.

## Components Used

* Arduino UNO
* LDR Sensor (Photoresistor)
* LED
* 10kΩ Resistor
* 220Ω Resistor
* Breadboard
* Jumper Wires

## Working

The LDR senses the surrounding light intensity and sends analog values to the Arduino. Based on the sensor value, the Arduino controls the LED automatically.

* Dark Environment → LED ON
* Bright Environment → LED OFF

## Software Used

* Tinkercad
* Arduino IDE

## Circuit Connections

* LDR connected between 5V and A0
* 10kΩ resistor connected between A0 and GND
* LED connected to Pin 13 through 220Ω resistor

## Arduino Code

int ldr = A0;
int led = 13;

void setup() {
  pinMode(led, OUTPUT);
  Serial.begin(9600);
}

void loop() {

  int value = analogRead(ldr);

  Serial.print("LDR Value: ");
  Serial.println(value);

  if(value < 500) {
    digitalWrite(led, HIGH);
  }
  else {
    digitalWrite(led, LOW);
  }

  delay(1000);
}
```

## Output

The LED glows automatically when the surrounding becomes dark. The sensor values can also be monitored in the Serial Monitor.

## Conclusion

This project helps in understanding sensor interfacing, Arduino programming, and basic embedded systems concepts using simulation.
