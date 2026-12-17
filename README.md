# SimFinanciero, simulador de créditos e inversiones

Simulador financiero hecho para la materia de Ingeniería Económica, en un solo archivo HTML con CSS y JavaScript, sin librerías. Esta es la versión 2.3, que agrega el modo de inversión a la [versión anterior](https://github.com/JulianDCediel/IngenieriaEconomica).

## Qué hace

Tiene dos modos. En el modo préstamo se pone el monto del crédito, la tasa de interés, el plazo y la frecuencia de las cuotas, y el simulador calcula la cuota por período, el número de cuotas, el total pagado y los intereses, con una gráfica de cuánto de cada cuota va a capital y cuánto a intereses y la tabla de amortización completa. En el modo inversión se elige entre un capital único o aportes periódicos y muestra el valor futuro, la ganancia neta y la tabla de capitalización período a período.

La tasa se puede ingresar como efectiva o nominal en cualquier período (anual, semestral, cuatrimestral, trimestral, bimestral, mensual, quincenal o diaria) y el simulador la convierte sola a la tasa del período de pago, mostrando el proceso de conversión paso a paso. Las cuotas pueden ser vencidas o anticipadas, y los resultados se actualizan al instante mientras se mueven los valores.

## Cómo usarlo

No necesita instalación, basta con abrir `index.html` en el navegador.

## Autores

Julián Cediel, Sergio Bogotá, Andrés Franco y Alejandro Bernal.
