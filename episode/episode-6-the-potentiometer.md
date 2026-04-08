# Episode 6: The Potentiometers / Los Potenciómetros

> *"Give ORION control of its arms — two knobs, two joints, zero complications."*
> *"Dale a ORION el control de sus brazos — dos perillas, dos articulaciones, cero complicaciones."*

---

## 🎥 Watch the Short

<div align="center">
  <a href="https://www.youtube.com/shorts/SHORT_VIDEO_ID">
    <img src="https://img.youtube.com/vi/SHORT_VIDEO_ID/maxresdefault.jpg" alt="Vambrace Adventure - Episode 6" width="70%">
  </a>
  <br><br>
  <strong>▶️ <a href="https://www.youtube.com/shorts/SHORT_VIDEO_ID">Watch on YouTube Shorts</a></strong>
</div>

---

## 📖 Episode Description

The team connects two potentiometers to the Vambrace to control ORION's arms in real time. Each potentiometer maps its analog position to an angle in radians, published directly to the arm controllers. A curious detail emerges: the left arm logic is intentionally inverted — and there is a good reason behind it.

---

## 💡 Lessons & Learnings

### Key Concept: From voltage to radians

A potentiometer is essentially a variable voltage divider. Turning it changes the resistance and therefore the voltage at its wiper pin. The ESP32's ADC converts that voltage into a number between 0 and 4095 (12-bit). Our job is to convert that number into a useful angle for ORION's controller.

The mapping is linear: if the ADC reads 0, the arm goes to its lower limit (−π/3 rad). If it reads 4095, it goes to its upper limit (+π/3 rad). Everything in between is interpolated proportionally.

```
ADC [0 ──────────── 2048 ──────────── 4095]
      ↓                                  ↓
   -1.047 rad (−60°)          +1.047 rad (+60°)
```

### Why is the left arm inverted?

ORION's servos have their Z axes pointing in opposite directions for the left and right arms. This means the same positive position value raises one arm but lowers the other.

To make the experience intuitive — **turning either potentiometer clockwise raises the corresponding arm** — the left arm receives the negated value:

```cpp
cmd.setLeftArm({ -map_pot_to_arm(read_pot_avg(POT_LEFT_ARM_PIN)) });
cmd.setRightArm({  map_pot_to_arm(read_pot_avg(POT_RIGHT_ARM_PIN)) });
```

Without this negation, turning both potentiometers clockwise would move one arm up and the other down — disorienting for the operator.

### What We Learned:

- **Linear ADC → radians mapping:** the formula `lower + (raw / max) * (upper - lower)` is the universal pattern for converting any analog sensor to physical units.
- **Axis inversion by robot geometry:** when two actuators are physically symmetric but their reference axes point in opposite directions, negating one of the values is the simplest and most readable solution.
- **ADC sample averaging:** the ESP32 has a noisy ADC, especially with WiFi active. Averaging 4 consecutive readings halves the noise with no perceptible latency.
- **Independent publishing per topic:** each of ORION's arm controllers listens on its own topic and expects a `Float64MultiArray` with a single element — the angle in radians.

### Technical Highlights:

- Potentiometers use **ADC1 exclusively** (GPIOs 33 and 36) — ADC2 is incompatible with active WiFi on the ESP32.
- GPIO 36 is **input-only** (no internal pull-up) — not an issue since the potentiometer generates its own voltage.
- Arm publishing runs at **20 Hz** (`POT_INTERVAL_MS = 50`) — sufficient for smooth joint movement.
- The averaging filter uses a **bit shift** (`sum >> 2`) instead of integer division — equivalent to `/ 4` but avoids a division instruction.

---

## 🔌 Vambrace Connections Up to This Episode

### Joystick (Ep. 5)

| ESP32 Pin | GPIO | Signal | Description |
|---|---|---|---|
| ADC1_CH6 | 34 | VRx | X axis — angular velocity |
| ADC1_CH7 | 35 | VRy | Y axis — linear velocity |
| GPIO 32 | 32 | SW | Sprint button (INPUT_PULLUP) |

### Potentiometers (Ep. 6)

| ESP32 Pin | GPIO | Signal | Description |
|---|---|---|---|
| ADC1_CH5 | 33 | WIPER | Left arm potentiometer |
| ADC1_CH0 | 36 | WIPER | Right arm potentiometer (input-only) |

### Wiring Diagram (potentiometers)

```
3.3V ──┬── VCC (left pot)
       └── VCC (right pot)

GPIO33 ─── WIPER (left pot)
GPIO36 ─── WIPER (right pot)

GND ───┬── GND (left pot)
       └── GND (right pot)
```

---

## 🎯 Challenge Posed

> *"The arms move... but what happens if I drop the bracelet and need to stop everything instantly?"*

The Vambrace can now control movement and position. The next step is safety: a button system that enables and disables each publishing channel independently, and an e-stop that halts ORION immediately regardless of what it is doing.

---

## ⏭️ Next Episode

➡️ [Episode 7: The Buttons](Episode-7-The-Buttons.md)

---

<div align="center">

**Characters:** Felipe, David, Danna | **Date:** 2026-04-08

[⬅️ Episode 5: The Joystick](Episode-5-The-Joystick.md) | [🏠 Home](../Home.md) | [Episode 7: The Buttons ➡️](Episode-7-The-Buttons.md)

</div>
