# Events List:
<br/><br/>
### **PT_LOG | PT_WARNING | PT_ERROR | PT_SUCCESS [s]** <br/><br/> &nbsp;&nbsp;_Output log in logger (print)_
#### &nbsp;&nbsp;&nbsp; s [str] -> "Hello, World!"
> _Any string_
### **PT_PAUSE_PRINT** <br/><br/> &nbsp;&nbsp;_Pause 3D printing_
### **PT_PAUSE_RESUME** <br/><br/> &nbsp;&nbsp;_Resume 3D printing_
### **PT_SEND_GCODE [gcode] [state]** <br/><br/> &nbsp;&nbsp;_Send GCODE to 3D printer_
#### &nbsp;&nbsp;&nbsp; gcode [str] -> "M115"
> _Any GCODE string_
#### &nbsp;&nbsp;&nbsp; state [str] -> ANY | OPEN_SERIAL | DETECT_SERIAL | DETECT_BAUDRATE | CONNECTING | OPERATIONAL | PRINTING | PAUSED | CLOSED | ERROR | CLOSED_WITH_ERROR | TRANSFERING_FILE | OFFLINE | UNKNOWN | NONE
> _Current printer state_
### **PT_SAVE_TEMP** <br/><br/> &nbsp;&nbsp;_Save current temperature to temporary buffer_
### **PT_LOAD_TEMP** <br/><br/> &nbsp;&nbsp;_Load temperature from temporary buffer_