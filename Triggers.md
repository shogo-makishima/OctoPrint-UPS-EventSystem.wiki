# List of triggers:

### **ON_POWER_OFF** <br/><br/> _&nbsp;&nbsp;Call when power cable is found_
### **ON_POWER_OFF** <br/><br/> _&nbsp;&nbsp;Call when power cable is lost_
### **ON_CHARGE_CHANGE [charge] [mode]** <br/><br/> _&nbsp;&nbsp;Call when battery state is (FULLY_CHARGE | CHARGING | DISCHARGING) and current charge = trigger charge_
#### &nbsp;&nbsp;&nbsp; charge [int] -> 0...100
> _Current battery charge [0, 100]_
#### &nbsp;&nbsp;&nbsp; mode [str] -> FULLY_CHARGE | CHARGING | DISCHARGING
> _Battery state_
### **ON_PRINTER_CHANGE_STATE [stateFrom] [stateTrue]** <br/><br/> _&nbsp;&nbsp;Call when octoprint change state from (stateFrom) to (stateTo)_
#### &nbsp;&nbsp;&nbsp; stateFrom [str] -> ANY | OPEN_SERIAL | DETECT_SERIAL | DETECT_BAUDRATE | CONNECTING | OPERATIONAL | PRINTING | PAUSED | CLOSED | ERROR | CLOSED_WITH_ERROR | TRANSFERING_FILE | OFFLINE | UNKNOWN | NONE
> _State printer from_
#### &nbsp;&nbsp;&nbsp; stateTo [str] -> OPEN_SERIAL | DETECT_SERIAL | DETECT_BAUDRATE | CONNECTING | OPERATIONAL | PRINTING | PAUSED | CLOSED | ERROR | CLOSED_WITH_ERROR | TRANSFERING_FILE | OFFLINE | UNKNOWN | NONE
> _State printer to_