# Plant Watering Rover

An automated mobile plant-irrigation prototype built as an IDEA Lab project at Thangal Kunju Musaliar College of Engineering (TKM), Kollam, Department of Computer Science and Engineering, 2026–27.

A four-wheel rover carries an Arduino UNO, a soil-moisture sensor and a mini water pump. When the soil reads dry, the Arduino switches the pump on through a relay and waters the plant.

## Team

Fahad, Dihaj, Devesh, Elwin

Guided by Prof. Lekshmi.

## How it works

1. The soil-moisture sensor sends an analogue reading to Arduino pin `A0`.
2. The Arduino prints the reading to the Serial Monitor (9600 baud).
3. If the reading is **≥ 980** (dry), pin `D7` goes HIGH, the relay closes and the pump runs for **3 seconds**.
4. If the reading is below 980, the pump stays off.
5. The loop waits 1 second and repeats.

The rover chassis is driven by DC motors through an L298N motor driver, separate from the watering logic.

## Hardware

| Component | Role |
|---|---|
| Arduino UNO | Main controller |
| Soil-moisture sensor (analogue) | Measures soil condition |
| 5V relay module | Switches the pump |
| Mini water pump + tubing + container | Water delivery |
| L298N motor driver | Drives the rover motors |
| 4 DC motors + 4-wheel chassis | Mobility |
| Battery pack | Power supply |

## Pin connections

| Arduino pin | Connected to |
|---|---|
| A0 | Soil sensor AO |
| D7 | Relay IN |
| D5 / D6 | L298N ENA / ENB |
| D8–D11 | L298N IN1–IN4 |
| 5V | Sensor VCC, relay VCC |
| GND | Common ground |

Pump wiring: battery + (fused) → relay COM → relay NO → pump +; pump − → battery −. Leave NC unconnected. All grounds must be common.

## Arduino code

The sketch in the report controls the sensor and pump relay only. Rover movement code is not part of it.

```cpp
const int moisturePin = A0;
const int relayPin = 7;
const int DRY_THRESHOLD = 980;

void setup() {
  digitalWrite(relayPin, LOW);
  pinMode(relayPin, OUTPUT);
  Serial.begin(9600);
  Serial.println("Automatic Watering System Ready");
}

void loop() {
  int moisture = analogRead(moisturePin);
  Serial.print("Moisture: ");
  Serial.println(moisture);

  if (moisture >= DRY_THRESHOLD) {
    digitalWrite(relayPin, HIGH);
    Serial.println("DRY - PUMP ON");
    delay(3000);
    digitalWrite(relayPin, LOW);
    Serial.println("PUMP OFF");
  } else {
    digitalWrite(relayPin, LOW);
    Serial.println("WET - PUMP OFF");
  }
  delay(1000);
}
```

## What was demonstrated

- Rover movement on the four-wheel chassis
- Analogue soil-moisture readings on the Arduino
- Threshold-based pump switching through a relay
- Water delivery through tubing into a soil container

## Challenges faced

Power design was the main difficulty. Four AAA cells were not enough; a later battery setup melted a wire and damaged an L298N; the Arduino UNO, a replacement L298N and the first MOSFET pump switch also failed. Switching the pump through a relay fixed the pump control, and the project taught a lot about current ratings, wire gauge, fusing and testing one subsystem at a time.

## Limitations

- No autonomous navigation or obstacle avoidance
- Fixed threshold (980) that needs calibration for each soil and sensor
- Fixed 3-second pump time; water volume is not measured
- Power system needs redesign before safe continuous use
- Not validated for outdoor or long-term use

## Future work

Obstacle detection, a verified battery pack with protection, sensor calibration with hysteresis, water-level and flow sensing, Bluetooth/Wi-Fi monitoring, and a better enclosure.

## Report

The full project report is in [`Plant_Watering_Rover_Report_Final.pdf`](Plant_Watering_Rover_Report_Final.pdf).

## Safety note

Check battery configuration, fuse rating, wire gauge, relay contact ratings and pump voltage before powering the circuit. Do not copy the wiring without verifying ratings against your own components.
