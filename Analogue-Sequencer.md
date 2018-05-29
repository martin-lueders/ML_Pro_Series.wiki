
## The Analogue Sequencer

![Analog Sequencer](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/Analog_Sequencer.png)

This module emulates a typical analogue 3 row, 16 step sequencer. It contains 3 identical sequencer rows.

![Analog Sequencer Row](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/AS_row.png)

Each row consists of three main sections:
* Transport section on the left,
* Step value section in the middle,
* Output section on the right.

### Transport section

![Analog Sequencer Transport](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/AS_transport.png)


In the transport section, there are 4 trigger inputs for _forward (>)_, _backward (<)_, _random (Rand)_ and _reset (Reset)_. _reset_, which can also be invoked by the red button under the jack, puts the sequencer in the reset-stage, which is before step 1 and after step 16.

The region of active steps can be set with the _Min_ and _Max_ knobs and the corresponding CV inputs. _Stride_ determines how many steps are progressed for each trigger on _forward_ or _backward_.

### Values section

![Analog Sequencer Values](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/AS_values.png)

For each step, there is a knob setting the voltage for that step. The LED button underneath indicates the active step and can also be used to manually select a step. The switch for every step determines the mode: in the upper position the step is active, including trigger and gate signals. In the middle position, the step is used, but no trigger and 0 gate is given, and in the lower position, the step is skipped.

### Output section

![Analog Sequencer Transport](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/AS_transport.png)

The main outputs are _Out_, _Gate_ and _Trigger_. The value of _Out_ is determined by the knob for the active step, scaled to the selected _Range_, plus the voltage on the _Transpose_ input. The red switch determines whether the voltage is quantized to semitones (_s_), octaves (_o_) or unquantized (_-_).

The _First_ and _Last_ jacks give 10V for the first or last step, respectively, 0V otherwise.

Finally, the small buttons in the transport section can initialise (_I_), randomise (_R_), copy (_C_) and paste (_P_) the voltage part (red) or the trigger part (blue) of a row. The copy/paste buffer also works between different instances of the analogue sequencer and also for the memory sequencer. (see tips and tricks below).






### The Memory Sequencer


![Memory Sequencer](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/Memory_Sequencer.png)

The Memory Sequencer shares many features with the Analogue Sequencer. In particular, the transport section is identical. However, instead of three independent rows, it contains one _memory_ or _input_ row, which is used to write voltages into a buffer, and two sequencer rows which read out this common buffer, usually at different speeds or within different ranges. 

**Step section**

The lower two rows, which are the _sequencer rows_ work in a similar way to the Analogue Sequencer, with the important difference that they don't have voltage knobs, but read the values from the buffer. The stored values for a given step can be overridden by a voltage input to the corresponding jack in the light grey row of jacks.

The first row, or _memory_ row of the sequencer is used to write or modify the sequence.  
The green LED buttons work the same way as in the Analogue Sequencer. The red LED buttons can be used to lock a step and prevent the value from being overwritten.

The voltage at the _In_ jack can be written into the active step by the _Push_ button, or a trigger impulse at the corresponding input jack. If the mode switch is set to _Auto_ the _In_ voltage is automatically written into a step after the transport section has progressed to the new step.  

The voltage for each step can also be obtained by the output jacks in the dark grey row of jacks.

**Memory section**

On the right of the Memory Sequencer is a section, containing a bank of 8 memory slots. Each can contain a set of 16 voltages. The _Write_ buttons snd jacks transfer the current buffer into the corresponding memory slot, while _Read_ reads them back into the active buffer.  

A trigger pulse on the _Pull_ jack reads only the value for the active step from the memory into the current buffer. In this way, different stored sequences can be slowly morphed.

 
