URLs de Consulta:
- Parámetros de seguridad en Appium Server
	- https://appium.io/docs/en/latest/guides/security/

Capabilities agregadas:
```java
// ACEPTARÁ TODOS LOS PERMISOS QUE SE SOLICITEN
setAutoGrantPermissions(true)

// INICIO DE SESIÓN -> DESINSTALAR (SI ESTUVIERA INSTALADA) -> INSTALAR -> ACCIONES -> DESINSTALAR (AL FINALIZAR SESIÓN).
// EN CASO DE ACTIVAR ESTA CAPABILITY, ES NECESARIA LA APK.
setFullReset(false)

// EN CASO DE ACTIVAR (TRUE), DEJARÁ LA APP CON EL ESTADO EN EL QUE SE ENCUENTRE (CACHÉ, DATOS...)
setNoReset(false)
```


Comandos utilizados en la lección:
```bash
# INICIARÁ APPIUM SERVER PERMITIENDO DESCUBRIR TODAS (*) LAS SESIONES QUE SE CONECTEN. ESTO PERMITE UNIRSE A ELLAS MIENTRAS ESTÉN ACTIVAS.
$ appium server -allow-insecure=*:session_discovery
```