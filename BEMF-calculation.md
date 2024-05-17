### Calculation of Back EMF (`V_{BEMF}`) for a 3V Motor with Maximum 120mA

**Given data:**
- Rated Voltage (`V_{rated}`): 3V
- Maximum Current (`I_{max}`): 120mA (or 0.120A)
- Coil Resistance (`R_{motor}`): To be determined (Let's call it `R`)

#### Calculating Motor Resistance (`R_{motor}`):

First, we need to find the resistance of the motor (`R_{motor}`). We know that at maximum current, the voltage drop across the motor's resistance is equal to the rated voltage:

`V_{rated} = I_{max} \times R_{motor}`

`R_{motor} = \frac{V_{rated}}{I_{max}}`

`R_{motor} = \frac{3V}{0.120A} = 25 \Omega`

#### Calculating Back EMF (`V_{BEMF}`):

Now, we can use this resistance value to calculate the back EMF (`V_{BEMF}`):

`V_{BEMF} = (V_{rated} - (I_{NL} \times R_{motor}))`

`V_{BEMF} = (3V - (0.02A \times 25 \Omega))`

`V_{BEMF} = (3V - 0.5V) = 2.5V`

So, with a maximum current of 120mA, the estimated back EMF voltage (`V_{BEMF}`) of the motor is approximately 2.5 volts.
