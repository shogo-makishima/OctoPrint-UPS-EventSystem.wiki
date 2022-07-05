# List of triggers:

### [1] **ON_POWER_OFF** <br/><br/> _Call when power cable is found_
### [2] **ON_POWER_OFF** <br/><br/> _Call when power cable is lost_
### [3] **ON_CHARGE_CHANGE [charge] [mode]** <br/><br/> _Call when battery state is (FULLY_CHARGE | CHARGING | DISCHARGING) and current charge = trigger charge_
#### charge [int] -> 0...100
> _Current battery charge [0, 100]_
#### mode [str] -> FULLY_CHARGE | CHARGING | DISCHARGING
> _Battery state_