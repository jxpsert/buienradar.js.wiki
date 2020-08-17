## **buienradar.getStationId()**

_Get a station ID from a location name_

Returns: number

Example:

```JS
const buienradar = require('./buienradar.js');
buienradar.getStationId("Arnhem").then(stationid => console.log(stationid));
```
``Output: 6391``