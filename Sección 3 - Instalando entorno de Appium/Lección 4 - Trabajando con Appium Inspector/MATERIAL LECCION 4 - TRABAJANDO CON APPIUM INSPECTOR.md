URLs de Consulta:

- Capabilities en Appium
	- https://appium.io/docs/en/latest/guides/caps
- APK de SWAGLABS
	- https://github.com/saucelabs/sample-app-mobile/releases
		**NOTA**: Aunque en la página principal del repositorio se indica que la APK está obsoleta, la estructura de la misma y sus interacciones han permitido generar explicaciones más clara. Recomiendo utilizar esta versión en primer lugar.

Capabilities utilizadas para conectar a la app Swaglabs:

```bash
{
  "appium:platformName": "android",
  "appium:udid": "emulator-5554",
  "appium:platformVersion": "16",
  "appium:automationName": "uiautomator2",
  "appium:app": "C:/tmp/Android.SauceLabs.Mobile.Sample.app.2.7.1.apk",
  "appium:appActivity": "com.swaglabsmobileapp.MainActivity",
  "appium:appPackage": "com.swaglabsmobileapp",
  "appium:newCommandTimeout": 500
}
```

NOTAS: 
- Ubicad los valores que correspondan a vuestro dispositivo y versionado.
- La capability "**appium:app**" sólo es necesaria si la APK no está instalada, o en caso de que agreguéis la capability "fullReset" (Instalar/Desinstalar la APK al inicio y al final).	Podéis instalar la APK mediante ADB y obviar este punto, o no hacer nada y Appium lo instalará por vosotros.