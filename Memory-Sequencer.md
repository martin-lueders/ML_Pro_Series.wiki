
## The Memory Sequencer


![Memory Sequencer](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/Memory_Sequencer.png)

The Memory Sequencer shares many features with the Analogue Sequencer. In particular, the transport section is identical. However, instead of three independent rows, it contains one _memory_ or _input_ row, which is used to write voltages into a buffer, and two sequencer rows which read out this common buffer, usually at different speeds or within different ranges. 

## Input row

![Memory Sequencer Input row](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/MS_input_section.png)

The first row, or _memory_ row of the sequencer is used to write or modify the sequence.  
The green LED buttons work the same way as in the Analogue Sequencer. The red LED buttons can be used to lock a step and prevent the value from being overwritten.

The voltage at the _In_ jack can be written into the active step by the _Push_ button, or a trigger impulse at the corresponding input jack. If the mode switch is set to _Auto_ the _In_ voltage is automatically written into a step after the transport section has progressed to the new step.  

The voltage for each step can also be obtained by the output jacks in the dark grey row of jacks.


## Output rows

![Memory Sequencer Output row](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/MS_output_row.png)


The lower two rows, which are the _sequencer rows_ work in a similar way to the Analogue Sequencer, with the important difference that they don't have voltage knobs, but read the values from the buffer. The stored values for a given step can be overridden by a voltage input to the corresponding jack in the light grey row of jacks.


### Memory section

![Memory Sequencer Memory Section](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/MS_memory.png)


On the right of the Memory Sequencer is a section, containing a bank of 8 memory slots. Each can contain a set of 16 voltages. The _Write_ buttons snd jacks transfer the current buffer into the corresponding memory slot, while _Read_ reads them back into the active buffer.  

A trigger pulse on the _Pull_ jack reads only the value for the active step from the memory into the current buffer. In this way, different stored sequences can be slowly morphed.

 A video tutorial can be found [here](https://www.youtube.com/watch?v=115kYvBtALg)

