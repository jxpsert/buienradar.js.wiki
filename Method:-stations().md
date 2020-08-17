## **buienradar.stations()**

_Get all stations_

Returns: array

Example:

```JS
const buienradar = require('./buienradar.js');
buienradar.stations().then(array=> console.log(array));
```
``Output: [
  6391, 6275, 6249, 6308, 6260, 6235, 6370,
  6377, 6321, 6350, 6323, 6283, 6280, 6315,
  6278, 6356, 6330, 6279, 6251, 6258, 6285,
  6209, 6225, 6277, 6320, 6270, 6269, 6348,
  6380, 6273, 6286, 6312, 6344, 6343, 6316,
  6240, 6324, 6267, 6229, 6331, 6290, 6313,
  6242, 6310, 6375, 6215, 6319, 6248, 6257,
  6340, 6239, 6252
]``