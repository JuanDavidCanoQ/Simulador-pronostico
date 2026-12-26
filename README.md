# Simulador de pronóstico y presupuesto · Forecast and budget simulator

**ES** · Herramienta web que lleva del historial de ventas mensuales al presupuesto del año, con el error de cada método a la vista.

**En línea:** https://simulador-pronostico.vercel.app

![Simulador en un portátil y un teléfono](imagenes/app/lamina-oscuro-es.webp)

- **Cuatro métodos:** repetir el año anterior, el año anterior con el ritmo actual, Holt-Winters amortiguado y el promedio de los dos últimos.
- **Prueba:** esconde 12 meses, los pronostica solo con los anteriores y mide cuánto falló cada método.
- **Presupuesto:** muestra el pronóstico con su rango y permite ajustarlo por meta de crecimiento o mes a mes.
- **Datos propios:** acepta una tabla pegada o un CSV. El cálculo corre en el navegador y los datos no se envían.
- **Salida:** Excel con fórmulas y CSV. Español e inglés.
- Los ejemplos usan **datos sintéticos**, inventados desde cero.

`index.html` presenta la herramienta y `app/index.html` es la aplicación. HTML, CSS y JavaScript, sin frameworks.

**EN** · Web tool that goes from monthly sales history to the annual budget, with the error of each method in plain sight.

**Live:** https://simulador-pronostico.vercel.app/?lang=en

- **Four methods:** repeating last year, last year at the current pace, damped Holt-Winters, and the average of the last two.
- **Test:** it hides 12 months, forecasts them using only the earlier ones and measures how far off each method was.
- **Budget:** it shows the forecast with its range, adjustable by growth target or month by month.
- **Your own data:** paste a table or open a CSV. The calculation runs in the browser and the data is never sent.
- **Output:** Excel with formulas, and CSV. Spanish and English.
- The examples use **synthetic data**, made up from scratch.

`index.html` introduces the tool and `app/index.html` is the app. HTML, CSS and JavaScript, no frameworks.

© Juan David Cano · Todos los derechos reservados · All rights reserved
