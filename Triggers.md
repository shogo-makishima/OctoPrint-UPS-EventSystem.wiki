# List of triggers:

### **ON_POWER_OFF** <br/><br/> _&nbsp;&nbsp;Call when power cable is found_
### **ON_POWER_OFF** <br/><br/> _&nbsp;&nbsp;Call when power cable is lost_
### **ON_CHARGE_CHANGE [charge] [mode]** <br/><br/> _&nbsp;&nbsp;Call when battery state is (FULLY_CHARGE | CHARGING | DISCHARGING) and current charge = trigger charge_
#### &nbsp;&nbsp;&nbsp; charge [int] -> 0...100
> _Current battery charge [0, 100]_
#### &nbsp;&nbsp;&nbsp; mode [str] -> FULLY_CHARGE | CHARGING | DISCHARGING
> _Battery state_