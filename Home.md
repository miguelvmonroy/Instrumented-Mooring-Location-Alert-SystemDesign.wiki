
![image](https://github.com/user-attachments/assets/9d87110c-91c6-411b-bdc2-9bb8a44dcb42)



Error al tratar de instalar la libreria serial y tendria que ser pyserial
error en terminal de vscode

PS C:\Users\Antonio> & C:/Users/Antonio/AppData/Local/Programs/Python/Python312/python.exe h:/file/rak3172_test.py
Iniciando prueba del RAK3172...
Traceback (most recent call last):
  File "h:\file\rak3172_test.py", line 11, in send_at_command      
    with serial.Serial(PORT, BAUDRATE, timeout=5) as ser:
         ^^^^^^^^^^^^^
During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "h:\file\rak3172_test.py", line 28, in <module>
    response = send_at_command("AT")
               ^^^^^^^^^^^^^^^^^^^^^
  File "h:\file\rak3172_test.py", line 19, in send_at_command
    except serial.SerialException as e:
           ^^^^^^^^^^^^^^^^^^^^^^
AttributeError: module 'serial' has no attribute 'SerialException'
PS C:\Users\Antonio> pip --version
pip 24.3.1 from C:\Users\Antonio\AppData\Local\Programs\Python\Python312\Lib\site-packages\pip (python 3.12)
PS C:\Users\Antonio>

Solución:

- Paquete correcto usado:
`pip install pyserial`

- Verifica si el paquete instalado es el correcto:
`pip show pyserial`

- Si pyserial está correctamente instalado, asegúrate de que no haya un conflicto con otro módulo llamado serial. Para confirmarlo, ejecuta este comando en el intérprete de Python:

`import serial`

`print(serial.__file__)`

![image](https://github.com/user-attachments/assets/1cc09709-7cef-42ee-b382-fbe58b32ca02)



Liga para instalar Vscode
[Vscode](https://visualstudio.microsoft.com/es/)

Liga para instalar python en tu maquina
[Instalar Python](https://www.youtube.com/watch?v=9o4gDQvVkLU)



