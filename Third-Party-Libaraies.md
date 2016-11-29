_As of [v1.14.6](https://github.com/hpcc-systems/Visualization/blob/v1.14.6/src/loader.js#L11-L47) the following libraries are bundled in the AMD distribution via npm/bower_
* [css](https://github.com/guybedford/require-css/tree/0.1.8)
* [css-builder](https://github.com/guybedford/require-css/tree/0.1.8)
* [normalize](https://github.com/guybedford/require-css/tree/0.1.8)
* [async](https://github.com/millermedeiros/requirejs-plugins/tree/v1.0.3)
* [propertyParser](https://github.com/millermedeiros/requirejs-plugins/tree/v1.0.3)
* [goog](https://github.com/millermedeiros/requirejs-plugins/tree/v1.0.3)
* [text](https://github.com/requirejs/text/tree/2.0.12)
* [json](https://github.com/millermedeiros/requirejs-plugins/tree/v1.0.3)
* [d3](https://github.com/mbostock/d3/tree/v3.5.17)
* [c3](https://github.com/masayuki0812/c3/tree/0.4.11)
* [dagre](https://github.com/cpettitt/dagre/tree/v0.7.3)
* [topojson](https://github.com/mbostock-bower/topojson-bower/tree/v1.6.26)
* [colorbrewer](https://github.com/jeanlauliac/colorbrewer/tree/v1.0.0)
* [d3-cloud](https://github.com/jasondavies/d3-cloud/tree/v1.2.2)
* [d3-sankey](https://github.com/d3/d3-plugins/tree/master)
* [font-awesome](https://github.com/FortAwesome/Font-Awesome/tree/v4.6.3)
* [es6-promise](https://github.com/jakearchibald/es6-promise/tree/v3.2.2)
* [d3-hexbin](https://github.com/d3/d3-plugins/tree/master)
* [d3-tip](https://github.com/Caged/d3-tip/tree/v0.6.7)
* [d3-bullet](https://github.com/d3/d3-plugins/tree/master)
* [handsontable](https://github.com/handsontable/handsontable/tree/0.24.3)
* [amcharts](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.funnel](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.gauge](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.pie](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.radar](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.serial](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.xy](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.gantt](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.plugins.responsive](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amcharts.plugins.dataloader](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [amchartsImg](https://github.com/amcharts/amcharts3/tree/3.18.0)
* [simpleheat](https://github.com/mourner/simpleheat/tree/v0.3.0)
* [autoComplete](https://github.com/Pixabay/JavaScript-autoComplete/tree/1.0.4)

The following libraries are referenced, but not included:
* [Google Charts](https://developers.google.com/chart/terms)
* [Google Maps](https://developers.google.com/maps/terms)
* [OpenStreet](http://www.openstreetmap.org/copyright)
* [OpenStreet - hot](http://www.openstreetmap.fr/copyright)
* [OpenStreet - Watercolor](http://maps.stamen.com/watercolor)
* [OpenStreet - Cycle](http://www.thunderforest.com/maps/opencyclemap/)

### API Keys

There is one API key embedded in the framework:
* [Google Maps](https://github.com/hpcc-systems/Visualization/blob/v1.14.6/src/map/GMap.js#L5) which can be overridden by setting the “__hpcc_gmap_apikey” global variable on the hosting page (prior to loading the framework).  

Each app should use their own key and restrict the usage of that key to their specific domain via [Google API Console](https://console.developers.google.com)

**If an app uses the default key it will run the risk of hitting the free quota limit (on quantity and/or frequency)**

