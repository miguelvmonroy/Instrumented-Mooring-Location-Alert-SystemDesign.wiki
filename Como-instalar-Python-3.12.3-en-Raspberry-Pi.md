Ejecute este comando para descargar el último código fuente de Python.
`wget https://www.python.org/ftp/python/3.12.3/Python-3.12.3.tgz`

Terminal

`$ wget https://www.python.org/ftp/python/3.12.3/Python-3.12.3.tgz`
---------------------------------------------------------------------------------------------------------------------------------------------------------
`--2024-05-21 14:23:57--  https://www.python.org/ftp/python/3.12.3/Python-3.12.3.tgz`

`Resolving www.python.org (www.python.org)... 151.101.40.223, 2a04:4e42:7000::223, 2a04:4e42:3000::223, ...`

`Connecting to www.python.org (www.python.org)|151.101.40.223|:443... connected.`

`HTTP request sent, awaiting response... 200 OK`

`Length: 27159482 (26M) [application/octet-stream]`

`Saving to: ‘Python-3.12.3.tgz’`

`Python-3.12.3.tgz          100%[=====================================>]  25.90M  6.07MB/s    in 4.3s`

`2024-05-21 17:24:02 (6.02 MB/s) - ‘Python-3.12.3.tgz’ saved [27159482/27159482]`


---------------------------------------------------------------------------------------------------------------------------------------------------------

Instalar las herramientas de compilación

Ejecútelos para instalar las herramientas de compilación.

`sudo apt update`

`sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev  libsqlite3-dev`

Si lo deseas, también puedes instalar git.

`sudo apt install git`

Configurar, crear y realizar instalación

Descomprima el archivo .tgz y cámbielo al directorio fuente de Python.

`tar -xzvf Python-3.12.3.tgz `

`cd Python-3.12.3/ `


A continuación, ejecutamos configure y make. El comando configure puede tardar varios minutos según tu Raspberry Pi. En mi Raspberry Pi v3, esto tardó unos 45 minutos.

`./configure --enable-optimizations`

`sudo make altinstall`

Si desea que se construya más rápido, puede reemplazarlo con . En ese caso, estarás haciendo esto
`../configure --enable-optimizations./configure`

`./configure`
`sudo make altinstall`

Esto instalará Python en . 

Para probar la versión, ejecute lo siguiente: `/usr/local/bin/python3.12`

`/usr/local/bin/python3.12 -V`

Obtendrá este resultado:

`Python 3.12.2`




