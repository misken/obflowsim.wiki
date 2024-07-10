# Key features planned for inclusion in Model1

* multiple patient arrival streams including spontaneous labor, scheduled c-sections and scheduled inductions,
* multiple patient types based on arrival stream, whether or not labor is augmented, and whether or not a c-section is performed,
* ability to model standard unit configurations such as LDR+PP and LDRP,
* detailed statistics regarding patient flow and unit occupancy (including time of day and day of week dependencies),
* ability to model impacts of patients blocked due to insufficient downstream capacity,
* YAML configuration files for defining simulation scenarios and experimental settings (e.g. run length, warmup time, number of replications),
* a CLI for running simulation scenarios,
* detailed tracing and logging for debugging,
* output logging for custom statistical analysis,
* design architecture that lends itself to model improvements and changes.

## Model scope

Model should be able to handle:

* static routing
* Standard 11 patient types
* Standard 3 configurations: LDR, LDRP, traditional
* blocking
* stationary and time-dependent occupancy stats
* random arrivals, scheduled arrivals, urgent arrivals

Primarily designed for:

* observation
* labor and delivery 
* recovery
* CSection procedure room
* LDR
* LDRP
* PP

Typical system configurations are:

* obs ---> LDR --> PP
* obs ---> LDRP 
* obs ---> LD --> R --> PP

