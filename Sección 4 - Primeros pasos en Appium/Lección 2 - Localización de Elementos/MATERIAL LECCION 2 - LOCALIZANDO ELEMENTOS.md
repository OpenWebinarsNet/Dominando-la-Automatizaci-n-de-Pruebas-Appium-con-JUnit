URLs de Consulta:
- Juego para practicar con XPATH:
	- https://topswagcode.com/xpath/
- Ejercicios XPATH:
	- https://learn.onion.net/language=en/35426/w3c-xpath


Es importante mantener los localizadores lo más simples posibles. Siempre únicos evitando, en todo momento, que puedan apuntar a más de un elemento (a excepción de que se deseen obtener grupos).

XPATH utilizado en el Drag-Handle:
```bash
//android.view.ViewGroup/android.widget.TextView[@text="Sauce Labs Backpack"]/following-sibling::android.view.ViewGroup[@content-desc="test-Drag Handle"]
```