[https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rui3/at-command-manual/](https://docs.rakwireless.com/product-categories/software-apis-and-libraries/rui3/at-command-manual/)

[Visita Google](https://www.google.com)



``#aqui entran algunos comandos para saber la integridad de mi RaKdef configurar_modulo(ser):``


    print("Configurando módulo como transmisor P2P...")

    if "OK" not in send_at_command(ser, "AT+NWM=0"):
        print("Error al configurar el modo P2P")
        return False
    
``#Obtener y mostrar la versión del firmware``

    version = send_at_command(ser, "AT+VER=?")

    print(f"Versión del firmware: {version}")

``#Otras variables para almacenar respuestas de comandos AT``

    VarPFREQ = send_at_command(ser, "AT+PFREQ=?")  
    print(f"Frecuencia del modo P2P AT+PFREQ: {VarPFREQ}")

   ``# Variable2 = send_at_command(ser, "AT+PRECV=?")``

   ``# print(f"Estado de recepción: {Variable2}")``

   ``# Variable3 = send_at_command(ser, "AT+P2P=?")``  

   ``# print(f"Configuración actual de P2P: {Variable3}")``


    configuraciones_p2p = [
        "AT+P2P=915000000:7:0:0:8:14",
        "AT+P2P=915000000:7:125:0:8:14",
        "AT+P2P=915000000:7:0:1:8:14",
        "AT+P2P=915000000:7:125:1:8:14"

``#send_at_command("AT+P2P=915000000,7,125,1,14,8")  ``

``# Ejemplo Frecuencia 915 MHz, SF=7, BW=125kHz, CRC=ON, TxPower=10 dBm``

``# Parámetros del comando:``

``# Frecuencia: 915000000 (915 MHz, ajusta según tu región: 868 MHz en Europa, 915 MHz en América).``

``# SF (Spreading Factor): 7 (equilibrio entre alcance y velocidad).``

``# BW (Bandwidth): 125 (ancho de banda en kHz).``

``# CRC: 1 para habilitar el chequeo de errores (recomendado).``

``# Potencia de Transmisión: 14 dBm.``

``# Paquete: 8 bytes como tamaño máximo del paquete.``
    
    ]

    for config in configuraciones_p2p:
        response = send_at_command(ser, config)
        if "OK" in response:
            print(f"Configuración P2P establecida: {config}")
            break
    else:
        print("No se pudo configurar P2P. Verifica los parámetros o el firmware.")
        return False

    if "OK" not in send_at_command(ser, "AT+PRECV=0"):
        print("Error al desactivar la recepción")
        return False

    print("Módulo configurado correctamente.")
    return True

