```
[TYPES]

[[PID_Controller]]
Kp = 100.
Ki = 10.
Kd = 30.
input = REQUIRED
target = 0.0

[[gated]]
input = REQUIRED
disabler = false

[CONTROL_UNITS]

[[Hot_End_Controller]]
type = PID_Controller
input = Hot_End_Temperature
Kp = M301_P
Ki = M301_I
Kd = M301_D
target = Hot_End_Target

[[M301_P]]
type = setting
code = "M301"
subcode = "P"
default = 98

[[Hot_End_Target]]
type = setting
code = "M104"
subcode = "S"
default = 0

[[Maximum_Hot_End_Temperature]]
type = setting
code = "M143"
default = 260

[[Reset_Temperature_Fault]]
type = setting
code = "M562"

[[Temperature_Fault]]
type = FlipFlop
set = Hot_End_Alarm
reset = Reset_Temperature_Fault

[[Hot_End_Protector]]
type = gated
input = Hot_End_Controller
disabler = Temperature_Fault
output = Hot_End_Heater

[SETTINGS]
# These are a shorthand version of CONTROL_UNITS which have type = setting

[[M301_I]]
code = "M301"
subcode = "I"
default = 10.2

[[M301_D]]
code = "M301"
subcode = "D"
default = 100.00

```