The purpose of the safety FPGA is to do something safe when it sees a Bad Thing happen. 

Basic Strategy
1. RaspPi will communicate each state transition to the CPLD. States are currently defined in the UK design document.
2. Based on the current state (with appropriate delays for the system to settle), the CPLD will force the system to the fail-safe mode if it detects something wrong
3. We will attempt to detect stuck valves using current sensing into the solenoid coil.
4. Fail-safe will consist of simply opening valve D.

_**Specify fail-safe state (valves, alarms, ...)**_
1. xxx
2. xxx

_**List of Bad Things that should cause entry to fail safe condition**_
1. xxx
2. xxx