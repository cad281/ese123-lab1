# ESE 123 Lab 1: DC Power Supply & Ohm's Law

**Interactive page:** https://cad281.github.io/ese123-lab1/

All labs: [⌂ Home](https://cad281.github.io/ese123-fall2026/) · [Lecture notes](https://cad281.github.io/ese123-fall2026/lecture/) · [Lab 1: DC Power & Ohm's Law](https://cad281.github.io/ese123-lab1/) · [Lab 2: Digital Multimeter](https://cad281.github.io/ese123-lab2/) · [Lab 3: SPICE & Soldering](https://cad281.github.io/ese123-lab3/) · [Lab 4: Function Generator & Scope](https://cad281.github.io/ese123-lab4/) · [Lab 5: Capacitors & Scope](https://cad281.github.io/ese123-lab5/) · [Lab 6: Operational Amplifiers](https://cad281.github.io/ese123-lab6/) · [Lab 7: Assembly Language & Buzzer](https://cad281.github.io/ese123-lab7/) · [Lab 8: SOS in C](https://cad281.github.io/ese123-lab8/) · [Lab 9: Stopwatch & Timer](https://cad281.github.io/ese123-lab9/) · [Lab 10: Crystal & Clock](https://cad281.github.io/ese123-lab10/) · [Lab 11: ADC & USB Charger](https://cad281.github.io/ese123-lab11/) · [Lab 12: USB-C & Final Assembly](https://cad281.github.io/ese123-lab12/)

This guide is written by a TA for students taking ESE 123 who are new to electrical engineering. It explains **what** you do in Lab 1, **why** each step matters, and **how** to do it on the bench. The interactive page simulates the power supply and the circuits so you can predict your readings before you take them.

---

## What this lab is about

| You will… | Using… |
|---|---|
| Work out the safe power, current and voltage limits for a resistor | Pre-lab formulas (P = I²R = V²/R) |
| Learn the two operating modes of a bench supply: **constant voltage (CV)** and **constant current (CC)** | Keysight E36312A triple-output DC supply, channel 2 |
| Measure a 1 Ω resistor's current at many voltages and find its resistance from the slope | Google Sheets scatter chart + trendline |
| Show that an LED does **not** obey Ohm's law | Blue LED, channel 3, CC and CV sweeps |

## Why it matters

- **Ohm's law (V = IR)** is the most-used equation in this course. Measuring it yourself shows where it works (resistors) and where it doesn't (LEDs, diodes).
- **Every circuit you build this semester is powered by a bench supply.** Knowing CV vs CC, and always setting a current limit first, protects your parts and you.
- **Derating** (using parts below their maximum rating) is standard engineering practice. Parts run cooler, last longer and don't burn fingers.
- **Fitting a line to data** is how engineers pull one reliable number out of many slightly noisy readings.

## How to do it, step by step

### Pre-lab: safe limits
1. Our resistors are rated **¼ W**. Derate by 2 → **P_max = ⅛ W = 0.125 W**.
2. For the 1 Ω resistor: **I_max = √(P_max / R) = √(0.125 / 1) = 0.354 A** and **V_max = √(P_max · R) = 0.354 V**.
3. You will type I_max into the supply as its current limit. That limit is what keeps the resistor safe.

### Part 1: setting up the supply (steps 5–13)
1. Sign in to the lab PC with your NetID. Open a blank Google Sheet; label column A `Voltage (V)` and column B `Current (A)`.
2. Connect the **1 Ω resistor (brown-black-gold-gold)** to **channel 2** with alligator clips or mini-grabbers. Red lead to +, black to −. A resistor has no polarity.
3. Power on, press the green **channel 2** selector (top right).
4. **Set the current limit first** to I_max (0.354 A). Check the voltage setpoint is 0.
5. Press the green **ON** button under channel 2. You should read 0 V and 0 A in **CV** mode.

### Part 2: the sweep (steps 14–17)
1. Raise the voltage **0.05 V** at a time. Use the keypad once (highlight the field, type `.05`, press **Enter**; nothing happens until Enter), then the knob (slow turns = 1 mV per click; fast turns jump faster).
2. At every step record **V, I and the mode (CV/CC)** to full displayed precision.
3. Keep going until the display says **CC**. The current is now pinned at the limit and the voltage stops following the setpoint. That is the end of the sweep.
4. Turn the output **OFF**.

### Part 3: the chart (steps 18–23)
1. Select only the numbers → **Insert → Chart** → Chart type **Scatter**.
2. **Customize → Series → Trendline ✓ → Label: Use Equation**. You get `y = mx + b`.
3. **m is the conductance G in siemens (A/V). R = 1/m.** Screenshot the chart for your report.

### Part 4: the blue LED
1. Get a blue LED from your TA. **Set channel 3's voltage limit to 3.3 V first.**
2. The **long lead is the anode (+)**. Connect it to the red terminal of channel 3.
3. **CC sweep:** set the current to 5, 10, 15 and 20 mA and record V each time. Expect about **2.7–3.0 V**.
4. **CV sweep:** set the current limit back to 20 mA, then set the voltage to 0, 0.5, 1.0, 1.5, 2.0 and 2.5 V. Expect almost **zero current**, because the LED is not on yet.
5. Plot all points together with a linear trendline. Notice how badly a straight line fits.
6. **Differential resistance** Δr = ΔV/ΔI: use the two highest-voltage points (about 15 Ω) and the two lowest (enormous, because ΔI ≈ 0).
7. Show your TA both plots, clean up, and return unused parts.

## What you should observe, and why

| Observation | Why it happens |
|---|---|
| Current rises in a straight line with voltage | A resistor is **ohmic**: I = V/R with constant R. |
| Measured R is a bit above 1 Ω (often 1.05–1.10 Ω) | The supply measures at its own terminals, so the **clips, leads and contacts** (~0.05–0.1 Ω) count as part of "the resistor". That's 5–10% of 1 Ω. |
| The supply switches from CV to CC near 0.35 V | Holding the voltage would need more than the 0.354 A limit, so it holds the current instead and lets the voltage drop to I_limit × R. |
| Readings stay at 0 with the output off | The output enable button disconnects the channel; setpoints alone don't drive anything. |
| LED current is ~0 below 2.5 V, then rises steeply | An LED needs a minimum "turn-on" voltage before it conducts. Above that, current grows almost exponentially. |
| Linear trendline through LED data is a poor fit | Non-ohmic device: there is no single resistance, only Δr at a given point. |

## Formula sheet (what, when, example)

### Ohm’s law

```
V = I · R
```

**Use it when:** You know two of voltage, current and resistance for a resistor and need the third. Only works for ohmic devices (resistors), not LEDs.

- `V`: voltage across the part (V)
- `I`: current through it (A)
- `R`: resistance (Ω)

**Example:** 0.30 V across 1 Ω → I = 0.30 / 1 = 0.30 A.

### Power

```
P = I · V = I² · R = V² / R
```

**Use it when:** Checking how hot a part gets. Pick the form that uses what you know: I and V, or I and R, or V and R.

- `P`: power turned into heat (W)

**Example:** 0.354 A through 1 Ω → P = 0.354² × 1 = 0.125 W.

### Derated power limit

```
Pmax = Prated / derating factor
```

**Use it when:** Before choosing setpoints. We derate by 2 for cooler, safer, more reliable parts.

- `Prated`: manufacturer rating (¼ W for our resistors)

**Example:** ¼ W / 2 = ⅛ W = 0.125 W.

### Maximum safe current

```
Imax = √(Pmax / R)
```

**Use it when:** Setting the current limit on the supply so the resistor can never exceed Pmax.

**Example:** √(0.125 / 1) = 0.354 A for the 1 Ω resistor.

### Maximum safe voltage

```
Vmax = √(Pmax · R)
```

**Use it when:** Knowing the highest voltage you can apply in CV mode.

**Example:** 20 Ω, 5 W derated by 2: √(2.5 × 20) = 7.071 V.

### Conductance

```
G = 1 / R   (units: siemens, S = A/V)
```

**Use it when:** Reading your I-vs-V trendline. The slope m is G, so R = 1/m.

**Example:** Trendline y = 0.926x + 0.0002 → G = 0.926 S → R = 1.080 Ω.

### Supply mode (CV or CC)

```
if Vset / R ≤ Ilimit → CV, V = Vset
else → CC, I = Ilimit, V = Ilimit · R
```

**Use it when:** Predicting what the E36312A display will show, and recognising when your sweep has hit the current limit.

**Example:** Vset = 0.40 V, R = 1.07 Ω needs 0.374 A > 0.354 A → CC at 0.379 V.

### Differential resistance

```
Δr = ΔV / ΔI
```

**Use it when:** Describing a non-ohmic device (LED) at one spot on its curve, using two neighbouring data points.

**Example:** LED: 2.914 V @ 15 mA and 2.990 V @ 20 mA → Δr = 0.076 / 0.005 = 15 Ω.

### Percent error

```
error = (measured − nominal) / nominal × 100%
```

**Use it when:** Comparing your result with the part’s labelled value or a calculation. Keep the sign.

**Example:** Measured 1.08 Ω vs nominal 1 Ω → +8%.

### Tolerance range

```
Rnominal × (1 ± tolerance)
```

**Use it when:** Deciding if a part is within spec. Gold band = ±5%.

**Example:** 1 Ω ±5% → 0.95 Ω to 1.05 Ω.


## Practice questions

Same concepts and formulas as the Brightspace quiz, with new numbers (not the real quiz questions). Try each one before opening the answer.

**Q1.** A 47 Ω, ½ W resistor is derated by a factor of 2. What is the largest current you should allow?

<details><summary>Show answer</summary>

**72.9 mA**. Pmax = 0.5/2 = 0.25 W. Imax = √(Pmax/R) = √(0.25/47) = 0.0729 A.

</details>

**Q2.** Same 47 Ω resistor and derating. What is the largest voltage you should apply?

<details><summary>Show answer</summary>

**3.43 V**. Vmax = √(Pmax·R) = √(0.25 × 47) = √11.75 = 3.43 V.

</details>

**Q3.** A 220 Ω resistor has 3.3 V across it. Find the current and the power.

<details><summary>Show answer</summary>

**15.0 mA, 49.5 mW**. I = V/R = 3.3/220 = 0.015 A. P = V·I = 3.3 × 0.015 = 0.0495 W (or V²/R = 10.89/220).

</details>

**Q4.** What is the smallest resistor you could put across a 12 V supply and keep it at or below ⅛ W?

<details><summary>Show answer</summary>

**1152 Ω**. P = V²/R → R = V²/P = 144/0.125 = 1152 Ω. A smaller R would draw more power.

</details>

**Q5.** A supply is set to 5 V with a 20 mA current limit and drives a 100 Ω resistor. Which mode is it in, and what does the display show?

<details><summary>Show answer</summary>

**CC: 20 mA, 2.00 V**. Holding 5 V would need 5/100 = 50 mA > 20 mA, so it switches to CC. I = 20 mA, V = I·R = 0.020 × 100 = 2.00 V.

</details>

**Q6.** Your Sheets trendline for a resistor is y = 0.0213x + 0.0001 (y in A, x in V). What is the resistance, and the % error from a nominal 47 Ω?

<details><summary>Show answer</summary>

**46.9 Ω, −0.2%**. Slope = conductance G = 0.0213 S. R = 1/G = 46.95 Ω. Error = (46.95 − 47)/47 × 100% ≈ −0.1 to −0.2%.

</details>

**Q7.** An LED reads 2.85 V at 10 mA and 2.93 V at 15 mA. What is its differential resistance there?

<details><summary>Show answer</summary>

**16 Ω**. Δr = ΔV/ΔI = (2.93 − 2.85)/(0.015 − 0.010) = 0.08/0.005 = 16 Ω.

</details>

**Q8.** Is a 1 Ω, ±5% resistor that measures 1.07 Ω within tolerance?

<details><summary>Show answer</summary>

**No**. ±5% of 1 Ω is 0.95–1.05 Ω. 1.07 Ω is 7% high, most likely because lead and clip resistance were included.

</details>


## Report guide

1. Conductance = slope m of the resistor trendline, **in siemens**.
2. Resistance = 1/m.
3. % error vs nominal 1 Ω = (measured − nominal)/nominal × 100%.
4. Is 0.95 ≤ R ≤ 1.05 Ω? Name error sources (lead/clip/contact resistance, supply resolution, heating).
5. LED resistance from the whole-data trendline, and whether the LED obeys Ohm's law.
6. Δr at high current (two highest points).
7. Δr at low current (two lowest points). If ΔI reads 0, Δr is too large to measure here.

Attach both plots, export one PDF, upload to Brightspace, and sign out of the lab PC.

## Safety

- Resistors at high power get **hot**. Don't touch them while powered.
- Always set the **current limit before** raising the voltage.
- If you think you destroyed a part, throw it away so the next group doesn't get it.

---
*Made for ESE 123 students by a TA. The simulations use typical part values; your bench readings will differ by a few percent.*

<!--XQ-START-->
## Lecture notes & exam practice

Read first (from the [ESE 123 lecture notes](https://cad281.github.io/ese123-fall2026/lecture/)):

- [1. Units, forces, voltage, current & power](https://cad281.github.io/ese123-fall2026/lecture/#intro): Electrical engineering starts with one idea: charges push and pull on each other. Moving a charge against that push takes work. Voltage is t…
- [2. Prefixes, ground & current direction](https://cad281.github.io/ese123-fall2026/lecture/#ground): Before measuring anything you need a reference. Heights are measured from sea level; voltages are measured from ground. And every current ne…
- [3. Ohm’s law, sign conventions & resistor power](https://cad281.github.io/ese123-fall2026/lecture/#ohm): A resistor turns voltage into a proportional current: V = I·R. The power it turns into heat is P = V·I = I²R = V²/R. Every resistor has a po…
- [4. Colour code, power rating, derating & standard values](https://cad281.github.io/ese123-fall2026/lecture/#rating): How do you read a resistor, and how hard can you push it? The colour bands give the value and tolerance. The power rating sets the maximum v…
- [5. Real sources: constant voltage / constant current](https://cad281.github.io/ese123-fall2026/lecture/#sources): An ideal voltage source gives any current; a real one can’t. A bench supply has two settings, a voltage limit and a current limit, and the l…

### Exam-style questions for Lab 1

**Q1** (Final review Q9). The slope of a current versus voltage plot is 0.059 A/V. What is the corresponding resistance in ohms?

<details><summary>Answer</summary>

**16.95 Ω**. Slope of I vs V is I/V = 1/R, so R = 1/0.059 = 16.95 Ω.

</details>

**Q2** (Final review Q10). A lab power supply is programmed for 9.28 volts and 0.412 amps. What resistance (in ohms) would draw the maximum power from this supply?

<details><summary>Answer</summary>

**22.52 Ω**. Maximum power is when both limits are hit at once: R = V/I = 9.28/0.412 = 22.52 Ω (P ≈ 3.82 W). Smaller R hits the current limit and the voltage drops; larger R draws less current.

</details>

**Q3** (Practice set Q2 · Circuits). The slope of a current-vs-voltage plot is 0.068 A/V. What is the resistance in ohms?

<details><summary>Answer</summary>

**14.71 Ω**. Slope = I/V = 1/R → R = 1/0.068 = 14.71 Ω.

</details>

**Q4** (Practice set Q3 · Circuits). A lab power supply is programmed for 8.58 V and 0.443 A. What resistance draws the maximum power?

<details><summary>Answer</summary>

**19.37 Ω**. Both limits reached at once: R = 8.58/0.443 = 19.37 Ω.

</details>

**Q5** (Practice set Q21 · Circuits). What is true for Ohm's law? (select all)  applies to all electronic components uses the active sign convention uses the passive sign convention applies to resistors 

<details><summary>Answer</summary>

**Passive sign convention; applies to resistors**. Not all parts are ohmic (LEDs, diodes).

</details>

**Q6** (Practice set Q34 · Circuits). A 47 Ω resistor is on the supply as shown. Set points 22.81 V, 0.529 A. Power in the resistor?

![figure](https://cad281.github.io/ese123-fall2026/practice/images/q34.jpg)

<details><summary>Answer</summary>

**11.070 W**. 22.81/47 = 0.485 A < 0.529 A, so the supply stays in voltage mode: P = V²/R = 22.81²/47 = 11.07 W.

</details>

**Q7** (Midterm review · Lab 1). A 4.7 kΩ resistor is connected to 12 V. Find the current and the power.

<details><summary>Answer</summary>

**I = 2.55 mA, P = 30.6 mW**. I = 12 / 4700 = 2.55 mA
P = V²/R = 144 / 4700 = 0.0306 W = 30.6 mW

</details>

**Q8** (Midterm review · Lab 1). Two points on a resistor’s I-V graph (I on y, V on x): (0.2 V, 40 mA) and (0.6 V, 120 mA). Find G and R.

<details><summary>Answer</summary>

**G = 0.2 S, R = 5 Ω**. G = ΔI/ΔV = (0.120 − 0.040)/(0.6 − 0.2) = 0.08/0.4 = 0.2 S
R = 1/G = 5 Ω

</details>

**Q9** (Midterm review · Lab 1). A 100 Ω resistor is rated ¼ W. What is the largest voltage you can safely put across it?

<details><summary>Answer</summary>

**5 V**. P = V²/R  →  V = √(P·R) = √(0.25 × 100) = √25 = 5 V

</details>

**Q10** (Midterm review · Lab 1). An LED reads (2.90 V, 4 mA) and (3.00 V, 9 mA). Find its differential resistance.

<details><summary>Answer</summary>

**R_d = 20 Ω**. R_d = ΔV/ΔI = (3.00 − 2.90)/(0.009 − 0.004) = 0.10/0.005 = 20 Ω

</details>

**Q11** (Midterm review · Lab 1). The supply is set to 5 V with a 20 mA current limit. You connect 100 Ω. What mode is it in, and what are V and I?

<details><summary>Answer</summary>

**CC mode: I = 20 mA, V = 2 V**. At 5 V the load would draw 5/100 = 50 mA > 20 mA limit.
So the supply switches to CC: I = 20 mA, V = I·R = 0.020 × 100 = 2 V

</details>

**Q12** (Midterm review · Lab 1). You measure a 1 Ω ±5% resistor as 1.04 Ω. What is the % error? Is it within tolerance?

<details><summary>Answer</summary>

**+4%, yes**. % error = (1.04 − 1)/1 × 100% = +4%
Range 0.95–1.05 Ω, so it is within tolerance.

</details>

**Q13** (Midterm review · Lab 1). Why can’t you give one resistance value for an LED?

<details><summary>Answer</summary>

**Its I-V curve isn’t a straight line**. Ohm’s law needs a constant V/I. For an LED, V/I changes a lot with current: almost no current below ~2 V, then current rises exponentially. So it doesn’t obey Ohm’s law.

</details>

<!--XQ-END-->
