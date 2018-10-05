
## The Analogue Sequencer

![Analog Sequencer](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/Analogue_Sequencer.png)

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

The small buttons in the transport section can initialise (_I_), randomise (_R_), copy (_C_) and paste (_P_) the voltage part (red) or the trigger part (blue) of a row. The copy/paste buffer also works between different instances of the analogue sequencer and also for the memory sequencer. (see tips and tricks below).



### Values section

![Analog Sequencer Values](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/AS_values.png)

For each step, there is a knob setting the voltage for that step. The LED button underneath indicates the active step and can also be used to manually select a step. The switch for every step determines the mode: in the upper position the step is active, including trigger and gate signals. In the middle position, the step is used, but no trigger and 0 gate is given, and in the lower position, the step is skipped.

### Output section

![Analog Sequencer Output](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/AS_outputs.png)

The main outputs are _Out_, _Gate_ and _Trigger_. The value of _Out_ is determined by the knob for the active step, scaled to the selected _Range_, plus the voltage on the _Transpose_ input. The red switch determines whether the voltage is quantized to semitones (_s_), octaves (_o_) or unquantized (_-_).

The _First_ and _Last_ jacks give 10V for the first or last step, respectively, 0V otherwise.

An video tutorial can be found [here](https://www.youtube.com/watch?v=-2N54Tn570s&t=2s).



