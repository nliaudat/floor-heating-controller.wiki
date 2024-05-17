# In Theory : 

Calculation of Back EMF (VBEMF) for a 3V Motor with Maximum 120mA (HmIP-VDMOT as sample)

Given data:

    Rated Voltage (Vrated): 3V
    Maximum Current (Imax): 120mA (or 0.120A)
    Coil Resistance (Rmotor): To be determined (Let's call it R)

Calculating Motor Resistance (Rmotor):

First, we need to find the resistance of the motor (Rmotor). We know that at maximum current, the voltage drop across the motor's resistance is equal to the rated voltage:

    Vrated = Imax × Rmotor

    Rmotor = Vrated / Imax

    Rmotor = 3V / 0.120A = 25 Ω

Calculating Back EMF (VBEMF):

Now, we can use this resistance value to calculate the back EMF (VBEMF):

    VBEMF = (Vrated - (INL × Rmotor))

    VBEMF = (3V - (0.02A × 25 Ω))

    VBEMF = (3V - 0.5V) = 2.5V

So, with a maximum current of 120mA, the estimated back EMF voltage (VBEMF) of the motor is approximately 2.5 volts.

# In Theory #2 : 

## Calculation of Back EMF (VBEMF) for a 3V Motor with Maximum 120mA and 0.015 A No-load Current
(when valves is opening)

Given data:

    Rated Voltage (Vrated): 3V
    Maximum Current (Imax): 120mA (or 0.120A)
    No-load Current (INL): 0.015A
    Coil Resistance (Rmotor): To be determined (Let's call it R)

Calculating Motor Resistance (Rmotor):

First, we need to find the resistance of the motor (Rmotor). We know that at maximum current, the voltage drop across the motor's resistance is equal to the rated voltage:

    Vrated = Imax × Rmotor

    Rmotor = Vrated / Imax

    Rmotor = 3V / 0.120A = 25 Ω

Calculating Back EMF (VBEMF):

Now, we can use this resistance value to calculate the back EMF (VBEMF):

    VBEMF = (Vrated - (INL × Rmotor))

    VBEMF = (3V - (0.015A × 25 Ω))

    VBEMF = (3V - 0.375V) = 2.625V

So, with a maximum current of 120mA and a no-load current of 0.015A, the estimated back EMF voltage (VBEMF) of the motor is approximately 2.625 volts.

# In Practice : 
## The opamp gain

we have an integrated opamp with 6x gain

## The max BEMF value
The maximum BEMF value mesured is in my case 490mV

With the 6x opamp, it results to approx 80mV really at endstop

If the back EMF (VBEMF) is maximum 80mV (millivolts), then we can directly use this value to calculate the internal resistance of the motor.

If the maximum back EMF (VBEMF) is 80mV, we can directly use this value to calculate the internal resistance of the motor.

Given:

    Back EMF (VBEMF): 80mV (0.080V)
    Rated Voltage (Vrated): 3V

To calculate the internal resistance (Rmotor), we can use Ohm's Law:

    Rmotor = VBEMF / Istall

Where:

VBEMF is the back EMF voltage (0.080V).
Istall is the stall current.

Given that the stall current (Istall) is the maximum current (Imax), which is 120mA or 0.120A, we can calculate Rmotor:

    Rmotor = 0.080V / 0.120A = 0.667Ω

So, the internal resistance (Rmotor) of the motor is approximately 0.667Ω.

## Fallback : 

To calculate the stall voltage (Vstall), you can use Ohm's Law, which states:

    Vstall=Istall×Rmotor

Where:

Istall is the stall current.

Rmotor is the internal resistance of the motor.

Given that the stall current (Istall) is approximately 120mA and the internal resistance (Rmotor) is 0.667Ω, you can calculate Vstall​ as follows:

    Vstall=(0.120A)×(0.667Ω)

    Vstall=0.08004V (80 mV)

So, the stall voltage (Vstall) of the motor is approximately 0.08 volts or 80 millivolts.

_so we're back on our feet again :)_

The BEMF trigger should be 6 x 0.08 = 0.48 **BUT**

# The bump of socket problem in HmIP-VDMOT
HmIP-VDMOT bumps out of its socket frequently. 

I recommend to divid the BEMF value by factor 4.5 to be approx 0.105 mV

The calcutations upper are for motor only, not for gearbox motor as in HmIP-VDMOT.
The viscous friction coefficient cannot be calcutated for such models.



