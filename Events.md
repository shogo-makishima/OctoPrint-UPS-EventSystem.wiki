# Список событий:

### [1] **PT_LOG | PT_WARNING | PT_ERROR | PT_SUCCESS [s]** <br/><br/> _Вывод строки в консоль_
#### s [str] -> "Hello, World!"
> _Любая строка_
### [2] **PT_PAUSE_PRINT** <br/><br/> _Приостановить печать_
### [3] **PT_PAUSE_RESUME** <br/><br/> _Продолжить печать_
### [4] **PT_SEND_GCODE [gcode] [state]** <br/><br/> _Отправка GCODE на принтер_
#### gcode [str] -> "M115"
> _Строка GCODE_
#### state [str] -> ANY | OPEN_SERIAL | DETECT_SERIAL | DETECT_BAUDRATE | CONNECTING | OPERATIONAL | PRINTING | PAUSED | CLOSED | ERROR | CLOSED_WITH_ERROR | TRANSFERING_FILE | OFFLINE | UNKNOWN | NONE
> _Текущее состояние принтера_