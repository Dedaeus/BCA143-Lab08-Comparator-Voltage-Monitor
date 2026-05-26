<img width="1920" height="1020" alt="Screenshot 2026-05-26 210901" src="https://github.com/user-attachments/assets/f05014f1-a23a-48b6-ad9a-3f7fbea93458" /><h1>BCA143 Laboratory Activity 8</h1>
<h2>Comparator Laboratory Exercise: Voltage Monitor</h2>

<p>
  <strong>Course:</strong> BCA143 Firmware Programming<br>
  <strong>Board:</strong> RT-Thread RT-Spark Development Board (STM32F407)<br>
  <strong>Tools:</strong> STM32CubeIDE, STM32CubeMX, Multimeter
</p>

<hr>

<h2>About This Project</h2>

<p>
  This project implements a <strong>software-based comparator</strong> on the
  STM32F407 to monitor a variable voltage from a potentiometer against a fixed
  reference voltage. The ADC reads two channels: <strong>PA1 (VCompNeg)</strong>
  from the potentiometer wiper, and <strong>PA2 (VCompPlus)</strong> from a
  1 MΩ / 1 MΩ resistor divider giving a fixed ~1.65 V reference. When the
  potentiometer voltage crosses the reference, the onboard LED changes color.
  The project also demonstrates the same behavior using the ADC's
  <strong>Analog Watchdog interrupt</strong> instead of polling.
</p>

<hr>

<h2>Project Documentation</h2>

<h3>1. STM32CubeMX SYS Debug Configuration</h3>
<p>
  System Core → SYS → Debug mode set to <strong>Serial Wire (SWD)</strong>.
  This keeps the ST-Link debug interface alive so the board can always be
  reprogrammed without needing recovery steps.
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ed284416-ce70-4c6e-9e0f-1a023962da16" alt="CubeMX SYS debug configuration" width="800"/>
</p>

<h3>2. STM32CubeMX RCC Configuration</h3>
<p>
  System Core → RCC → High Speed Clock (HSE) set to
  <strong>Crystal/Ceramic Resonator</strong>. This enables the external
  crystal on the RT-Spark so the MCU can run at its full 168 MHz speed.
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/615a1c3a-6173-4637-9be6-4efbb19deb82" alt="CubeMX RCC configuration" width="800"/>
</p>

<h3>3. STM32CubeMX Clock Configuration</h3>
<p>
  Clock tree configured for <strong>HCLK = 168 MHz</strong>, which is the
  RT-Spark's maximum frequency. This sets the speed of the CPU, the ADC, and
  all the peripheral buses used by the project.
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/53db3b99-4cb2-4866-9241-26501a6ee256" alt="CubeMX clock configuration" width="800"/>
</p>

<h3>4. STM32CubeMX ADC1 Configuration</h3>
<p>
  Analog → ADC1 with <strong>IN1 (PA1)</strong> and <strong>IN2 (PA2)</strong>
  enabled. Scan mode and continuous conversion are on, with 2 ranks in the
  sequencer. The <strong>Analog Watchdog</strong> is configured on Channel 1
  with a high threshold of 2048 (about 1.65 V) for the interrupt version.
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/129b94e4-8a97-4e0d-b63d-5d10e43605b7" alt="CubeMX ADC1 configuration" width="800"/>
</p>

<h3>5. STM32CubeMX GPIO Configuration</h3>
<p>
  GPIO settings for the onboard LEDs. <strong>PF11</strong> is labeled
  <code>LED_R</code> (red) and <strong>PF12</strong> is labeled
  <code>LED_B</code> (blue). Both are configured as push-pull outputs and
  are <strong>active-low</strong>, meaning a logic LOW turns the LED on.
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/8ad1d269-bb2f-4158-857b-e58542fd9e06" alt="CubeMX GPIO configuration" width="800"/>
</p>

<h3>6. STM32CubeMX NVIC Configuration</h3>
<p>
  Nested Vectored Interrupt Controller settings. The <strong>ADC global
  interrupt</strong> is enabled here so the Analog Watchdog can trigger
  an interrupt when the input voltage on PA1 crosses the threshold. This
  is what makes the interrupt version of the lab work.
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/21d68544-24dc-42b7-9a14-ae2adf38ca22" alt="CubeMX NVIC configuration" width="800"/>
</p>

<h3>7. Full Breadboard Wiring</h3>
<p>
  Complete hardware setup showing the RT-Spark connected to the breadboard.
  The potentiometer and the two 1 MΩ reference resistors are wired into the
  board, with jumper wires running to PA1, PA2, 3.3 V, and GND on the
  RT-Spark headers.
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ac7d9de7-1d96-400b-87cf-4717974f3fe7" alt="Full breadboard wiring" width="400"/>
</p>

<h3>8. Potentiometer and R1/R2 Reference Divider</h3>
<p>
  Close-up of the two voltage sources. The <strong>potentiometer</strong>
  (wiper → PA1) provides the variable voltage that sweeps from 0 V to 3.3 V.
  The two <strong>1 MΩ resistors</strong> in series form the fixed reference
  divider, with their middle node (→ PA2) sitting at about 1.65 V.
</p>
<p align="center">
  <img rc="https://github.com/user-attachments/assets/d07521c9-4970-49fd-9e12-b98cd04513b3" alt="Potentiometer and reference divider close-up" width="400"/>
</p>

<h3>9. Final Result</h3>
<p>
  The working comparator in action. As the potentiometer is rotated, the
  onboard LED changes color at the threshold voltage. Below ~1.65 V the LED
  is blue, and above ~1.65 V it switches to red, confirming that the
  software comparator is functioning correctly.
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2e770519-632f-43d3-b5ef-f101e4ba69ac" alt="Final result showing LED color change" width="400"/>
</p>

<hr>

<h2>Laboratory Questions and Answers</h2>

<h3>Q2. What is the measured 3V3 supply rail voltage?</h3>
<p>
  The 3V3 rail measured with a multimeter is about <strong>3.30 V</strong>.
  This is the supply voltage that powers both the potentiometer and the
  reference divider. The exact value can be slightly different depending on
  the USB port (usually between 3.25 V and 3.35 V).
</p>
<p>
  <code>V3v3 = 3.30 V</code>
</p>

<h3>Q3. At what input voltage does the LED change color (measured)?</h3>
<p>
  The LED changes color at about <strong>1.65 V</strong> on the potentiometer
  wiper. This is measured by slowly turning the knob while watching the
  multimeter, and noting the voltage at the exact moment the LED switches
  between blue and red.
</p>
<p>
  Real-world resistors are not perfect, so the measured switching point may
  be slightly different (somewhere between 1.55 V and 1.75 V is normal).
</p>

<h3>Q4. At what input voltage do you expect the LED to change color? Does this match the code?</h3>
<p>
  The expected switching voltage comes from the resistor divider formula:
</p>
<p>
  <code>VCompPlus = V3v3 × R2 / (R1 + R2) = 3.30 × 1M / (1M + 1M) = 1.65 V</code>
</p>
<p>
  So the LED <em>should</em> change color at <strong>1.65 V</strong>.
  <strong>Yes, this matches the code.</strong> The polling code compares
  the two ADC readings directly with <code>adc_buf[0] &gt; adc_buf[1]</code>,
  which means the LED flips exactly when the potentiometer voltage equals
  the reference voltage. The math and the code agree.
</p>

<h3>Q5. After switching to interrupts, what has changed?</h3>
<p>
  The <strong>threshold voltage stays the same</strong> (still about 1.65 V),
  but the way the program works is different:
</p>
<ul>
  <li>
    <strong>The CPU is no longer busy.</strong> In polling mode, the main
    loop kept checking the ADC over and over. With interrupts, the main
    loop is free to do other tasks.
  </li>
  <li>
    <strong>The LED reacts only when the voltage actually crosses the
    threshold.</strong> The Analog Watchdog fires an interrupt only at the
    moment of crossing, instead of constantly comparing values.
  </li>
  <li>
    <strong>The response is faster and uses less power.</strong> This is
    how real-world comparator monitors are built in efficient firmware.
  </li>
</ul>

<h3>Q6. How do you modify the resistors to change the LED color at 1 V?</h3>
<p>
  We need the reference voltage on PA2 to be 1 V instead of 1.65 V. Using
  the divider formula:
</p>
<p>
  <code>1.0 V = 3.30 V × R2 / (R1 + R2)</code>
</p>
<p>
  Solving for the ratio: <code>R2 / (R1 + R2) ≈ 0.303</code>.
</p>
<p>Easy resistor combinations that work:</p>
<ul>
  <li><strong>R1 = 1 MΩ, R2 = 470 kΩ</strong> → gives about 1.05 V ✓</li>
  <li><strong>R1 = 2.2 MΩ, R2 = 1 MΩ</strong> → gives about 1.03 V ✓</li>
  <li><strong>R1 = 220 kΩ, R2 = 100 kΩ</strong> → gives about 1.03 V ✓</li>
</ul>
<p>
  After swapping the resistors, the multimeter should read about 1 V on
  PA2, and the LED will switch color when the potentiometer reaches 1 V
  instead of 1.65 V. No code changes are needed because the comparator
  logic still just compares PA1 against PA2.
</p>

<hr>

<h2>Files in This Repository</h2>

<ul>
  <li><code>main.c</code>: main application code with the comparator logic (polling and interrupt versions)</li>
  <li><code>Lab8_Comparator.ioc</code>: STM32CubeMX configuration file</li>
  <li><code>images/</code>: photos and CubeMX screenshots</li>
</ul>

<hr>

<h2>How to Build</h2>

<ol>
  <li>Open <strong>STM32CubeIDE</strong></li>
  <li>Import the project folder</li>
  <li>Click the hammer icon to <strong>Build</strong></li>
  <li>Click the play icon to <strong>Flash</strong> to the RT-Spark board</li>
  <li>Connect the potentiometer wiper to <strong>PA1</strong>, the R1/R2 reference junction to <strong>PA2</strong>, and supply 3.3 V and GND to the breadboard rails</li>
  <li>Turn the potentiometer and observe the onboard LED change color at the threshold voltage</li>
  <li>To switch between polling and interrupt mode, edit this line in <code>main.c</code>:
    <code>#define USE_INTERRUPT 0</code> (use <code>0</code> for polling or <code>1</code> for interrupt), then rebuild and flash</li>
</ol>

<hr>

<p>
  <em>Jhanaloden Dipantar</em><br>
  <em>May 2026</em><br>
  <em>BCA143 Firmware Programming</em><br>
  <em>Mindanao State University - Iligan Institute of Technology</em>
</p>
