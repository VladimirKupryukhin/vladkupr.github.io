
The board itself would have some basic electronics. Most importantly an analog-to-digital (ADC) converter in order
to send back the temperature data. Additional protection such as diodes and fuses would also be installed. These
components are expensive as they need to possess a higher temperature rating than what most integrated circuits are
certified at. <br/><br/>

A custom cable harness would connect to the board to supply the different voltages to power the DC-DC devices
and to facilitate communication with the integrated circuits on the board itself.<br/><br/>

A secondary data external acquisition board powered by a Raspberry Pi Pico microcontroller would communicate with
the ADCs and send data over to a computer to record the data. This board would also expose banana cable inputs for
the different voltages to be supplied.<br/><br/>