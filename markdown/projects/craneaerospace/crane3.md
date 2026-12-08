
### Our Results
Despite some setbacks, which will be explained later, the results the team recorded gave enough material to conclude
that an air-burn-in system could potentially replace the old liquid-burn-in systems. <br/><br/>

However, there are several caveats with this conclusion.<br/><br/>

1) The number of DC-DC converters is less per burn-in board compared to the liquid boards (three vs six). 
This is due to the heat syncs requiring a lot of space on the board to allow for proper air flow. Putting
them in a compact fashion would theoretically worsen the temperature stability. 
2) Putting expensive ADCs (quite literally hundreds of dollars) into a hot environment is a suboptimal design choice.
This would prevent mass production of these boards. The actual design should avoid this.
3) The oven used to test is small with heating and cooling systems built in an asymmetrical way. This asymmetry can
potentially create uneven temperature pockets on the burn-in board.
4) External data acquisition boards add complexity and cost. Potentially design an acquisition unit to support multiple
burn-in boards. 

<br/><br/>