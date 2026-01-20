
<img width="1253" height="516" alt="Screenshot 2026-01-20 131903" src="https://github.com/user-attachments/assets/ecc5d59d-82af-492c-995a-77683a63d3b1" />



MOTOR AND ADAPTER SELECTION
X-axis Adapter Selection
Mass of the base 1.19*0.000045239=0.00053834 gms
Mass of the pen holder=39.04 gms
Total Weight = 39.04 gms
Decide Acceleration=1 m/s^2
Force=1.339.041=50.75 Torque=T=F*r
=50.75*6=304.5/1000=0.3045
5V adapter
Y-axis Adapter Selection
Mass of stepper handle =39.04 gms
Decide Acceleration=1 m/s^2
Force=1.339.041=50.75
Torque=T=F*r
=50.75*6=304.5/1000=0.3045
5V adapter
7.1 MOTOR SIZING CALCULATIONS X-AXIS MOTOR CALCULATIONS:
Mass of base plate = 1.19 × 57.6 = 68.544 g Mass of side plates = 0.74 × 2 = 1.48 g Mass of threaded rod = 8.73 × 24.72 = 215 g Mass of plain rod = 8.03 × 23.55 = 189 g Mass of motor base plate = 1.19 × 5.22 = 6.21 g Mass of spring holder = 1.19 × 16.0 = 19.04 g Mass of pen holder = 39.04 g
Total mass = 538.31 g = 0.538 kg
Total weight (W) = mg = 0.538 × 9.81 = 5.28 N
Coefficient of friction between nut and screw (μ) = 0.13
Net horizontal force F = μW = 0.13 × 5.28 = 0.686 N
Back driving torque required = 275 N-mm
Including factor of safety (1.5): Total torque = 275 × 1.5 = 413 N-mm = 0.413 N-m
Motor selected: NEMA-17 Stepper Motor Rated torque = 4.8 kg-cm = 0.47 N-m (Current rating: 2.5 A)
Selected motor torque > required torque → Safe
Y-AXIS MOTOR CALCULATIONS:
Total mass = 532.51 g = 0.532 kg
Total weight W = 0.532 × 9.81 = 5.22 N
μ = 0.13
Net horizontal force F = 0.13 × 5.22 = 0.679 N
Back driving torque required = 250 N-mm
Including F.O.S (1.5): Total torque = 250 × 1.5 = 375 N-mm = 0.375 N-m
Motor selected: NEMA-17 Stepper Motor Rated torque = 0.47 N-m
Selected motor torque > required torque → Safe
Z-AXIS MOTOR CALCULATIONS:
Total mass to be lifted = 58.08 g = 0.058 kg
Force required F = mg = 0.058 × 9.81 = 0.569 N
Assuming arm length = 7 cm = 0.07 m
Torque required T = F × r = 0.569 × 0.07 = 0.0398 N-m ≈ 0.04 N-m
Motor selected: 9 g Micro Servo Motor Rated torque = 1.0 kg-cm = 0.098 N-m (Current rating: 650 mA)
Servo torque > required torque → Safe.