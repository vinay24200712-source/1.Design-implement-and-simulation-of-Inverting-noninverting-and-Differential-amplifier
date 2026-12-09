# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/c310db90-a749-460b-9c8c-ad8d2752327a" />

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/777a9d37-3aff-459a-b04b-4c3aafb6aca3" />


  **MODEL GRAPH:**

<img width="1600" height="1138" alt="image" src="https://github.com/user-attachments/assets/d09169dc-3b76-4fff-ae29-ec43323905f5" />
output graph:
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/731f69b0-adec-4e18-b1e3-33660d8510f7" />

  **TABULATION:**
 <img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/10a51180-772e-4317-8077-8558c0d63bc4" />


**MODEL CALCULATION:**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/4ea4cf29-4ebe-488e-9d60-fcabe0438f71" />
**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/c9a222c5-f62f-4086-b3d6-f1d159145a69" />


  **MODEL GRAPH:**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/a20cd187-b89c-4434-85fc-0f92187c68e9" />
output graph:
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/d0ab62e1-c087-40f6-9d6f-873c5b23bbf1" />

  **TABULATION:**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/56f1bdf8-e0e3-4f5c-b20f-f62dbdf993c4" />

  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/be9efed0-28de-4d7a-acb5-d873a710176d" />


  **MODEL GRAPH:**

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/cf711010-af8a-46a8-a690-0cf11e6369df" />

output graph:

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/06c35851-909b-4c8e-aa5e-4db9ed566e2a" />


  **TABULATION:**

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/50d8c0d9-4025-4f68-a64b-1cdad938863c" />


**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
   
  **CIRCUIT and Waveform**
    <img width="1536" height="472" alt="WhatsApp Image 2026-07-30 at 9 11 57 AM (2)" src="https://github.com/user-attachments/assets/8b9cc114-ead9-4e89-a9c5-3f1aeaa3f1d2" />
  
<img width="1372" height="381" alt="WhatsApp Image 2026-07-30 at 9 11 57 AM (1)" src="https://github.com/user-attachments/assets/ba3e6893-2519-4e1f-9c08-d50306d6013f" />

<img width="1473" height="391" alt="WhatsApp Image 2026-07-30 at 9 11 57 AM" src="https://github.com/user-attachments/assets/abfb8df5-5c86-4f82-8c17-b9e85442c831" />
**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 






