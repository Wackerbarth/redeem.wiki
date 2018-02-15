The scheme is based on a class-based collection of control functions.

I approach the design much as I would if I were implementing it with C++ classes.

Each element of the control system is an instance of a sub-class of a general functional unit. The configuration file drives a "factory" which generates those instances and the interconnections between them.

The basic model is a form of publisher/subscriber. Each unit, identified by its name as a subsection, e.g. `[[Some_unit]]`, supports a list of subscribing inputs from other units.

Each unit is described in the (cascading) configuration by its type and a dictionary entry for each named input. Each of those named inputs corresponds to a "setter" function within the code implementing the unit subclass.

> `[[My_Widget]]`
> `type = Widget`
> `first_input = Left_Sensor`
> `another = Right_Widget`
> `gain = 3.0`

This would describe an instance of "Widget" which we call "My_Widget".
It has some input functions:
set_first_input(), set_another(), and set_gain().

The set_first_input() is subscribed to the output of the "Left_Sensor" unit and gets called whenever the value of that sensor changes.

Intrinsic to each unit is the "disabled" input whose default configuration is false.
However, "disabled = true" will have the same effect as if the unit never existed. This will allow us a mechanism to cancel units in a default.cfg if the user doesn't want them.

I suggest that we distinguish between the names silk-screened on the cape and their logical usage. Within the configuration file, we would provide "alias" units which provide the effective translation between the namespaces. This provides a hook by which the user can describe the actual wiring of the machine.