# 💀 Maria Joaquina — Skull Eyes

## What is it?

Maria Joaquina is the scenic skull from Arthuween 2026.

Its eyes were built with:

- ESP32-S3 DevKit;
- 2 × circular GC9A01 displays;
- approximately 1.28";
- 240 × 240 resolution;
- displays installed behind dark glasses.

The glasses hide the boards and wires, so what the audience sees is simply a pair of eyes inside the skull.

## The main idea

The eyes are not videos.

They are **generated in real time**.

Each eye is composed of circles:

```
┌─────────────────────────┐
│                         │
│       SCLERA            │
│          ●              │
│       IRIS +            │
│       PUPIL             │
│                         │
└─────────────────────────┘
```

The moving unit is the **entire iris**:

**outer ring + iris + pupil**

The pupil remains centered relative to the iris.

This produces a much simpler and more coherent visual movement than trying to move each element independently.

## Frozen baseline

The functional reference is:

**POC-KAME-EYE-002C — IRIS GAZE + NUMB / LIFELESS**

Validated parameters:

| Parameter | Value |
|---|---:|
| Center X | 120 |
| Center Y | 120 |
| Sclera | 105 |
| Outer ring | 65 |
| Iris | 55 |
| Pupil | 25 |
| Buffer | 201 × 201 |
| Buffer X | 20 |
| Buffer Y | 20 |

Gaze positions:

- left = 90
- center = 120
- right = 150
- up = 90
- down = 150

The framebuffer uses RGB565 and is sent to both displays with `pushImage()`.

## How the movement works

The movement does not jump from one position to another.

The code uses a smoothing curve:

```
t² × (3 - 2t)
```

This produces smooth ease-in/ease-out movement.

The normal sequence includes:

- center → up → center;
- center → down → center;
- center → left → center;
- center → right → center;
- center → upper-left → center;
- center → lower-right → center.

## NUMB / LIFELESS

From time to time, the eye enters a different state.

In this state:

- the iris remains visible;
- the gaze becomes slow/minimal;
- the pupil becomes light gray;
- after a few seconds, the eye returns to normal behavior.

In the 002C baseline:

- chance: 3%;
- duration: approximately 2.5–5 seconds.

During testing, 15% was also experimented with, but the frozen baseline remains at 3%.

## An important decision: autonomy

HC-SR04 sensors were considered to detect people and change the eyes' behavior.

That idea was removed from the Arthuween scope.

Maria Joaquina works **autonomously**.

The sensors remain available for future experiments.

## Approaches that were discarded

### Person tracking

Removed from the final project.

### Blink

Blinking was not implemented in the 002C baseline because the skull has no mechanical eyelids.

For version 2.0, graphical eye-opening, eye-closing, and blinking animations are planned to be drawn directly on the displays. They do not require mechanical eyelids and do not retroactively change the historical version's scope.

### Image-based animation

Rejected. The eye behavior should remain procedural.

### LGFX_Sprite

It was tested and caused `StoreProhibited`. It is not part of the validated solution.

### readRect()

It was tested, but the driver was configured with `readable=false`. It was not used as a framebuffer strategy.

### Redrawing the entire screen

This caused flicker during movement.

The validated solution uses a local framebuffer and `pushImage()`.

## A critical hardware detail

The two GC9A01 displays use shared CS on the SPI bus.

The validated 002C initialization sequence must be preserved.

The sequence is:

1. left CS LOW;
2. initialize through `rightDisplay.init()`;
3. left rotation = 0;
4. right rotation = 2;
5. draw on both displays;
6. set both CS pins HIGH.

**Do not change this sequence inside the frozen version.**

## The R8 resistor case — an important discovery

During the investigation of individual control of the two GC9A01 displays, we came very close to removing resistor **R8** from one of the boards to find out whether that would allow CS to be used conventionally, making each display completely independent on the SPI bus.

That was when an important piece of information emerged for anyone who encounters the same type of module.

R8 was identified on the board as:

- **R8-CS**;
- marking **513** (approximately 51 kΩ);
- a Chinese marking indicating a **pull-down resistor**;
- an indication that the module can operate without an external CS/RST connection.

In practice, this pull-down keeps **CS LOW** when the external pin is not being driven. Since GC9A01 CS is **active LOW**, the display remains selected by default.

One test was particularly revealing: with the physical CS wires disconnected, **both displays continued to receive initialization and appeared blue**. This showed that the behavior did not simply depend on the CS wire being connected to the ESP32 — the module itself was keeping CS LOW through R8.

The conclusion was important:

> **Removing R8 was not necessary to obtain individual display control.**

The validated approach was to keep the original hardware and control CS from the ESP32:

- CS LOW → display selected;
- CS HIGH → display deselected;
- during initialization, preserve the CS combination used by 002C;
- after initialization, control the displays individually.

Therefore, **R8 should not be removed as part of the validated solution**.

### Why document this?

Because removing the resistor is a very natural idea when two GC9A01 modules exhibit apparently strange CS behavior.

In this project, however, removing the component would have meant modifying the hardware before fully understanding the circuit.

The investigation showed that the pull-down was part of the module's behavior and that it was possible to work with it intact.

**Practical lesson:** before modifying the board, investigate the module's CS circuit and test its behavior with the GPIO explicitly driven LOW and HIGH.

## Future direction — Maria Joaquina 2.0

The version presented at Arthuween 2026 operated autonomously. Integrating ultrasonic sensors to detect visitors and direct the gaze was considered, but remained outside the scope of that installation.

The next proposed evolution brings that idea back and expands the character's behavior. This section describes the **planned vision**; it must not be read as functionality that has already been implemented or validated.

### Behavioral principle

**Getting closer causes tension and agitation. Moving away brings calm and, gradually, sleep.**

Visitor distance will be one of the stimuli driving the character's reactions. When sufficient spatial information is available, the eyes may track the visitor's position.

**AWAKENING** should begin when a person enters the maximum interaction range, provided that no other person is already inside that area. This represents a visitor arriving while the character is at rest, rather than any small distance change while someone is already present.

In the Digital Basic configuration, a single ultrasonic sensor provides presence/proximity and distance information. It does not identify the visitor's lateral position and, by itself, cannot direct the gaze left or right.

### Planned behavioral states

| State | Intent | Expected behavior |
|---|---|---|
| **SLEEPING** | Rest | Eyes closed; displays turn off after the closing animation |
| **AWAKENING** | Waking up | Eyes open, followed by three or four quick blinks |
| **NORMAL** | Attention | Expressive movement; tracks the visitor when spatial data is available |
| **STRESSED** | Agitation | Red iris and fast, random movements when someone gets too close |
| **NUMB** | Calm | Gradual reduction of tension, slower movement, and less expressiveness as the visitor moves away |

Reference cycle:

`SLEEPING → AWAKENING → NORMAL → STRESSED → NORMAL → NUMB → SLEEPING`

This is a conceptual cycle, not a mandatory sequence. The path between states will depend on the visitor's presence, distance, and movement.

**NUMB is not a fixed distance band.** It is a behavioral transition associated with the visitor moving away and tension gradually decreasing.

If the visitor returns before the closing animation finishes, the transition should be naturally interrupted or reversed, without unnecessarily restarting the entire waking sequence.

### Waking and sleeping animations

The waking sequence should combine visual eye opening with three or four quick blinks.

Going to sleep should progressively close the eyes. The closing effect will be drawn on the displays; it does not imply building mechanical eyelids.

After the closing animation, the displays may be turned off. Powering down must not replace the animation: the eyes should first close graphically, and only then should the displays turn off.

### BLACKOUT is not SLEEPING

The existing experimental **BLACKOUT** behavior was added to reduce the amount of time pixels remain continuously illuminated. It creates temporary pixel-rest intervals without changing colors or representing the eyes closing.

The future **SLEEPING** state is behavioral and visual: the character falls asleep, performs an eye-closing animation, and only then turns off the displays.

These mechanisms have different goals and must not be treated as equivalent.

### Audit of the experimental version

The `Pupil_Gaze.zip` file was identified as a candidate for a later evolution of the implementation, containing references to **STRESSED** and **BLACKOUT** behaviors.

Before adopting it as the official version, the following must be done:

- compare its code with the frozen 002C baseline;
- identify the exact behavior and rendering changes;
- confirm that initialization of both displays has been preserved;
- compile with the correct library versions;
- validate both displays and all states on the actual hardware.

Until this audit is complete, 002C remains the frozen historical reference. The ZIP is only a candidate, not an officially validated version.

## HL-05 architecture — Dual GC9A01 / Independent CS

The files `LGFX_DinoKame.h`, `LGFX_DinoKame.cpp`, and `PinConfig.h` were received and are associated with the HL-05 architecture, based on LovyanGFX, a shared SPI2 bus, and independent CS signals for each display.

The reported pin configuration is:

| Signal | GPIO |
|---|---:|
| SCK | 10 |
| MOSI | 11 |
| DC | 12 |
| RESET | 13 |
| Left CS | 5 |
| Right CS | 21 |

Reported resolution: 240 × 240 per display.

**Status: received, pending audit and validation.** The HL-05 files have not yet been published in this repository. Before treating this architecture as a baseline, the LovyanGFX configuration and dependencies must be reviewed, the project must compile, and initialization and independent control of both modules must be tested on the actual hardware.

HL-05 does not replace or retroactively alter the configuration validated in POC-KAME-EYE-002C.

## Maria Joaquina Digital

A possible fully digital version of the character is also planned, displayed on a monitor or TV. The goal is to let others experience Maria Joaquina without owning the physical skull or GC9A01 displays.

### Digital Basic — initial concept

Planned components:

- desktop or laptop computer;
- monitor or TV;
- Arduino;
- one SR4 ultrasonic sensor;
- Maria Joaquina Digital application.

In this configuration, the Arduino and sensor would provide distance information to the application. The character would be rendered on the computer screen.

This is an architectural proposal, not an implemented or validated system. The communication protocol, sampling rate, invalid-reading handling, and application behavior still need to be defined.

With a single sensor, Digital Basic can react to presence and distance, but it does not have enough information to determine the person's lateral position. The gaze may react to approach and retreat, without lateral spatial tracking.

### Digital Advanced — spatial localization evolution

The advanced version may use multiple sensors or another localization technology to obtain spatial information about the visitor. With this data, the application may estimate the visitor's lateral position and orient the gaze accordingly.

This evolution is conceptual and has not been implemented or validated. The localization technology, sensor arrangement, reading fusion, and interface between the presence controller and the application still need to be defined.

## Next steps

1. Audit `Pupil_Gaze.zip` and identify the actual code version.
2. Receive and publish the HL-05 files with dependency documentation.
3. Compile and validate the dual-display architecture with independent CS.
4. Define state-transition logic and waking/sleeping animations.
5. Prototype distance sensing and behavioral responses.
6. Separate the physical implementation from the Maria Joaquina Digital application, reusing the same behavioral logic wherever possible.
7. Define the requirements and spatial-localization strategy for Digital Advanced, without attributing lateral tracking to the single-sensor configuration.

The evolution must preserve 002C as a historical milestone and create clearly identified new versions without overwriting the frozen code.

## Result

Maria Joaquina was installed at Arthuween 2026 and was a big hit with the audience.

Validation was no longer limited to the technical side: the behavior was observed in a real scenic installation.

## Code

`POC-KAME-EYE-002C_IrisGaze_Numb_Lifeless.ino` is the versioned copy of the functional baseline code.

## License

The original source code for this project is licensed under the [MIT License](../LICENSE), with copyright attributed to Joselio Carneiro. Third-party libraries and components remain subject to their respective licenses and terms.

---

### 🤖 Human Designed. AI Assisted.

This project was designed and developed by humans with the assistance of artificial intelligence. Technical decisions, experimentation, validation and final implementation remained under human direction.
