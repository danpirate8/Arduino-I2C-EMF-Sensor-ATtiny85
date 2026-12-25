# PHASMA E-Field — ATtiny85 I²C Electric Field Sensor

**SanDiegoHaunted.com** | Single-channel experimental electric-field detector

![Assembled PHASMA E-Field PCB](PHASMA_ATtiny85_Component_Side.png)

## Project inspiration

This project was inspired by [ATtiny85 EMF Detector](https://www.instructables.com/Attiny85-EMF-detector/) by **masteruan**, published October 23, 2015.

I had encountered many DIY EMF detectors that use a wire as an antenna on a microcontroller input and illuminate LEDs when electrical activity is detected. I wondered whether this concept could become an independent, addressable I²C sensor that an ESP32 or another compatible controller could communicate with. I personally had not seen this particular implementation in those projects.

Rather than simply driving LEDs, the PHASMA ATtiny85 samples and processes the electrical signal and makes the measurements available to a separate host. Credit for the original inspiration belongs to masteruan; the PHASMA PCB, I²C sensor firmware and ESP32 integration were developed by SanDiegoHaunted.com.

## Specifications

| Item | Value |
|---|---|
| MCU | ATtiny85-20PU, 8 MHz internal |
| Power/logic | 3.3 V |
| I²C | 0x2A; device ID 0xE5 |
| ADC | 10-bit |
| PCB | V1.7 fabrication, 60 × 50 mm, two layers |
| Firmware | V1.1 |
| Antenna | Internal etched trace or external insulated wire |
| Host demo | ESP32 AutoCal V3.1 Fixed on Waveshare ESP32-S3-Touch-LCD-2.0 |

The ordered physical PCB retains the V1.6 silkscreen. V1.7 identifies the subsequent fabrication output.

The module reports ADC center, peak-to-peak activity, learned baseline, delta, filtered level, peak hold, event and pulse counts. The antenna principally responds to electric-field coupling; it is not a magnetometer or a four-direction sensor.

## Working prototype — near-field test

![ESP32-S3 and ATtiny85 I2C E-field detector during near-field testing](esp32_emf_i2c_detector_near_field_test.webp)

The assembled ATtiny85 sensor communicates with the ESP32-S3 host over I2C during experimental near-field testing. The display shows the PHASMA test interface responding to detected electrical activity; displayed field-strength estimates are not independently calibrated measurements.



## Downloads

- [Complete builder and developer package](PHASMA_EField_ATtiny85_v1.0.0_RC2.zip) — extract the archive to access the editable KiCad PCB, firmware, ESP32 examples, build guide, BOM, netlist, I²C reference and verification report.
- [Final ordered V1.7 manufacturing files](ATtiny85_V1_7_Gerbers.zip) — original eight Gerber/drill files repackaged from the order.
- [Solder-side photo](PHASMA_ATtiny85_Solder_Side.png) and [front overview](PHASMA_ATtiny85_Front_Overview.png).

Release candidate: fresh KiCad DRC found 20 warnings (19 custom library references and one intentional antenna endpoint) and 0 unconnected pads. 130 copper trace centerlines match the ordered Gerbers. Firmware is unchanged; no fresh compile or physical retest was done. The historic schematic predates the antenna selector; the V1.7 source and netlist are authoritative.

## Safety and limitations

This is a non-contact experimental sensor, not a certified field-strength meter or voltage safety tester. Keep the antenna floating; never connect it to mains or live wiring. Ordinary electrical sources and motion influence readings. The device cannot identify spirits or establish a paranormal cause.

**Build it yourself. Understand how it works. Understand what it detects. Understand its limitations.**

https://www.sandiegohaunted.com/

Follow [San Diego Haunted on Facebook](https://www.facebook.com/SanDiegoHaunted) for project updates.

Initial public release candidate; license and physical validation pending.
