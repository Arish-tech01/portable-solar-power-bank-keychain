# portable-solar-power-bank-keychain

A portable solar power bank keychain hardware project. Technologies: Solar panel, rechargeable battery, charging circuit.

## Hardware project

This is a hardware-only starter/academic project, so no code is needed.

## Circuit notes

- A small solar panel charges a rechargeable Li-ion/LiPo cell through a charge-controller module (for example, a TP4056-based module) with battery protection.
- The battery output feeds a boost converter that steps the voltage up to 5 V for a USB output port.
- A switch controls the USB output, and indicator LEDs can show charging/charged status from the charge controller.
- Keep wiring short, insulate exposed joints, and never connect the solar panel directly to the battery without a charge controller.
- Test output voltage with a multimeter before connecting a phone or other device.
