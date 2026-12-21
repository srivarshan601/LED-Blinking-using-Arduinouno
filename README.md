
# LED BLINKING USING ARDUINO UNO

## AIM
To interface and blink an LED using Arduino UNO.

## COMPONENTS REQUIRED

### HARDWARE:
- Arduino UNO
- LED
- 220Ω Resistor
- Breadboard
- Jumper Wires

### SOFTWARE:
- Arduino IDE

## PIN CONNECTIONS

| LED Pin | Arduino UNO |
|---|---|
| Anode (+) | Digital Pin 13 |
| Cathode (-) | GND through 220Ω resistor |

## CIRCUIT DIAGRAM
Connect the LED anode to digital pin 13 and cathode to GND through a 220Ω resistor.

## PROGRAM

```cpp
void setup()
{
  pinMode(13, OUTPUT);
  pinMode(gnd, OUTPUT);
}

void loop()
{
  digitalWrite(13, HIGH);
  digitalWrite(gnd, LOW);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(13, LOW);
  digitalWrite(gnd, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
}
```

## PROCEDURE

1. Connect the LED to Arduino UNO using the specified pin connections.
2. Connect Arduino UNO to the computer using a USB cable.
3. Open Arduino IDE.
4. Select Arduino UNO under Tools → Board.
5. Select the appropriate COM port.
6. Write the LED blinking program.
7. Verify and upload the code.
8. Observe the LED blinking continuously at one-second intervals.

## OUTPUT
<img width="728" height="429" alt="image" src="https://github.com/user-attachments/assets/ac96c42b-b1e1-4b48-b0d2-d6ac0a11f54f" />
<img width="865" height="647" alt="image" src="https://github.com/user-attachments/assets/32bfcbd8-59c3-4761-a058-9020f6deb024" />



## RESULT

Thus, the LED was successfully interfaced with Arduino UNO and blinking was implemented using Arduino IDE.
