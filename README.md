# CNC Machine for PCB Manufacturing

A low-cost, 3-axis desktop CNC machine for engraving printed circuit boards (PCBs) on copper-clad bakelite. It is built from MDF panels, 3D-printed parts and standard 3D-printer hardware, and controlled by an Arduino Uno running GRBL.

**Total cost: about $330 USD** (Ecuador, 2021). See the [Bill of Materials](BOM.md).

<img width="855" height="743" alt="Picture5" src="https://github.com/user-attachments/assets/d636abd8-439d-4c58-b798-b2389b0c0cd6" />


---

## Demo

### PCB manufacturing

<!-- VIDEO: upload the video to YouTube and replace VIDEO_ID (appears twice).
     Or drag and drop an .mp4 under 10 MB directly into this README in GitHub's web editor. -->

[![CNC making a PCB](https://img.youtube.com/vi/kZ4Cfr5K4Wc/0.jpg)](https://youtu.be/kZ4Cfr5K4Wc)

### 2D plotting test

<!-- VIDEO: replace VIDEO_ID -->

[![CNC 2D plotting test](https://img.youtube.com/vi/fv-5Ndg8qSY/0.jpg)](https://youtu.be/fv-5Ndg8qSY)

---

## Features

|                |                                                                              |
| -------------- | ---------------------------------------------------------------------------- |
| **Axes**       | 3 (X, Y, Z), driven by NEMA 17 stepper motors and 8 mm lead screws           |
| **Work area**  | 20 × 20 cm                                                                   |
| **Frame**      | 18 mm MDF panels, Ø8 mm steel shafts, linear ball bearings                   |
| **Spindle**    | Rotary tool (Mototool)                                                       |
| **Controller** | Arduino Uno + CNC Shield + A4988 drivers                                     |
| **Firmware**   | GRBL                                                                         |
| **Software**   | Inkscape (vectorizing and G-code), Universal Gcode Sender (machine control) |
| **Power**      | 12 V / 3 A supply                                                            |
| **Resolution** | 25 steps/mm (1.8° motors, 8 mm/rev lead screw)                               |

---

## Repository contents

```
├── README.md
├── BOM.md                  Bill of materials and costs
├── docs/
│   ├── Paper - Sizing and Construction of a CNC Machine for PCB.pdf           Sizing and construction paper (English, Spanish abstract)
│   ├── User Manual.pdf     User manual
│   ├── Drawings - Informáticos, Electrónicos y Mecánicos.pdf        Mechanical, electronic and software drawings
│   └── Presentation - CNC Machine for PCB Manufacturing.mp4    Project presentation
└── firmware/               Arduino code
```

---

## Hardware

### Mechanical design

The machine was designed and assembled in Fusion 360 before building, using the Ender-3 3D printer as a reference.

- **X and Z axes:** two vertical MDF panels hold a sliding carriage made of four MDF pieces. The carriage carries the bearings, linear bearings, lead screws, two motors and the rotary tool.
- **Y axis:** the 20 × 20 cm work bed, where the PCB blank sits, runs on 4 linear bearings over 2 steel shafts. It is driven by one motor through a flexible coupling and lead screw.

<img width="2320" height="672" alt="Materiales" src="https://github.com/user-attachments/assets/2bc1753b-ba3d-4161-951b-436b944e4611" />


### Electronics

| Component                | Role                                                    |
| ------------------------ | ------------------------------------------------------- |
| Arduino Uno (ATmega328P) | Runs GRBL and receives G-code over USB                  |
| CNC Shield               | Connects up to 4 stepper drivers to the Arduino         |
| A4988 drivers (×3)       | Control motor current and direction, with microstepping |
| NEMA 17 motors (×3)      | 1.8°/step bipolar steppers, one per axis                |
| 12 V / 3 A power supply  | Powers the motors (through the drivers)                 |

**Power sizing.** Worst-case draw is 3 motors × 2 phases × 400 mA = **2.4 A**, so a 12 V / 3 A supply is used. The A4988 drivers only pass this current to the motors; their logic is powered from the Arduino's 5 V. The 12 V / 2 A supply included in the kit is not enough.

**A4988 driver calibration.** Set the reference voltage to match the motor current:

```
Vref = I_motor × (8 × R_s × 0.7)
     = 0.4 A × (8 × 0.1 Ω × 0.7)
     = 0.224 V
```

With the driver mounted on the shield and powered, measure the voltage between the driver's potentiometer and ground with a multimeter. Turn the potentiometer until it reads 0.224 V. Repeat for each driver.

**Steps per millimeter.** 200 steps/rev ÷ 8 mm/rev = **25 steps/mm** (full step). If this value is wrong, the machine will drift or follow the wrong path.

Full drawings are in [`docs/drawings.pdf`](docs/Drawings%20-%20Informáticos,%20Electrónicos%20y%20Mecánicos.pdf).

### Construction video

<!-- VIDEO: replace VIDEO_ID -->

[![CNC construction](https://img.youtube.com/vi/f-WOsoaMOew/0.jpg)](https://youtu.be/f-WOsoaMOew)

---

## Software workflow

1. **Design the circuit** in any PCB tool (EasyEDA was used here) and export it as an image.
2. **Vectorize** the image in [Inkscape](https://inkscape.org/) and **generate the G-code** from the same program.
3. **Connect** to the Arduino with [Universal Gcode Sender](https://winder.github.io/ugs_website/), set the work zero manually, and send the G-code.

The Arduino must stay connected to the computer during the whole job, because G-code is streamed continuously.

## Firmware

The Arduino runs **GRBL**. Upload the code in [`firmware/`](firmware/) from the Arduino IDE, then connect through Universal Gcode Sender.

---

## Usage

1. Level the work bed so the tool enters the board perpendicularly.
2. Clamp the copper-clad board to the bed.
3. Install the bit:
   - **V-bit (0.1 mm tip)** for engraving traces.
   - **Small drill bit** for component holes.
4. Turn on the rotary tool manually and set it to **maximum speed**.
5. Set the work zero in Universal Gcode Sender and start the job.

See the [user manual](docs/User%20Manual.pdf) for details.

---

## Results

- After bed leveling, the machine engraved accurate test squares and then a working **blinking-LED circuit** designed in EasyEDA.
- A uniform engraving was obtained with feed rates between **100 and 200 mm/min**. A feed rate of 200 mm/min with the 0.1 mm V-bit at maximum spindle speed gave the most uniform traces.

## Key findings

From the conclusions of the paper:

- **The bed must be parallel to the machine's XY plane** so the tool enters the board perpendicularly; a bed that is level according to a spirit level is not necessarily parallel to this plane.
- **Spindle speed should be as high as possible**, with a feed of 200 mm/min for clean, uniform traces.
- **An undersized power supply** causes motor vibration or stalling.
- **Steps/mm and A4988 Vref must be calibrated.** Otherwise the machine can drift, follow the wrong path or overload the drivers.

---

## Documentation

- [Paper: _Sizing and Construction of a CNC Machine for PCB_](docs/Paper%20-%20Sizing%20and%20Construction%20of%20a%20CNC%20Machine%20for%20PCB.pdf) 
- [User manual](docs/User%20Manual.pdf)
- [Drawings](docs/Drawings%20-%20Informáticos,%20Electrónicos%20y%20Mecánicos.pdf)
- [Video Presentation](docs/Video%20Presentation%20-%20CNC.md)
- [Bill of Materials](BOM.md)

## Authors

- **María Fernanda Maldonado**
- **Harold Lucero**
- **Sebastián Betancourt**

Mechatronics Engineering, Universidad Internacional del Ecuador (UIDE), Quito, 2021.
