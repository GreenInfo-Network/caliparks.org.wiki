To embed these maps in your own site, you can use Leaflet or the Google Maps JavaScript SDK. Here's some sample JavaScript for using them with Leaflet (assuming the presence of `<div id="map"></div>`):

```javascript
var map = L.map('map').setView([38.579, -121.491], 8);

L.tileLayer('http://{s}.map.parks.stamen.com/{z}/{x}/{y}.png', {
    attribution: 'Map tiles by <a href="http://stamen.com">Stamen Design</a>, data &copy; <a href="http://osm.org/copyright">OpenStreetMap</a> contributors'
}).addTo(map);
```

It's also possible to embed the viewer as an `iframe`, which is even easier:

```html
<iframe src="http://map.parks.stamen.com/"></iframe>
```