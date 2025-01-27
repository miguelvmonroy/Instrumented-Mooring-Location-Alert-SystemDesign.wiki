Se anexa liga 

[codigo para detectar COM](https://github.com/miguelvmonroy/Instrumented-Mooring-Location-Alert-SystemDesign/blob/main/comosaberquepuertoseusa.py)
esto con la intención de correrlo en el **idle3** y pueda generar un listado de dispositivos conectados y desconectasdos.


`pi@Pi3B:~/apps/serial $ python3 changes.py`

`Monitoring for USB changes and changes in /dev directory`

`-------------------`

`2021-11-23 12:19:56 - Removed : Bus 001 Device 012: ID 2e8a:0005`

`2021-11-23 12:19:56 - Removed : /dev/serial`

`2021-11-23 12:19:56 - Removed : /dev/ttyACM0`

`-------------------`

`2021-11-23 12:19:59 - Added   : Bus 001 Device 013: ID 2e8a:0005`

`2021-11-23 12:19:59 - Added   : /dev/serial`

`2021-11-23 12:19:59 - Added   : /dev/ttyACM0`

`^C`

`pi@Pi3B:~/apps/serial $`
