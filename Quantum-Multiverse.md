![Quantum Multiverse](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/Quantum_Multiverse.png)

**Quantum Multiverse** is a 8-fold scale quantiser. It basically consists of 8 instances of **Quantum**, which share the note selection part, and adds to that a memory section to store and recall scales.

## Note Selection Section

![Note Select Section](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/QU_notes.png)

This section applies to all 8 quantiser rows of the module. Allowed semitones can be set in several ways:

1. By clicking on the LED buttons
2. By sending the corresponding pitch CV (V/Oct) to the _Note_ jack and a trigger pulse to _On_, _Off_ or _Toggle_.

The _Transpose_ input transposes the scale, rather than the pitch of the output. As an example, a C-minor selection, as in the picture, combined with a _F_ V/Oct value on the _Transpose_ jack will output only notes of the F minor scale. The range of notes still is the same as of the quantiser input voltage. E.g. if the signal is a triangular LFO in the range of 0V to 1V, the output notes still will go from C4 to C5 (depending on the VCO module), but stepping through C-F-G#-C.

The _Spread_ knob and CV input affects how the CV inputs of the various quantizer rows are normalled if no cable is connected.

## Quantiser section

The quantiser section consists of 8 independent, identical rows. Each row on it's own behaves like the **Quantum** quantizer. It has 1 _In_ CV jack for the (unquantized) 1 V/Oct pitch input, two switches controlling the mode of operation, a 1 V/Oct quantized _Out_ jack, a _Gate_ and a _Trigger_ output.

![Quantizer Row](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/QU_quantiser_row.png)

The _Mode_ switches determine how the input voltage is quantised to the given scale:

* _Closest_: The incoming pitch is always quantised to the closest allowed semitone. If two possible tones are equally far from the incoming note, the _Up_/_Down_ switch determines which one is chosen.
* _Last_: The _Out_ pitch is kept until the _In_ pitch matches a selected semitone. Only then, the output pitch is updated.
* _Strict_: The incoming pitch is always quantised to the next allows semitone in the direction, given by the _Up_/_Down_ switch.

The _Gate_ goes high (10V) whenever there is a "pitch match". In the _Closest_ and _Strict_ settings, this is always the case, and _Gate_ is always high, except short 0V dips when a the output pitch changes. In the _Last_ mode, _Gate_ is only high when the input pitch matches an allowed semitone.

The _Trigger_ output sends a 1ms pulse whenever the output pitch changes.

## Memory section

**Quantum Multiverse** has a memory section with 8 memory slots.

![Memory Section](https://github.com/martin-lueders/ML_Pro_Series/blob/master/Screenshots/QU_memory.png)

The current selection of notes can be stored into one of the memory locations by clicking on the corresponding _Write_ LED button, or by sending a pulse to the _Write_ input jack. A memory slot can be read back into the active note selection by using the corresponding _Read_ buttons or jacks.


A great demonstration video was made by Omri Cohen:
[Demonstration Video](https://www.youtube.com/watch?v=xTh5fwW2gQE&feature=youtu.be)
