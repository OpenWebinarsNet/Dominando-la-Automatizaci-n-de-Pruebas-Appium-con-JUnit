**URLs de Consulta:**
- Gist en Github con un listado de comandos útiles:
	- https://gist.github.com/Pulimet/5013acf2cd5b28e55036c82c91bd56d8


**NOTA**: En caso de que uséis un terminal físico, recordad que habéis de configurarlo en modo "Modo desarrollo -> Depuración USB" cuando lo conectéis al PC para poder comunicaros con él.

Comandos presentados en la lección:

```bash
# MUESTRA TODOS LOS COMANDOS
$ adb --help

# LISTAR DISPOSITIVOS DISPONIBLES
$ adb devices -l

# ELECCIÓN DEL DISPOSITIVO QUE EJECUTARÁ EL COMANDO
$ adb -s <SERIAL> <COMANDO>
-> $ adb -s emulator-5554 shell screencap -p > screenshot.png

# INSTALAR UNA APK 
$ adb install <ruta_completa>
-> $ adb install ./nombre_app.apk

# OBTENER INFORMACIÓN DE LA APP EN PANTALLA
$ adb shell dumpsys window

# OBTENER INFORMACIÓN DEL NOMBRE DEL PACKAGE DE LA APP EN PANTALLA
$ adb shell dumpsys window | findstr "mCurrentFocus"

# DESINSTALAR UNA APK
$ adb uninstall com.swaglabsmobileapp

# INTRODUCCIÓN DE TEXTO
$ adb shell input text "standard_user"

# PULSACIÓN DE TECLA (66 = ENTER)
$ adb shell input keyevent 66

# CAPTURAR PANTALLA
$ adb exec-out screencap -p > screenshot.png 
## exec-out -> Envía la salida a la máquina host (nuestro local)
## screencap -> Comando de captura
## -p  ->  formato PNG
##  > screenshot.png  -> Envía la salida a este fichero

# GRABAR VÍDEO DE PANTALLA
$ adb shell screenrecord /sdcard/demo.mp4
CTRl + C #(DETENER LA GRABACIÓN)
# TRAER FICHERO DESDE DISPOSITIVO
$ adb pull /sdcard/demo.mp4
```



