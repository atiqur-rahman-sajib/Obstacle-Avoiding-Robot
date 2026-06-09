# Arduino Obstacle Avoidance Robot

A simple two-wheeled robot that drives forward and reverses direction when it detects an obstacle within 20 cm using an HC-SR04 ultrasonic sensor. Built with an Arduino Mega and L298N dual motor driver.

---

## Hardware Required

| Component | Quantity |
|---|---|
| Arduino Mega | 1 |
| L298N Motor Driver Module | 1 |
| DC Gear Motors | 2 |
| HC-SR04 Ultrasonic Sensor | 1 |
| Robot Chassis | 1 |
| Wheels | 2 |
| Power Supply (7–12V battery) | 1 |
| Jumper Wires | Several |

---

## Wiring

### Motor A (Left Motor) → L298N

| L298N Pin | Arduino Mega Pin |
|---|---|
| ENA | 9 (PWM) |
| IN1 | 7 |
| IN2 | 8 |

### Motor B (Right Motor) → L298N

| L298N Pin | Arduino Mega Pin |
|---|---|
| ENB | 3 (PWM) |
| IN3 | 10 |
| IN4 | 11 |

### HC-SR04 Ultrasonic Sensor

| HC-SR04 Pin | Arduino Mega Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| TRIG | 12 |
| ECHO | 13 |

> **Note:** If you get jittery distance readings, move ECHO to pin 2. Pin 13 has a built-in LED with a pull-down resistor that can slightly interfere.

### L298N Power

- Connect your motor battery (7–12V) to the **12V input** on the L298N
- Connect battery **GND** to both L298N GND and Arduino GND
- The L298N's onboard 5V regulator can optionally power the Arduino via its 5V output pin

---

## Library

This project uses the [L298N Arduino Library](https://github.com/AndreaLombardo/L298N) by Andrea Lombardo.

Install it via Arduino IDE:
1. Open **Sketch → Include Library → Manage Libraries**
2. Search for `L298N`
3. Install the one by **Andrea Lombardo**

---

## How It Works

1. The ultrasonic sensor continuously measures the distance to objects ahead
2. If the distance is greater than 20 cm, both motors drive forward at speed **120**
3. If an obstacle is detected at 20 cm or closer:
   - Both motors stop briefly (300 ms)
   - Speed increases to **160**
   - Motor A goes forward, Motor B goes backward — robot spins in place for 600 ms
   - Both motors stop briefly again (300 ms)
   - Speed drops back to **120** and the robot resumes going forward

---

## Speed Settings

| Action | Speed Value |
|---|---|
| Forward driving | 120 |
| Turning in place | 160 |

Speed range is 0–255. You can tune these values in the code:

```cpp
motorA.setSpeed(120);  // forward speed
motorB.setSpeed(120);

motorA.setSpeed(160);  // turn speed inside turnAround()
motorB.setSpeed(160);
```

---

## Tuning the Turn

The turn duration is controlled by this line inside `turnAround()`:

```cpp
delay(600);  // milliseconds
```

- **Increase** the value for a wider turn angle
- **Decrease** for a tighter turn
- For a clean 180° reversal, tune this based on your surface friction and motor speed

---

## Troubleshooting

**Robot drifts to one side while going forward**
Slightly reduce the speed of the faster motor:
```cpp
motorA.setSpeed(120);
motorB.setSpeed(115);  // adjust until it tracks straight
```

**Motors don't spin at low speeds**
This is normal behavior for DC gear motors. Increase the minimum speed value until they reliably start.

**Incorrect turn direction**
If the robot turns the wrong way, swap `forward()` and `backward()` inside `turnAround()`, or physically swap the wire connections on one motor.

**Sensor reads 0 or erratic values**
- Check TRIG and ECHO wiring
- Move ECHO wire from pin 13 to pin 2 and update the `ECHO` constant in the code

---

## File Structure

```
robot/
└── robot.ino      # Main sketch
└── README.md      # This file
```

---

## License

MIT License. Free to use, modify, and distribute.
