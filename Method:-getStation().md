## **buienradar.getStation()**

_Get a station's info_

Returns: JSON

Example:

```JS
const buienradar = require('./buienradar.js');
buienradar.getStation(6391).then(stationInfo => console.log(stationInfo));
```
``Output: {
  id: 6391,
  name: 'Meetstation Arcen',
  region: 'Venlo',
  description: 'Zwaar bewolkt',
  location: [ 51.5, 6.2 ],
  temperature: 25.9,
  feelTemperature: 26.7,
  winddirection: 'WZW',
  windspeed: 1.7,
  icon: 'https://www.buienradar.nl/resources/images/icons/weather/30x30/c.png',
  rainfall: 0,
  rainfallLast: [ 0, 1.2 ],
  time: '2020-08-17T15:50:00'
}``
### Notes
windspeed: wind speed in km/h

location: [latitude, longitude]

rainfall: amount of rain in millimetres

rainfallLast: [last hour, last 24 hours] in millimetres