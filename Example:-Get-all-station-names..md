This is an example on how to log all available stations;

```JS
const buienradar = require('./buienradar.js');
buienradar.stations().then(array =>{
    array.forEach(stationId =>{
        buienradar.getStation(stationId).then(station =>{
            console.log(station.region);
        })
    })
})
```