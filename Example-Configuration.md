```
[TEMPLATE]

[[PID_Controller]]
Kp = 100.
Ki = 10.
Kd = 30.
input = REQUIRED
target = 0.0

[[gate]]
input = REQUIRED
disabler = false

[Controllers]

[[Hot_End_Controller]]
type = PID_Controller
input = Hot_End_Temperature
Kp = M301_P
Ki = M301_I
Kd = M301_D
target = Hot_End_Target

[[M301_P]]
type = gcode
code = "M301"
subcode = "P"
default = 98

[[Hot_End_Target]]
type = gcode
code = "M301"
subcode = "P"
default = 0

[[Maximum_Hot_End_Temperature]]
type = gcode
code = "M143"
default = 260

[[Reset_Temperature_Fault]]
type = gcode
code = "M562"

[[Temperature_Fault]]
type = FlipFlop
set = Hot_End_Alarm
reset = Reset_Temperature_Fault

[[Hot_End_Protection]]
type = gate
input = Hot_End_Controller
disabler = Temperature_Fault
output = Hot_End_Heater
```