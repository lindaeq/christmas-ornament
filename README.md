# Christmas Tree LED PCB Ornament
<img width="542" height="416" alt="image" src="https://github.com/user-attachments/assets/482e3e83-a94b-49c9-a8da-701ba13aa27b" />

<img width="107" height="89" alt="image" src="https://github.com/user-attachments/assets/1e4dcac9-eae6-42b9-9c48-deca5e56ab30" />
<img width="110" height="92" alt="image" src="https://github.com/user-attachments/assets/861f9e18-4b68-4618-aeb3-4797d21c20ad" />

## Project Overview
This project is a custom Christmas tree-shaped printed circuit board (PCB) designed in KiCad (`73.5 mm × 87.0 mm`) that functions as a decorative holiday ornament. Powered by a 5V DC input, it uses an **NE555P** timer IC in astable mode to generate an adjustable clock pulse and a **CD4017BE** decade counter IC to sequentially drive 10 red LEDs (`D1`–`D10`) around the perimeter of the tree. An onboard 50kΩ trimmer potentiometer (`RV1`) lets you adjust the chasing speed of the lights.

## Bill of Materials (BOM) & Cost Breakdown
Component prices are sourced from [DigiKey Canada](https://www.digikey.ca/) (single-unit pricing in CAD), and bare PCB fabrication is quoted via [JLCPCB](https://jlcpcb.com/) (5 boards, 2-layer FR-4, no PCBA).

| Designator | Component | Description | Qty | Est. Unit Price | Source |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `U1` | NE555P | Precision Timer IC (8-DIP) | 1 | $0.95 CAD | [DigiKey](https://www.digikey.ca/en/products/detail/texas-instruments/NE555P/277057) |
| `U2` | CD4017BE | Decade Counter / Divider IC (16-DIP) | 1 | $2.23 CAD | [DigiKey](https://www.digikey.ca/en/products/detail/texas-instruments/CD4017BE/67253) |
| `RV1` | T93YA / T93YB 50kΩ | 50kΩ Top-Adjust Trimmer Potentiometer | 1 | $2.93 CAD | [DigiKey](https://www.digikey.ca/en/products/detail/vishay-sfernice/T93YB503KT20/1587736) |
| `D1`–`D10` | 3mm Red LED | Through-Hole Diffused Red LED | 10 | $0.25 CAD ($2.50) | [DigiKey](https://www.digikey.ca/) |
| `R1` | 1kΩ Resistor | 1/4W Axial Through-Hole Resistor | 1 | $0.14 CAD | [DigiKey](https://www.digikey.ca/) |
| `R2` | 470Ω Resistor | 1/4W Axial Through-Hole Resistor | 1 | $0.14 CAD | [DigiKey](https://www.digikey.ca/) |
| `C1` | 0.01µF Capacitor | Through-Hole Ceramic Disc Capacitor | 1 | $0.20 CAD | [DigiKey](https://www.digikey.ca/) |
| `C2` | 1µF Capacitor | Radial Electrolytic Capacitor | 1 | $0.25 CAD | [DigiKey](https://www.digikey.ca/) |
| `J1` | 1x2 Pin Header | 2.54mm Pitch Vertical Power Header | 1 | $0.30 CAD | [DigiKey](https://www.digikey.ca/) |
| **PCB** | **Custom 2-Layer PCB** | **73.5 × 87 mm Green Solder Mask (Qty 5)** | **1** | **$2.00 USD** (+ $25.68 shipping) | [JLCPCB](https://jlcpcb.com/) |

* **Estimated Electronics Parts Total:** ~$9.64 CAD (before tax/shipping)
* **JLCPCB Manufacturing Total:** $2.00 USD for 5 bare PCBs ($27.68 USD total including UPS Express Saver shipping)

## Schematic & PCB Layout

### Schematic
<img width="395" height="272" alt="image" src="https://github.com/user-attachments/assets/df7b39dd-7825-43e9-8240-04a2a2dac0a6" />

### PCB Layout
<img width="332" height="278" alt="image" src="https://github.com/user-attachments/assets/c0262d4a-f820-49cf-a642-abe7641514ce" />
