## **buienradar.getForecast()**

_Get the national forecast_

Returns: JSON

Example:

```JS
const buienradar = require('./buienradar.js');
buienradar.getForecast().then(forecast=> console.log(forecast));
```
``Output: {
  published: '2020-08-17T15:15:00',
  title: 'Zomers warm met onweersbuien',
  summary: 'Vandaag opnieuw 25 graden in De Bilt en daarmee een extra dag in deze landelijke hittegolf. Later in de week wordt het opnieuw zomers warm. Verder blijft het niet de hele tijd droog.  ',
  long: 'De maxima zitten deze week op de wip:&nbsp;eerst is het warm, dan minder warm, dan stijgt de temperatuur weer. Maar ook dat is van korte duur. Verder blijft het niet de hele tijd droog.&nbsp;Vanmiddag&nbsp;wisselen zon en wolken elkaar af. In&nbsp;de loop van de middag ontstaan er regen- en onweersbuien met kans op hagel, windstoten en veel regen. De temperatuur komt uit op 23 graden in het noordwesten tot een graad of 27 in 
Limburg. Er staat een zwakke tot matige zuidwestenwind.&nbsp;Vanavond&nbsp;vallen eerst nog verspreid over het land enkele (onweers)buien. Vannacht&nbsp;verloopt droger en het klaart grotendeels op. Tijdens opklaringen 
en met name in het oosten kan er nevel of mist ontstaan. Het koelt af naar ongeveer 15 graden en er staat nauwelijks wind.Morgen&nbsp;is het wisselend bewolkt met kans op een enkele regen- of onweersbui. Het wordt 21 &agrave; 22 graden&nbsp;langs de kust tot een graad of 25 in het zuidoosten.&nbsp;De zuidwestenwind is zwak tot matig en langs de kust soms vrij krachtig.&nbsp;&nbsp;De dagen daarna&nbsp;zijn er zonnige perioden en blijft het wisselvallig met iedere dag kans op regen- of onweersbuien. Verder wordt het tijdelijk iets warmer: woensdag tot en met vrijdag komt de temperatuur rond of boven de zomerse 25 graden uit. Vanaf het weekend liggen de maxima rond of onder de normale 22 graden voor deze periode.&nbsp;',
  author: 'Magdel Erasmus',
  authorbio: 'Sinds 2017 meteoroloog bij Buienradar. Voorheen meteoroloog en presentator bij de South African Broadcasting Corporation (SABC).'
}``