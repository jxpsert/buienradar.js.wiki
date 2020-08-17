## **buienradar.fiveDayForecast()**

_Get the national five day forecast_

Returns: JSON

Example:

```JS
const buienradar = require('./buienradar.js');
buienradar.fiveDayForecast().then(forecast=> console.log(forecast));
```
``Output: {
  minTemperature: 15,
  maxTemperature: 23,
  chanceOfRain: 40,
  minRain: 0,
  maxRain: 3,
  summary: 'Afwisselend bewolkt met (mogelijk) wat lichte regen'
}``

### Notes
chanceOfRain: chance of rain, 0 - 100%

minRain: minimal rain in millimetres

maxRain: maximum rain in millimetres