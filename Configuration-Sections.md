In theory, all of the configurable units could be placed in a single namespace. The entries in that namespace will be placed in a section of the configuration.

I will use `CONTROL_UNITS` as the section name for this discussion. However, that name is arbitrary and can be changed very easily.

Every subsection of the `CONTROL_UNITS` section represents an instance. The name of the subsection identifies the individual instance. Each instance MUST have a `type` which identifies the code that implements the behavior for the instance.

Just to simplify the configuration file, we can add some sections which will be a shorthand for some of the entries to be added to the `CONTROL_UNITS` namespace. Each subsection will have some implied entries, in particular, the `type`. The sections to which this applies will be hard-coded into the configuration parsing system. However, the net effect will be identical to a configuration file in which those entries are fully expanded and placed in the `CONTROL_UNITS` section.

This feature will be most useful in the specification of the hardware components and in linking settings to M-codes which permit run-time changes to those settings.