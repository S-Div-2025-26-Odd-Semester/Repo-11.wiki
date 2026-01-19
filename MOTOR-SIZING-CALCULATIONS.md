 1. Motor Sizing for One Digit
🔢 Segment Overview
- Segments per digit: 7
- Each segment actuated by one micro servo (e.g., SG90)

⚙️ Torque Requirement per Segment
<img width="811" height="330" alt="image" src="https://github.com/user-attachments/assets/60288b72-1cec-494f-9fe3-425449553da4" />


<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Calculations:</p>
<ul><li><strong>Force due to gravity</strong>:</li>
<p>F=m\cdot g=0.01\cdot 9.81=0.0981\, \mathrm{N}</p><li><strong>Torque required</strong>:</li>
<p>T=F\cdot r=0.0981\cdot 0.02=0.001962\, \mathrm{N·m}=1.962\, \mathrm{N·mm}</p><li><strong>Torque with F.O.S</strong>:</li>
</ul>
<p>T_{\mathrm{total}}=1.962\cdot 1.5=2.943\, \mathrm{N·mm}</p>
<p>✅ Motor Selection:</p>
<ul><li><strong>SG90 Micro Servo</strong> torque ≈ 2.5 kg·cm = 245 N·mm</li>
<li><strong>Conclusion</strong>: Easily sufficient for each segment.</li>
</ul>
<p></p>
<p>🔌 2. Power Requirement for One Digit</p>
<p>Servo Power Consumption</p>
<p>
  |  
-- | --
  |  
  |  
  |  


</p>
<p>Total Current:</p>
<p>I_{\mathrm{total}}=7\cdot 0.65=4.55\, \mathrm{A}</p>
<p>Adapter Rating:</p>
<ul><li><strong>Voltage</strong>: 5V regulated</li>
<li><strong>Current</strong>: ≥ 5A (to allow margin)</li>
<li><strong>Recommended Adapter</strong>: 5V 5A SMPS</li>
</ul>
<p></p>
<p>🧠 3. Control Logic for One Digit</p>
<ul><li><strong>ESP32 → PCA9685 (16‑channel PWM driver)</strong></li>
<ul><li>One PCA9685 can handle all 7 servos easily.</li>
<li>ESP32 communicates via I2C.</li>
</ul>
<li><strong>Digit Mapping</strong>:</li>
</ul>
<ul><li>Each number (0–9) corresponds to a 7‑bit pattern (segments ON/OFF).</li>
<li>ESP32 sends PWM signals to activate the correct servos.</li>
</ul>
<p></p>
<p>📐 4. Wiring Overview (One Digit)</p>
<ul><li><strong>Power</strong>: 5V 5A adapter → PCA9685 V+ rail</li>
<li><strong>Signal</strong>: ESP32 SDA/SCL → PCA9685 SDA/SCL</li>
<li><strong>Outputs</strong>: PCA9685 PWM pins → Servo signal pins (7 total)</li>
<li><strong>Ground</strong>: Common ground between ESP32, PCA9685, and adapter</li>
</ul>
<p></p>
<p>👉 Now you have a <strong>complete calculation for one digit</strong>:</p>
<ul><li><strong>7 SG90 servos</strong> (each segment)</li>
<li><strong>Torque requirement ~3 N·mm vs available 245 N·mm</strong> (safe margin)</li>
<li><strong>Power supply: 5V, 5A</strong></li>
</ul>
<p>Would you like me to also prepare the <strong>segment activation table (0–9 digit patterns)</strong> so you can directly map servo positions to numbers?</p>
<!--EndFragment --></BODY></HTML>


 3. Control Logic for One Digit
- ESP32 → PCA9685 (16‑channel PWM driver)
- One PCA9685 can handle all 7 servos easily.
- ESP32 communicates via I2C.
- Digit Mapping:
- Each number (0–9) corresponds to a 7‑bit pattern (segments ON/OFF).
- ESP32 sends PWM signals to activate the correct servos.
 4. Wiring Overview (One Digit)
- Power: 5V 5A adapter → PCA9685 V+ rail
- Signal: ESP32 SDA/SCL → PCA9685 SDA/SCL
- Outputs: PCA9685 PWM pins → Servo signal pins (7 total)
- Ground: Common ground between ESP32, PCA9685, and adapter

