# Cosmic_Byte_3V_Regulator_PCB
Custom EasyEDA rechargeable battery-eliminator and USB-C charger PCB for the Cosmic Byte Nexus wireless controller, featuring TP4056 charging, DW01A/FS8205A protection, AO3401A/1N5819WS load-sharing, and a 3.0V ME6211 LDO for rumble stability.
Cosmic Byte Nexus 3.0V Rechargeable Battery Module

A custom drop-in PCB designed in EasyEDA to replace the 2×AAA battery setup in a Cosmic Byte Nexus wireless controller with a rechargeable 3.7V LiPo pouch cell and regulated 3.0V rail.

## PCB Images

![3D image](images/PCB_Front_3D.png)

![2D image](images/PCB_TOP_2D.png)

Key Features
USB-C Input (USB1 — USB-TYPE-C-006): Parallels VBUS (A9/B9), grounds shield/return pins, and uses dual 5.1kΩ pull-down resistors on CC1/CC2 for 5V negotiation.
LiPo Charging (U1 — TP4056-42-ESOP8): Configured with a 3.3kΩ PROG resistor (~360 mA charge rate) and dual status LEDs (KT-0603R / KT-0805G).
Battery Protection (U2 — DW01A + Q2 — FS8205A): Isolates raw B- from SYS_GND to protect against over-discharge and overcurrent faults.
Load Sharing (Q1 — AO3401A + D1 — 1N5819WS): Supports play-while-charging routing and blocks battery back-feed toward USB.
3.0V Regulation & Rumble Tank (U3 — ME6211C30M5G-N): Delivers a regulated 3V0_OUT rail backed by 10µF MLCCs and a 100µF bulk capacitor to handle dual-motor vibration spikes.
